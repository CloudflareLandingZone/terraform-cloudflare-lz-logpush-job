# terraform-cloudflare-lz-logpush-job

One Logpush job.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `logpush` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "logpush_job" {
  source  = "CloudflareLandingZone/lz-logpush-job/cloudflare"
  version = "~> 1.0"

  zone_id = "0123456789abcdef0123456789abcdef"
  name    = "example-http-requests"
  dataset = "http_requests"

  # An S3 destination rather than R2, so no credential has to appear in the URI.
  # The challenge is a placeholder; the real one is the file Cloudflare writes
  # into the bucket.
  destination_conf    = "s3://example-logs/http/{DATE}?region=eu-west-2&sse=AES256"
  ownership_challenge = "placeholder-not-a-secret"

  # Formatted over several lines, so the compact re-serialisation is exercised.
  filter = <<-EOT
    {
      "where": {
        "and": [
          { "key": "ClientRequestHost", "operator": "eq", "value": "example.com" }
        ]
      }
    }
  EOT

  max_upload_interval_seconds = 60

  output_options = {
    field_names       = ["ClientIP", "ClientRequestHost", "EdgeResponseStatus", "EdgeStartTimestamp"]
    timestamp_format  = "rfc3339"
    cve_2021_44228    = true
    merge_subrequests = true
  }
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
