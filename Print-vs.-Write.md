This document contains differences between using `bmx print` and `bmx write`

## Print

* Useful for getting credentials for a single AWS account that is isolated to your current CLI session
* Since `bmx print` uses environment variables, [it will override any system-wide default credentials you may have](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-precedence)
  * No need to specify the profile when interacting with AWS (e.g. `--profile` parameter is not required when using the CLI) for the same reasons
* Does **not** leverage any AWS profile configurations in `~/.aws/config`

Example usage:

```ps1
bmx print --account my-account | iex
```

## Write

* Useful for getting credentials for multiple AWS accounts in a single CLI session
* Links with any AWS profile configurations in `~/.aws/config`
* Credentials are globally available (e.g. shared across any existing and new CLI sessions)

Example usage:

```sh
bmx write --profile widget-a --account widget-a-prod --role widget-a-readonly
```