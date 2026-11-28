---
layout: post
title: 'AWS Lambda Web Functions'
description: >
  AWS Lambda can now run a plain Node.js HTTP server, no handler & no adapter. I deployed the same "hello world" app
  eight different ways as Web Functions, put two regular Lambda functions next to them, and load tested the lot.
date: 2026-11-28
---

# AWS Lambda Web Functions

For as long as I've been running web apps on Lambda, there's been a translation layer in the middle. API-Gateway (or a
Function URL) turns an HTTP request into a JSON event, your handler turns that event back into something your framework
understands, then the whole thing happens in reverse on the way out. Whether that's `serverless-http`, the Lambda Web
Adapter or a hand-rolled `switch` on `event.rawPath`, it works - but it's always felt like a workaround.

[AWS Lambda Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions.html) take that layer away. You
deploy a zip containing a normal HTTP server, Lambda tells it where to listen, and Lambda gives you an HTTPS endpoint
that scales (down to zero, too). No handler, no event, no adapter.

That sounds too good to be true, so I wanted to see it for myself: does every framework just work? How painful is it to
deploy? And is it actually any faster than a regular Lambda function?

## The proof-of-concept

I built the same "hello world" app **eight** different ways - vanilla `node:http`, Express, Fastify, h3, Hono, Koa,
NestJS & Next.js - and deployed each one as a Web Function. Then for comparison, I deployed two regular Lambda (event)
functions behind Function URLs: one handling the event directly & one using [Middy](https://middy.js.org).

Every app serves the same three routes:

- `GET /` - an index page
- `GET /api` - a JSON response: `{ message, framework, time }`
- `GET /logo.png` - a static image

The code is all on GitHub, if you want to follow along (or deploy it yourself):

<WebLink href="https://github.com/jdrydn/blog/tree/post-2026-10-aws-lambda-web-function-poc" title="jdrydn/blog: post-2026-10-aws-lambda-web-function-poc" description="The same hello world app, written eight different ways, deployed as AWS Lambda Web Functions." />

## No handler, just a server

This is the bit I like the most. Lambda sets `AWS_LAMBDA_HTTP_ENDPOINT` (as `host:port`) & waits for your server to
start listening on it. That's the entire contract:

```ts
import { createServer } from 'node:http';

// Lambda Web Functions tell the server where to listen, as `host:port`
const [HOST, PORT] = (process.env.AWS_LAMBDA_HTTP_ENDPOINT ?? 'localhost:3000').split(':');

const server = createServer((req, res) => {
  // ... your routes, exactly as you'd write them anywhere else
});

server.listen(Number(PORT), HOST);
```

Defaulting to `localhost:3000` means the exact same file runs locally with `pnpm dev`, and on Lambda. No emulators, no
`sam local`, no mocked events 🙌

Compare that with the regular Lambda function, which has to pick apart a Function URL event & hand back a JSON response.
Serving a PNG means reading the whole file into memory & base64-encoding it:

```ts
// Lambda responses are JSON, so binary bodies are returned as base64
const logo = await readFile(LOGO_PATH);
return {
  statusCode: 200,
  headers: { 'Content-Type': 'image/png' },
  body: logo.toString('base64'),
  isBase64Encoded: true,
};
```

Whereas the Web Function just streams it from disk, like any other server:

```ts
res.writeHead(200, { 'Content-Type': 'image/png' });
createReadStream(LOGO_PATH).pipe(res);
```

Every framework worked. Express, Fastify, h3, Hono, Koa & NestJS each needed nothing more than passing `HOST` & `PORT`
into their own `listen` call. Next.js was the only one that needed a nudge, because it reads `HOSTNAME` & `PORT`
instead, so a tiny entry file maps one onto the other before starting the standalone server:

```js
const [host, port] = (process.env.AWS_LAMBDA_HTTP_ENDPOINT ?? 'localhost:3000').split(':');
process.env.HOSTNAME = host;
process.env.PORT = port;

require('./server.js');
```

## Deploying them

This is where it gets a little more interesting. As of mid-October, only AWS's own infrastructure-as-code tools support
Web Functions:

| Tool                 | Supports Web Functions?                                                                                                 |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| CloudFormation       | Yes, `AWS::Lambda::WebFunction`                                                                                         |
| AWS SAM              | Yes, `AWS::Serverless::WebFunction`                                                                                     |
| AWS CDK              | Not yet, see [aws/aws-cdk#39234](https://github.com/aws/aws-cdk/issues/39234)                                           |
| SST                  | Not yet, see [sst-community/sst#103](https://github.com/sst-community/sst/pull/103)                                     |
| Terraform            | Not yet, see [hashicorp/terraform-provider-aws#50429](https://github.com/hashicorp/terraform-provider-aws/issues/50429) |
| Pulumi               | No                                                                                                                      |
| Serverless Framework | No                                                                                                                      |

So SAM it is. The resource itself is refreshingly small:

```yaml
ExpressWebFunction:
  Type: AWS::Serverless::WebFunction
  Properties:
    Runtime: nodejs24.x
    AuthType: ApplicationManaged
    ExecutionRoleArn: !Ref ExecutionRoleArn
    CodeUri:
      Bucket: !Ref CodeBucket
      Key: express/function.zip
      Version: !Ref ExpressCodeVersion
    EntryPoint: dist/index.js
```

But notice `CodeUri` - Web Functions can only load code from an object in a **versioned** S3 bucket, and `sam package`
can't upload it for you (yet!). So the deploy ends up as two stacks & a script in the middle:

1. Deploy a base stack, with a versioned S3 bucket (plus a bucket policy so Lambda can read from it) & a shared IAM
   execution role.
2. Build & zip every app.
3. Upload each zip to the bucket, capturing the new object version.
4. Deploy the service stack, passing in the bucket, the role & every object version.

It's not hard, but it's more ceremony than `sam deploy` on its own. A few other things worth knowing before you try it:

- Every change creates a new **revision** - an immutable snapshot of your code & config - so every deploy creates a new
  revision of every Web Function.
- **Don't expire or delete old object versions** in that bucket! If a revision's S3 object disappears, the revision
  moves to `Failed`, and `Failed` is permanent. The only fix is a new revision. So no "tidy up old versions" lifecycle
  rules here 😬
- Lambda doesn't check your server is actually listening when you deploy. If you get the host/port wrong, you'll only
  find out on the first request - so send one after every deploy.
- Bundling (with `tsup`) kept every zip down to `package.json`, `dist/` & `public/`. Next.js is the exception again: its
  standalone build relies on symlinks in pnpm's `node_modules`, so the zip needs `zip -y` to keep them.
- `AuthType: ApplicationManaged` means Lambda doesn't authenticate anything, your app does. The alternative is
  `IamAuth`, which is what you'd want behind CloudFront.

## So, is it faster?

Once everything was deployed, I load tested every URL with [Artillery](https://www.artillery.io), running from Lambda in
the same region (`us-east-1`) so neither my laptop nor my broadband were the bottleneck. Targets were tested one at a
time, about 3 minutes & ~4,700 requests each.

To keep it fair, every function ran on (about) 2 Arm vCPUs. That's what a Web Function environment gets, and for the
regular functions it meant `MemorySize: 3008` - the most a new account allows, which is slightly behind on compute
(about 1.7 vCPUs' worth), so bear that in mind.

| Target              | Type  | p50 (ms) | p95 (ms) | p99 (ms) |
| ------------------- | ----- | -------- | -------- | -------- |
| Plain handler       | Event | 13.9     | 23.8     | 30.3     |
| Middy               | Event | 13.9     | 22.9     | 30.3     |
| Vanilla `node:http` | Web   | 6        | 16       | 29.1     |
| Express             | Web   | 5        | 16       | 24.8     |
| Fastify             | Web   | 5        | 18       | 23.8     |
| Koa                 | Web   | 5        | 16       | 21.1     |
| Hono                | Web   | 5        | 16       | 19.9     |
| h3                  | Web   | 5        | 15       | 21.1     |
| Next.js             | Web   | 6        | 18       | 24.8     |
| NestJS              | Web   | 6        | 16       | 21.1     |

And what I took from it:

- **Web Functions were 2-3x faster than the regular functions.** Every Web Function had a p50 of 5-6ms, against 13.9ms
  for both event functions. That gap of about 8ms showed up in every run I did, regardless of framework, so it's most
  likely the Function URL & event invocation path - which Web Functions skip entirely.
- **Static files showed the biggest gap.** `/logo.png` was the Web Functions' fastest route (p50 4-5ms), because it's
  streamed from disk. It was the event functions' slowest (p50 16.9ms), because it's base64'd into a JSON response.
- **The framework barely mattered.** All eight Web Functions landed at a p50 of 5-6ms. Next.js & NestJS were a
  millisecond or two behind on `/` & `/api`, and that's the entire spread. Pick the framework you like!
- **Middy added nothing measurable** over a plain handler - both event functions were all but identical.
- **Every function served every request.** 100% `200`s across all ten, no errors, no `429`s.
- **Cold starts were there, but small.** Most targets had one slow outlier of 400-600ms, which is most likely a request
  landing on a fresh environment. Fastify & Next.js didn't have one at all in the last run, but that's luck of the draw
  more than anything.

The usual disclaimer applies: this is a "hello world" app, and these numbers are indicative, not a benchmark. Your
database calls are going to dwarf a few milliseconds of invocation overhead! But it's a consistent, measurable gap, and
it comes for free.

## What next?

<!-- TODO(James): your verdict & what you'll do next. A few prompts:
  - Would you move an existing Express/Next.js-on-Lambda app over today, or wait for CDK/SST/Terraform support?
  - How does it change the ephemeral deployments story (one Web Function per ephemeral ID)?
  - Anything you want to try next: custom domains via CloudFront, IamAuth + OAC, MultiRegion endpoints, pricing?
-->

For me, the biggest win isn't the 8ms - it's that the code doesn't know it's on Lambda. The same server runs on my
laptop, in a container, or as a Web Function, and that's a big deal for anyone who's ever had to unpick a framework from
its Lambda adapter.

The rough edges are all around deploying: versioned S3 buckets, two stacks, and IaC support that's still catching up.
I'd expect most of that to smooth out as CDK, SST & Terraform land support - and once they do, I'll be reaching for Web
Functions first for anything that speaks HTTP.

🖖
