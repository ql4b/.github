# QL4B

We are **systems** builders and **signals** readers.

We engineer across uncertain boundaries: external platforms, APIs, emerging
protocols and automated actors we don't control, usually before anyone can write
a clean spec. We turn them into working, observable, maintainable systems.

[Read our vision](./VISION.md) for how and why we build.

## Modules

Terraform modules under the
[`ql4b` Registry namespace](https://registry.terraform.io/namespaces/ql4b),
built to be small, single-job and replaceable. They share one maintained
pipeline, [`terraform-module-ci`](https://github.com/ql4b/.github/blob/main/.github/workflows/terraform-module-ci.yml):
validation, docs, security checks and deliberate releases.

- [`terraform-aws-x402-edge`](https://github.com/ql4b/terraform-aws-x402-edge): add x402 payments to paths of an existing CloudFront distribution
- [`terraform-aws-website`](https://github.com/ql4b/terraform-aws-website): CloudFront, S3, TLS and Route 53 from a domain name
- [`terraform-aws-ec2-proxy`](https://github.com/ql4b/terraform-aws-ec2-proxy): disposable HTTP forward proxy for IP diversification
- [`terraform-aws-analytics-pipeline`](https://github.com/ql4b/terraform-aws-analytics-pipeline): SQS, Lambda, Firehose, S3

## Shell on Lambda

Lambda functions written in Bash on `provided.al2023`, with the measurements to
back the choice.

- [`lambda-shell-runtime`](https://github.com/ql4b/lambda-shell-runtime): custom runtime for bash functions
- [`lambda-shell-layers`](https://github.com/ql4b/lambda-shell-layers): CLI tools as layers
- [`lambda-benchmarks`](https://github.com/ql4b/lambda-benchmarks): packaging, runtime and cold-start measurements

## Research

Automated access to the web: how operators observe, authenticate, govern and
pay for it. This is research, not a product. Each system runs against real
traffic.

- [x402](https://x402.cloudless.sh): pay for one request
- [Web Bot Auth](https://wba.cloudless.sh): verify who signed a request
- Signals: observe and classify the traffic

Writing and reports live at [cloudless.sh](https://cloudless.sh).

## More

[ql4b.com](https://ql4b.com)

<img src="https://ql4b.net/p.gif?s=org&i=profile" width="1" height="1" alt="">
