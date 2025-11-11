# demo-xp-circuit-breaker

This demo walks through a scenario where Crossplane's XR circuit breaker
prevents excessive reconciliation.

A XR is created that composes a variable number of `BorkResources` from
[`provider-bork`](https://github.com/jbw976/provider-bork). The XR fights with
`provider-bork` over a spec value for the `BorkResources`, causing an excessive
number of reconciles.

Once the control plane is upgraded to
[`v2.1.0`](https://github.com/crossplane/crossplane/releases/tag/v2.1.0), the XR
circuit breaker opens and halts the reconciliation storm.

## Pre-Requisites

Create a Kubernetes cluster, e.g. with `kind`:
```
kind create cluster
```

For offline demos, or with poor conference wifi, build the Crossplane
image/chart and load it into the kind cluster ahead of time:
```shell
export CROSSPLANE_VERSION="v2.1.0"
earthly +multiplatform-build --CROSSPLANE_VERSION=${CROSSPLANE_VERSION}
docker tag build-9d73aae0/crossplane:${CROSSPLANE_VERSION} xpkg.crossplane.io/crossplane/crossplane:${CROSSPLANE_VERSION}
kind load docker-image xpkg.crossplane.io/crossplane/crossplane:${CROSSPLANE_VERSION}
```

Install a version of Crossplane before the Circuit Breaker functionality was added:
```shell
helm repo add crossplane-stable https://charts.crossplane.io/stable
helm repo update
helm install crossplane --namespace crossplane-system --create-namespace crossplane-stable/crossplane --set args='{"--debug"}' --version 2.0.4
```

Install the functions and providers:
```shell
kubectl apply -f functions.yaml
kubectl apply -f providers.yaml
```

Wait for the functions and providers to be installed and healthy:
```shell
kubectl get pkg
```

Create the XRD and composition:
```shell
kubectl apply -f xrd.yaml
kubectl apply -f composition.yaml
```

## Create a Bork XR

Create the XR now, which will kick off a reconciliation storm!
```shell
kubectl apply -f xr.yaml
```

Examine the XR resource tree:
```shell
crossplane beta trace bork.bork.crossplane.io/xr-bork
```

Look at the details of one of the resources:
```shell
kubectl get BorkResource/bork-1 -o yaml
```

That `.metadata.generation` field sure is high, indicating the resource is being updated rapidly. Let's watch:
```shell
while true; do kubectl get BorkResource/bork-1 -o json | jq '.metadata.generation'; sleep 1; done
```

Well this isn't good, we are reconciling many times per second and showing no signs of stopping.

## Fix with a circuit breaker

Upgrade the Crossplane installation to `v2.1.0` that supports XR circuit breakers:
```shell
helm upgrade crossplane crossplane-2.1.0.tgz \
  --namespace crossplane-system \
  --set image.repository=xpkg.crossplane.io/crossplane/crossplane \
  --set image.tag=v2.1.0 \
  --set image.pullPolicy=IfNotPresent
```

After the new Crossplane version is running, let's check the resource's `.metadata.generation`:
```shell
while true; do kubectl get BorkResource/bork-1 -o json | jq '.metadata.generation'; sleep 1; done
```

Let's also check the status condition that shows the XR circuit breaker opened:
```shell
kubectl get bork.bork.crossplane.io/xr-bork -o json | jq '.status.conditions[] | select(.type == "Responsive")'
```

## Clean-up

Delete the XR:
```
kubectl delete -f xr.yaml
```

If any of the `BorkResources` are hanging around, you can patch their finalizers:
```
kubectl patch BorkResource/bork-1 -p '{"metadata": {"finalizers": []}}' --type=merge
kubectl patch BorkResource/bork-2 -p '{"metadata": {"finalizers": []}}' --type=merge
kubectl patch BorkResource/bork-3 -p '{"metadata": {"finalizers": []}}' --type=merge
```

Downgrade to Crossplane `v2.0.4`:
```
helm upgrade crossplane --namespace crossplane-system crossplane-stable/crossplane --set args='{"--debug"}' --version 2.0.4
```