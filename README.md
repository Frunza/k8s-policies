# k8s policies

## Goal

Learn how `k8s` policies work and test out some of them.

## Prerequisites

A `k8s` cluster.

## What we have

Let's start with a testing deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: testapp
  namespace: testapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: testapp
  template:
    metadata:
      labels:
        app: testapp
    spec:
      containers:
        - name: testapp
          image: hashicorp/http-echo:latest
          args:
            - "-text=Test App is Working!"
          ports:
          - containerPort: 5678
```
, a service:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: testapp-service
  namespace: testapp
spec:
  selector:
    app: testapp
  ports:
    - name: http
      port: 80
      targetPort: 5678
```
, and a namespace:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: testapp
```
If the yaml file is found in a directory named *testapp*, we can add it and other future yaml files to the cluster with the following command:
```sh
kubectl apply -f testapp
```

## Basic understanding

With `k8s` native policies we want to enforce various restrictions or behaviours on `k8s` resources or the way they interact. There are 3 types of `k8s` policies: *LimitRanges*,  *ResourceQuotas* and *NetworkPolicies*, so let's go through all of them.

## LimitRanges

This `k8s` policy is designed to define CPU and memory limits, as in minimum and maximum values, or set defaults if they do not exist.

Let's try to break stuff first by creating the following policy:
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: testapp-limitrange
  namespace: testapp
spec:
  limits:
    - min:
        cpu: "1m"
        memory: "1Mi"
      max:
        cpu: "2m"
        memory: "2Mi"
      type: Container
```
, which should fail our testing application, since the maximum limits are unrealistically low. We can apply it by calling:
```sh
kubectl apply -f policies/testapp-limitrange.yaml
```
If we take a look at our application's pods, there is no change. The reason for it is that the `k8s` native policies only scan during creation or updating of `k8s` resources. In this case, let's delete our deployment and apply it again:
```sh
kubectl delete -f testapp/deployment.yaml
kubectl apply -f testapp/deployment.yaml
```
If we now describe the pod of our testing application by running:
```sh
kubectl describe pod -n testapp $(kubectl get pods -n testapp -o jsonpath='{.items[0].metadata.name}')
```
, we will see something like:
```sh
...
    Last State:     Terminated
      Reason:       StartError
      Message:      failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: container init was OOM-killed (memory limit too low?)
...
```
We expect something like this, because we already knew that the `k8s` we just applied would fail our application's pod. The bad part in all of this is that we do not see any direct connection with out policy, since it's name *testapp-limitrange* is not found in the output.
Let's change our policy to something that will allow our application to run:
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: testapp-limitrange
  namespace: testapp
spec:
  limits:
    - min:
        cpu: "1m"
        memory: "1Mi"
      max:
        cpu: "200m"
        memory: "200Mi"
      type: Container
```
, and apply it:
```sh
kubectl apply -f policies/testapp-limitrange.yaml
```
If we now or after a few minutes run:
```sh
kubectl describe pod -n testapp $(kubectl get pods -n testapp -o jsonpath='{.items[0].metadata.name}')
```
, we get the same output with failure. The reason for this is because the `k8s` native policies do not apply when a pod restarts. To make our application work, we have to delete the deployment and apply it again:
```sh
kubectl delete -f testapp/deployment.yaml
kubectl apply -f testapp/deployment.yaml
```
Now we notice that our application works as expected.

Since our deployment does not have limits and requests for CPU and memory in its containers, we can update the policy to add them:
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: testapp-limitrange
  namespace: testapp
spec:
  limits:
    - min:
        cpu: "1m"
        memory: "1Mi"
      max:
        cpu: "200m"
        memory: "200Mi"
      default:
        cpu: "100m"
        memory: "100Mi"
      defaultRequest:
        cpu: "50m"
        memory: "50Mi"
      type: Container
```
, and apply it:
```sh
kubectl apply -f policies/testapp-limitrange.yaml
```
We don't expect anything to happen now, so let's delete and re-apply our testing application:
```sh
kubectl delete -f testapp/deployment.yaml
kubectl apply -f testapp/deployment.yaml
```
If we now call:
```sh
kubectl get pod -n testapp -o yaml
```
to obtain the yaml file of our application, we expect to see default requests values injected. Some of the output is:
```yaml
...
      name: testapp
      ready: true
      resources:
        limits:
          cpu: 100m
          memory: 100Mi
        requests:
          cpu: 50m
          memory: 50Mi
...
```

So now we know how the *LimitRange* policy works. I do think that this policy is pretty useless because the parameters you have to specify require specific values, but this does not work in real world scenarios, because the policy applies on the whole namespace, and a real world namespace has many applications with very different requirements. There is no one value that works for everyone.

## ResourceQuotas

A *ResourceQuota* policy provides constraints that limit aggregate resource consumption per namespace. Let's define 2 of them, one for resources:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: resources
  namespace: testapp
spec:
  hard:
    requests.cpu: "1"
    requests.memory: "1Gi"
    limits.cpu: "2"
    limits.memory: "2Gi"
    requests.nvidia.com/gpu: 4
```
, and one for object counts:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: object-counts
  namespace: testapp
spec:
  hard:
    configmaps: "10"
    persistentvolumeclaims: "4"
    pods: "2"
    replicationcontrollers: "20"
    secrets: "10"
    services: "10"
    services.loadbalancers: "2"
```
Most of this configuration is self-explanatory. The word *hard* refers to the maximum amount that is allowed. When we apply these policies, they do not apply to the current state, so in case one of the restrictions is violated, nothing will happen, but future resources will be blocked if they cause violations of policies. Let's first deploy these newly created policies:
```sh
kubectl apply -f policies/policy-resources.yaml
kubectl apply -f policies/policy-object-counts.yaml
```
Let's check that the policies were successfully applied. For the first one, let's call:
```sh
kubectl describe quota resources -n testapp
```
, which returns:
```sh
Name:                    resources
Namespace:               testapp
Resource                 Used   Hard
--------                 ----   ----
limits.cpu               100m   2
limits.memory            100Mi  2Gi
requests.cpu             50m    1
requests.memory          50Mi   1Gi
requests.nvidia.com/gpu  0      4
```
If we call:
```sh
kubectl describe quota object-counts -n testapp
```
, we get:
```sh
Name:                   object-counts
Namespace:              testapp
Resource                Used  Hard
--------                ----  ----
configmaps              1     10
persistentvolumeclaims  0     4
pods                    1     2
replicationcontrollers  0     20
secrets                 0     10
services                1     10
services.loadbalancers  0     2
```
I did set the maximum pod count low, so that we can see this policy in action. So let's scale our deployment to 3 replicas:
```sh
kubectl scale deployment testapp --replicas=3 -n testapp
```
Let's check what happened to our deployment by calling:
```sh
kubectl get deployment testapp -n testapp
```
This returns:
```sh
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
testapp   2/3     2            2           164m
```
, where we notice that the `k8s` policy only allowed one more pod to be created, as the maximum is 2. We should see the same update in used pods in the policy. Let's call:
```sh
kubectl describe quota object-counts -n testapp
```
, again. This now returns:
```sh
Name:                   object-counts
Namespace:              testapp
Resource                Used  Hard
--------                ----  ----
configmaps              1     10
persistentvolumeclaims  0     4
pods                    2     2
replicationcontrollers  0     20
secrets                 0     10
services                1     10
services.loadbalancers  0     2
```
Here we see that the number of pods used reached the maximum allowed limit, so the policies work as expected.

## NetworkPolicies

*NetworkPolicies* allow you to specify rules for traffic flow within the cluster, between Pods and the outside world. Note that your cluster must use a network plugin that supports *NetworkPolicy* enforcement.

If your cluster does not have a network plugin, consider installing `calico`. To do this, let's first download the required yaml files:
```sh
curl -o calico/tigera-operator.yaml https://raw.githubusercontent.com/projectcalico/calico/v3.31.3/manifests/tigera-operator.yaml
curl -o calico/tcustom-resources.yaml https://raw.githubusercontent.com/projectcalico/calico/v3.31.3/manifests/custom-resources.yaml
```
, and apply them afterwards:
```sh
kubectl apply -f calico
```

Since we only have one application, let's create a second one. The deployment is:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: curl
  namespace: testapp2
  labels:
    app: curl
spec:
  containers:
  - name: curl
    image: curlimages/curl:latest
    command: ["sleep", "1d"]
```
, and it's namespace is:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: testapp2
```
Now we can deploy it:
```sh
kubectl apply -f testapp2
```

Let's test connectivity between the 2 apps, which reside in different namespaces. If we call:
```sh
kubectl exec -n testapp2 curl -- curl -sS http://testapp-service.testapp.svc.cluster.local
```
, we get:
```sh
Test App is Working!
```
, which is the output of our first application, so everything works as expected.

But it is a good idea to not allow trafic between namespaces, so let's create a policy to not allow outside trafic for our first application:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: testapp-only-same-namespace
  namespace: testapp
spec:
  podSelector:
    matchLabels:
      app: testapp
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector: {}
```
, and apply it:
```sh
kubectl apply -f policies/policy-testapp-only-same-namespace.yaml
```
Let's see if it works. If we now call:
```sh
kubectl exec -n testapp2 curl -- curl -sS http://testapp-service.testapp.svc.cluster.local
```
again, we get:
```sh
curl: (28) Failed to connect to testapp-service.testapp.svc.cluster.local port 80 after 136040 ms: Could not connect to server
command terminated with exit code 28
```

## Cleanup

If you followed along, run the command to clean everything up:
```sh
kubectl delete -f testapp
kubectl delete -f testapp2
kubectl delete -f policies
kubectl delete -f calico
```
