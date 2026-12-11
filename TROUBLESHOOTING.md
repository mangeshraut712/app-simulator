# Troubleshooting

## Minikube shows a pending frontend address

The [Kubernetes quick start](docs/quick-start/kubernetes/README.md) generates
a `LoadBalancer` Service named `frontend-ext`. If its `EXTERNAL-IP` is
`<pending>`, start a tunnel in a separate terminal and leave it running:

```shell
minikube tunnel
```

In your original terminal, check the address Minikube assigned:

```shell
kubectl get service frontend-ext --namespace app-sim
```

Once an address appears in `EXTERNAL-IP`, open
`http://<EXTERNAL-IP>:3333/upload`. The port comes from the frontend's
`exposedPort` in `config.yaml`. You can also use the quick start's local port
forward without starting a tunnel. See [Accessing apps in Minikube](https://minikube.sigs.k8s.io/docs/handbook/accessing/#loadbalancer-access)
for driver-specific details.
