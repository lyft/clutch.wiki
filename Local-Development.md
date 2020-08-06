# Local Development

## Docker development and Kubernetes
When developing and running locally in docker, `clutch` depends on the
precense of a `kubeconfig` to bootstrap its self with Kubernetes clusters to
operate against.

In order to do this, you must mount in a `kubeconfig`,
the example below shows that we are mounting in our `kubeconfig` from our home directory.
This is the default path that `kubectl` uses.
```sh
docker run --rm -p 8080:8080 -v ~/.kube/config:/kubeconfig -e KUBECONFIG=/kubeconfig lyft/clutch:latest
```
> Note: If your `kubeconfig` references filepaths for information such as a cluster CA, you will also need to mount and adjust those filepaths.


