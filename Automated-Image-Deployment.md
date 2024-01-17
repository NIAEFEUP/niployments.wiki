# Using Keel and Harbor for automated image deployment
Keel is an operator for tracking image updates and updating Kubernetes resources accordingly. Apart from polling and webhooks notifications for deployment updates (Deployments, StatefulSet, DaemonSet, Helm), it features an approval system through a Slack bot and update notifications integrated with some chat platforms.

It is a much simpler approach than using a full-fledged GitOps solution like [ArgoCD](https://argoproj.github.io/cd/) or [FluxCD](https://fluxcd.io/). We think the full-blow GitOps approach is overkill for our use case and might contribute negatively to the accumulated technical debt.


> [!WARNING]  
> We assume that Harbor will take the first IP in the range `172.xxx.255.200` and that Keel will take the second `172.xxx.255.201`. Pay attention to places where this might be problematic (cluster config, mainly).

## Deploy the [Harbor](https://goharbor.io/) image registry and [Keel](https://keel.sh)
### Prerequisites
- Helm

The following script installs Harbor using Helm charts and Keel with a Kubernetes manifest.

#### Harbor credentials
- username: admin
- password: Harbor12345

#### Keel credentials
- username: username
- password: password

```bash
chmod +x deploy-dev.sh
./deploy-dev.sh
```

## Create a deployment with Keel annotations for deployment configuration
> [!NOTE]
> Make sure to tag and push your images to Harbor before applying the deployment.

```bash 
docker pull alpine:3.16.3
docker login -u admin -p Harbor12345 172.xxx.255.200:443
docker tag alpine:3.16.3 172.xxx.255.200:443/library/alpine:3.16.3
docker tag alpine:3.16.3 172.xxx.255.200:443/library/alpine:3.16.4
docker tag alpine:3.16.3 172.xxx.255.200:443/library/alpine:3.16.5

docker push 172.xxx.255.200:443/library/alpine:3.16.3
```


Check the provided [example-deployment](./example-deployment.yaml).
More configurations are available in the [Keel documentation](https://keel.sh/docs/).

```bash
kubectl apply -f example-deployment.yaml
```

## Add a webhook in Harbor
Add a webhook for artefact push events in the project with your image. Use the Fully Qualified Domain Name (FQDN) of the keel service and the correct endpoint for Harbor events. FQDNs follow the following pattern in Kubernetes `<service-name>.<namespace>.svc.<cluster-domain>`; usually, the cluster domain is `cluster.local`. It should look something like this:

> http://keel.keel.svc.cluster.local:9300/v1/webhooks/harbor

![Harbor webhook page](./docs-resources/harbor-webhook.png)

## Watch it all from the Keel dashboard
The Keel dashboard shows all the images it tracks and allows some on-the-fly modifications to update policies.

Run the following and watch the container version in the deployment change with it. You can do it through the dashboard or using `kubectl`.

```bash
docker push 172.xxx.255.200:443/library/alpine:3.16.4 # You can do it again with the 3.16.5 tag
kubectl describe deployemnt alpine # Check the iamge tag
```
![Keel dashboard](./docs-resources/keel-dashboard.png)
