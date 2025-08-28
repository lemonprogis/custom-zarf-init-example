# custom-zarf-init-example

This trims out items that are not needed especially if you are using an [external registry](https://docs.zarf.dev/ref/init-package/#using-external-registries) for your containers that zarf can use. 

`src/zarf-init` is a package structure where you can see how to override and pass in a custom config to build as needed.

## Tools

[UDS CLI](https://uds.defenseunicorns.com/reference/cli/quickstart-and-usage/) 

A kubernetes cluster bootstrapped with [UDS Core](https://uds.defenseunicorns.com/getting-started/install-and-deploy-uds/)

All tasks are setup in `tasks.yaml` which are then runnable using `uds run`. 

To see them in actions look under `.github/workflows/zarf-init-build-publish.yaml`

## Usage 

within your UDS Config YAML, you can set the following for your external registry creds. 

```yaml
variables:
  init:
      INIT_REGISTRY_URL: "<registry_url>"
      INIT_REGISTRY_PUSH_USERNAME: "<username>"
      INIT_REGISTRY_PUSH_PASSWORD: "<password>"
```

Then in your UDS Bundle YAML can reference the custom init package like so:

```yaml
kind: UDSBundle
metadata:
  name: your-bundle-name
  description: A bundle for deploying the best software ever
  version: 1.0.0

packages:
  - name: init
    repository: ghcr.io/lemonprogis/custom-zarf-init-example/zarf-init
    ref: v0.61.0-agent-only
...
```