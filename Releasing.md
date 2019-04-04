### 🚧 docs under construction 🚧

# Releasing

With Linc, you can automatically release [FABs](https://fab.dev/) generated from commits on your `release branch` to multiple runtime environments. Currently, Linc supports [Lambda@Edge](https://aws.amazon.com/lambda/edge/) and [Cloudflare Workers](https://www.cloudflare.com/en-au/products/cloudflare-workers/). This page provides instructions on setting up deployment configuration to use these.

## Table of contents

- [Lambda@Edge](#lambda@edge)
- [CloudFlare Workers](#cloudflare-workers)

## Lambda@Edge

For a step by step guide on using Cloudformation to setup Lambda@Edge on Linc, view the [Lambda@Edge wiki page](Lambda). Read on if you've done this sort of thing before:

To use Lambda@Edge you'll need to create an SSL certificate in North Virginia via the AWS Certificate Manager (if you don't already have one).
Once you have a certificate, create a CloudFormation stack using this [lambda@edge cloud formation template](https://raw.githubusercontent.com/bitgenics/linc/master/examples/production_env/lambda_edge.yaml) we prepared earlier. When prompted, provide the domain names for aliases, your certiciate ARN and your Linc site name. Once Cloudformation has been completed, create a access/secret key for the generated user.

Then you'll need to grab the following info and paste it into the Linc Lambda@Edge deploy config for your site:

- Access Key Id
- CF Distribution ID (CloudFront Distribution ID)
- Lambda Arn (Amazon Resource Name)
- Secret Access Key

If you run into any issues, refer to our [Lambda@Edge wiki page](Lambda) or [open an issue](https://github.com/bitgenics/linc/issues) in Linc issues.

## Cloudflare workers

Guide coming soon!
