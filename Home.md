Welcome to the `mloskot/sig-windows-dev-tools` wiki!

- [[Successful-Run-1]]

## Commands

```
vagrant plugin install vagrant-scp
vagrant scp controlplane:~/.kube/config ./.kubeconfig-sig-windows-dev-tools
```

```
kubectl get nodes --kubeconfig=./.kubeconfig-sig-windows-dev-tools
kubectl get pods -A --kubeconfig=./.kubeconfig-sig-windows-dev-tools
```
