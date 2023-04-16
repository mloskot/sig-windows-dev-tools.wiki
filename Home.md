Personal wiki of `mloskot/sig-windows-dev-tools` forked from https://github.com/kubernetes-sigs/sig-windows-dev-tools

- [[Successful-Run-1]] - primary workstation
- [[Successful-Run-2]] - secondary workstation

## Commands

```
vagrant plugin install vagrant-scp
vagrant scp controlplane:~/.kube/config ./.kubeconfig-sig-windows-dev-tools
```

```
kubectl get nodes --kubeconfig=./.kubeconfig-sig-windows-dev-tools
kubectl get pods -A --kubeconfig=./.kubeconfig-sig-windows-dev-tools
```
