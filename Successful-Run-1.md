First stab at running local cluster, see also https://github.com/kubernetes-sigs/sig-windows-dev-tools/pull/245

## 0. Host Environment

- Secondary workstation: `DEV848`
- Hardware: Intel Xeon Gold 6230 CPU with 40 cores, RAM 64 GB, SSD-s
- Windows 11
- WSL 2 with Ubuntu 22.04 (current default)
- VirtualBox 7.0
- Hyper-V has NOT been disabled


    ```powershell
    C:\> Get-WindowsOptionalFeature -FeatureName Microsoft-Hyper-V-All -Online

    FeatureName      : Microsoft-Hyper-V-All
    DisplayName      : Hyper-V
    Description      : Provides services and management tools for creating and running virtual machines and their resources.
    RestartRequired  : Possible
    State            : Enabled
    CustomProperties :

    C:\> Get-Service | findstr vm
    Running  vmcompute          Hyper-V Host Compute Service
    Stopped  vmicguestinterface Hyper-V Guest Service Interface
    Stopped  vmicheartbeat      Hyper-V Heartbeat Service
    Stopped  vmickvpexchange    Hyper-V Data Exchange Service
    Stopped  vmicrdv            Hyper-V Remote Desktop Virtualizati...
    Stopped  vmicshutdown       Hyper-V Guest Shutdown Service
    Stopped  vmictimesync       Hyper-V Time Synchronization Service
    Stopped  vmicvmsession      Hyper-V PowerShell Direct Service
    Stopped  vmicvss            Hyper-V Volume Shadow Copy Requestor
    Running  vmms               Hyper-V Virtual Machine Management
    ```

## 1. Patch `variables.yaml`

> **NOTICE:** I don't know if these changes have been helpful or essential for the successful run, but after initial failures with the Windows node (see above), I went for a blind shot from the hip and bumped the versions.

- Upgrade Kubernetes to 1.27
- Upgrade Calico to 3.25.1
- Upgrade containerd to 1.7.0
- Optionally, increase RAM and CPUs with hope for better performance of setting up the cluster (host hardware 

<details><summary>Diff with variables.yaml changes</summary>

```diff
diff --git a/variables.yaml b/variables.yaml
index f1ffd68..1fbdff2 100644
--- a/variables.yaml
+++ b/variables.yaml
@@ -1,5 +1,5 @@
 # Kubernetes version, pick major and minor, patch will be the latest released.
-kubernetes_version: "1.26"
+kubernetes_version: "1.27"
 
 # if this options is used BINARIES will be downloaded instead of building from zero
 build_from_source: "false"
@@ -8,16 +8,16 @@ build_from_source: "false"
 pod_cidr: "100.244.0.0/16"
 
 # containerd version
-containerd_version: "1.6.15"
-calico_version: "3.25.0"
+containerd_version: "1.7.0"
+calico_version: "3.25.1"
 
 ## Linux settings
 k8s_linux_kubelet_nodeip: "10.20.30.10"
 windows_node_ip: "10.20.30.11"
-windows_ram: 6048
-linux_ram: 4096
-linux_cpus: 2
-windows_cpus: 4
+windows_ram: 8192
+linux_ram: 8192
+linux_cpus: 4
+windows_cpus: 8
 
 ## CHOOSE YOUR CNI ($)
 # cni: "calico" || "antrea"
```

</details>

## 2. Run `make all`

Inside WSL terminal (Ubuntu 22.04) run:

```shell
export VAGRANT=/mnt/c/HashiCorp/Vagrant/bin/vagrant.exe
cd sig-windows-dev-tools
make all
```

<details><summary>Full make all log</summary>

```
$ make all
cni: calico
==> winw1: VM not created. Moving on...
==> controlplane: VM not created. Moving on...
clean
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100    24  100    24    0     0     31      0 --:--:-- --:--:-- --:--:--    31
Using Kubernetes version v1.27.1-1-95feac5269be09 from upstream
build
...snip...
vagrant phase
making mock kubejoin file to keep Vagrantfile happy in sync/shared
######################################
Retry vagrant up if the first time the windows node failed
Starting the control plane
######################################
cni: calico
calico: 3.25.1; containerd: 1.7.0
Bringing machine 'controlplane' up with 'virtualbox' provider...
==> controlplane: Importing base box 'roboxes/ubuntu2004'...
==> controlplane: Matching MAC address for NAT networking...
==> controlplane: Checking if box 'roboxes/ubuntu2004' version '4.2.14' is up to date...
==> controlplane: Setting the name of the VM: sig-windows-dev-tools_controlplane_1681513091473_37066
==> controlplane: Clearing any previously set network interfaces...
==> controlplane: Preparing network interfaces based on configuration...
    controlplane: Adapter 1: nat
    controlplane: Adapter 2: hostonly
==> controlplane: Forwarding ports...
    controlplane: 22 (guest) => 2222 (host) (adapter 1)
==> controlplane: Running 'pre-boot' VM customizations...
==> controlplane: Booting VM...
==> controlplane: Waiting for machine to boot. This may take a few minutes...
    controlplane: SSH address: 127.0.0.1:2222
    controlplane: SSH username: vagrant
    controlplane: SSH auth method: private key
    controlplane:
    controlplane: Vagrant insecure key detected. Vagrant will automatically replace
    controlplane: this with a newly generated keypair for better security.
    controlplane:
    controlplane: Inserting generated public key within guest...
    controlplane: Removing insecure key from the guest if it's present...
    controlplane: Key inserted! Disconnecting and reconnecting using new SSH key...
==> controlplane: Machine booted and ready!
[controlplane] A Virtualbox Guest Additions installation was found but no tools to rebuild or start them.
Reading package lists...
...snip...
update-initramfs: Generating /boot/initrd.img-5.4.0-139-generic
Unmounting Virtualbox Guest Additions ISO from: /mnt
==> controlplane: Checking for guest additions in VM...
==> controlplane: Setting hostname...
==> controlplane: Configuring and enabling network interfaces...
==> controlplane: Mounting shared folders...
    controlplane: /var/sync/linux => F:/Kubernetes/sig-windows-dev-tools/sync/linux
    controlplane: /var/sync/forked => F:/Kubernetes/sig-windows-dev-tools/forked
    controlplane: /var/sync/shared => F:/Kubernetes/sig-windows-dev-tools/sync/shared
==> controlplane: Running provisioner: shell...
    controlplane: Running: C:/Users/mateuszl/AppData/Local/Temp/vagrant-shell20230415-22620-zki8o8.sh
    controlplane: ARGS: 1.27 10.20.30.10 100.244.0.0/16
    controlplane: Using 1.27 as the Kubernetes version
    controlplane: Setting up internet connectivity to /etc/resolv.conf
    controlplane: nameserver 8.8.8.8
    controlplane: nameserver 1.1.1.1
    controlplane: now curling to add keys...
    controlplane: Warning: apt-key output should not be parsed (stdout is not a terminal)
    controlplane: OK
    controlplane: deb https://apt.kubernetes.io/ kubernetes-xenial main
    controlplane: SWDT: Running apt get update -y
    controlplane: Hit:1 http://security.ubuntu.com/ubuntu focal-security InRelease
    controlplane: Hit:2 http://us.archive.ubuntu.com/ubuntu focal InRelease
    controlplane: Hit:4 http://us.archive.ubuntu.com/ubuntu focal-updates InRelease
    controlplane: Hit:5 http://us.archive.ubuntu.com/ubuntu focal-backports InRelease
    controlplane: Get:3 https://packages.cloud.google.com/apt kubernetes-xenial InRelease [8,993 B]
    controlplane: Get:6 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 Packages [65.7 kB]
    controlplane: Fetched 74.7 kB in 3s (21.7 kB/s)
    controlplane: Reading package lists...
    controlplane: overlay
    controlplane: br_netfilter
    controlplane: SWDT: Running modprobes
    controlplane: net.bridge.bridge-nf-call-iptables  = 1
    controlplane: net.ipv4.ip_forward                 = 1
    controlplane: net.bridge.bridge-nf-call-ip6tables = 1
    controlplane: * Applying /etc/sysctl.d/10-console-messages.conf ...
    controlplane: kernel.printk = 4 4 1 7
    controlplane: * Applying /etc/sysctl.d/10-ipv6-privacy.conf ...
    controlplane: net.ipv6.conf.all.use_tempaddr = 2
    controlplane: net.ipv6.conf.default.use_tempaddr = 2
    controlplane: * Applying /etc/sysctl.d/10-kernel-hardening.conf ...
    controlplane: kernel.kptr_restrict = 1
    controlplane: * Applying /etc/sysctl.d/10-link-restrictions.conf ...
    controlplane: fs.protected_hardlinks = 1
    controlplane: fs.protected_symlinks = 1
    controlplane: * Applying /etc/sysctl.d/10-magic-sysrq.conf ...
    controlplane: kernel.sysrq = 176
    controlplane: * Applying /etc/sysctl.d/10-network-security.conf ...
    controlplane: net.ipv4.conf.default.rp_filter = 2
    controlplane: net.ipv4.conf.all.rp_filter = 2
    controlplane: * Applying /etc/sysctl.d/10-ptrace.conf ...
    controlplane: kernel.yama.ptrace_scope = 1
    controlplane: * Applying /etc/sysctl.d/10-zeropage.conf ...
    controlplane: vm.mmap_min_addr = 65536
    controlplane: * Applying /usr/lib/sysctl.d/50-default.conf ...
    controlplane: net.ipv4.conf.default.promote_secondaries = 1
    controlplane: sysctl: setting key "net.ipv4.conf.all.promote_secondaries": Invalid argument
    controlplane: net.ipv4.ping_group_range = 0 2147483647
    controlplane: net.core.default_qdisc = fq_codel
    controlplane: fs.protected_regular = 1
    controlplane: fs.protected_fifos = 1
    controlplane: * Applying /usr/lib/sysctl.d/50-pid-max.conf ...
    controlplane: kernel.pid_max = 4194304
    controlplane: * Applying /etc/sysctl.d/99-kubernetes-cri.conf ...
    controlplane: net.bridge.bridge-nf-call-iptables = 1
    controlplane: net.ipv4.ip_forward = 1
    controlplane: net.bridge.bridge-nf-call-ip6tables = 1
    controlplane: * Applying /etc/sysctl.d/99-sysctl.conf ...
    controlplane: net.ipv6.conf.all.disable_ipv6 = 1
    controlplane: * Applying /usr/lib/sysctl.d/protect-links.conf ...
    controlplane: fs.protected_fifos = 1
    controlplane: fs.protected_hardlinks = 1
    controlplane: fs.protected_regular = 2
    controlplane: fs.protected_symlinks = 1
    controlplane: * Applying /etc/sysctl.conf ...
    controlplane: net.ipv6.conf.all.disable_ipv6 = 1
    controlplane: SWDT installing kubelet, kubeadm, kubectl will overwrite them later as needeed...
    controlplane: Reading package lists...
    controlplane: Building dependency tree...
    controlplane: Reading state information...
    controlplane: The following additional packages will be installed:
    controlplane:   conntrack cri-tools ebtables kubernetes-cni socat
    controlplane: Suggested packages:
    controlplane:   nftables
    controlplane: The following NEW packages will be installed:
    controlplane:   conntrack cri-tools ebtables kubeadm kubectl kubelet kubernetes-cni socat
    controlplane: 0 upgraded, 8 newly installed, 0 to remove and 70 not upgraded.
    controlplane: Need to get 85.9 MB of archives.
    controlplane: After this operation, 329 MB of additional disk space will be used.
    controlplane: Get:1 http://us.archive.ubuntu.com/ubuntu focal/main amd64 conntrack amd64 1:1.4.5-2 [30.3 kB]
    controlplane: Get:2 http://us.archive.ubuntu.com/ubuntu focal/main amd64 ebtables amd64 2.0.11-3build1 [80.3 kB]
    controlplane: Get:6 http://us.archive.ubuntu.com/ubuntu focal/main amd64 socat amd64 1.7.3.3-2 [323 kB]
    controlplane: Get:3 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 cri-tools amd64 1.26.0-00 [18.9 MB]
    controlplane: Get:4 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 kubernetes-cni amd64 1.2.0-00 [27.6 MB]
    controlplane: Get:5 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 kubelet amd64 1.27.1-00 [18.7 MB]
    controlplane: Get:7 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 kubectl amd64 1.27.1-00 [10.2 MB]
    controlplane: Get:8 https://packages.cloud.google.com/apt kubernetes-xenial/main amd64 kubeadm amd64 1.27.1-00 [9,928 kB]
    controlplane: dpkg-preconfigure: unable to re-open stdin: No such file or directory
    controlplane: Fetched 85.9 MB in 2min 52s (499 kB/s)
    controlplane: Selecting previously unselected package conntrack.
(Reading database ... 117499 files and directories currently installed.)
    controlplane: Preparing to unpack .../0-conntrack_1%3a1.4.5-2_amd64.deb ...
    controlplane: Unpacking conntrack (1:1.4.5-2) ...
    controlplane: Selecting previously unselected package cri-tools.
    controlplane: Preparing to unpack .../1-cri-tools_1.26.0-00_amd64.deb ...
    controlplane: Unpacking cri-tools (1.26.0-00) ...
    controlplane: Selecting previously unselected package ebtables.
    controlplane: Preparing to unpack .../2-ebtables_2.0.11-3build1_amd64.deb ...
    controlplane: Unpacking ebtables (2.0.11-3build1) ...
    controlplane: Selecting previously unselected package kubernetes-cni.
    controlplane: Preparing to unpack .../3-kubernetes-cni_1.2.0-00_amd64.deb ...
    controlplane: Unpacking kubernetes-cni (1.2.0-00) ...
    controlplane: Selecting previously unselected package socat.
    controlplane: Preparing to unpack .../4-socat_1.7.3.3-2_amd64.deb ...
    controlplane: Unpacking socat (1.7.3.3-2) ...
    controlplane: Selecting previously unselected package kubelet.
    controlplane: Preparing to unpack .../5-kubelet_1.27.1-00_amd64.deb ...
    controlplane: Unpacking kubelet (1.27.1-00) ...
    controlplane: Selecting previously unselected package kubectl.
    controlplane: Preparing to unpack .../6-kubectl_1.27.1-00_amd64.deb ...
    controlplane: Unpacking kubectl (1.27.1-00) ...
    controlplane: Selecting previously unselected package kubeadm.
    controlplane: Preparing to unpack .../7-kubeadm_1.27.1-00_amd64.deb ...
    controlplane: Unpacking kubeadm (1.27.1-00) ...
    controlplane: Setting up conntrack (1:1.4.5-2) ...
    controlplane: Setting up kubectl (1.27.1-00) ...
    controlplane: Setting up ebtables (2.0.11-3build1) ...
    controlplane: Setting up socat (1.7.3.3-2) ...
    controlplane: Setting up cri-tools (1.26.0-00) ...
    controlplane: Setting up kubernetes-cni (1.2.0-00) ...
    controlplane: Setting up kubelet (1.27.1-00) ...
    controlplane: Created symlink /etc/systemd/system/multi-user.target.wants/kubelet.service → /lib/systemd/system/kubelet.service.
    controlplane: Setting up kubeadm (1.27.1-00) ...
    controlplane: Processing triggers for man-db (2.9.1-1) ...
    controlplane: kubelet set on hold.
    controlplane: kubeadm set on hold.
    controlplane: kubectl set on hold.
    controlplane: Configuring Containerd
    controlplane: Reading package lists...
    controlplane: Building dependency tree...
    controlplane: Reading state information...
    controlplane: lsb-release is already the newest version (11.1.0ubuntu2).
    controlplane: ca-certificates is already the newest version (20211016ubuntu0.20.04.1).
    controlplane: gnupg is already the newest version (2.2.19-3ubuntu2.2).
    controlplane: 0 upgraded, 0 newly installed, 0 to remove and 70 not upgraded.
    controlplane: Hit:1 http://security.ubuntu.com/ubuntu focal-security InRelease
    controlplane: Hit:2 http://us.archive.ubuntu.com/ubuntu focal InRelease
    controlplane: Get:3 https://download.docker.com/linux/ubuntu focal InRelease [57.7 kB]
    controlplane: Hit:5 http://us.archive.ubuntu.com/ubuntu focal-updates InRelease
    controlplane: Hit:6 http://us.archive.ubuntu.com/ubuntu focal-backports InRelease
    controlplane: Get:7 https://download.docker.com/linux/ubuntu focal/stable amd64 Packages [26.8 kB]
    controlplane: Hit:4 https://packages.cloud.google.com/apt kubernetes-xenial InRelease
    controlplane: Fetched 84.5 kB in 2s (47.3 kB/s)
    controlplane: Reading package lists...
    controlplane: Reading package lists...
    controlplane: Building dependency tree...
    controlplane: Reading state information...
    controlplane: The following NEW packages will be installed:
    controlplane:   containerd.io
    controlplane: 0 upgraded, 1 newly installed, 0 to remove and 70 not upgraded.
    controlplane: Need to get 28.3 MB of archives.
    controlplane: After this operation, 116 MB of additional disk space will be used.
    controlplane: Get:1 https://download.docker.com/linux/ubuntu focal/stable amd64 containerd.io amd64 1.6.20-1 [28.3 MB]
    controlplane: dpkg-preconfigure: unable to re-open stdin: No such file or directory
    controlplane: Fetched 28.3 MB in 2min 38s (179 kB/s)
    controlplane: Selecting previously unselected package containerd.io.
(Reading database ... 117593 files and directories currently installed.)
    controlplane: Preparing to unpack .../containerd.io_1.6.20-1_amd64.deb ...
    controlplane: Unpacking containerd.io (1.6.20-1) ...
    controlplane: Setting up containerd.io (1.6.20-1) ...
    controlplane: Created symlink /etc/systemd/system/multi-user.target.wants/containerd.service → /lib/systemd/system/containerd.service.
    controlplane: Processing triggers for man-db (2.9.1-1) ...
    controlplane: copying /var/sync/linux/bin/kubeadm to node path..
    controlplane: copying /var/sync/linux/bin/kubectl to node path..
    controlplane: copying /var/sync/linux/bin/kubelet to node path..
    controlplane: disabled_plugins = []
    controlplane: imports = []
    controlplane: oom_score = 0
    controlplane: plugin_dir = ""
    controlplane: required_plugins = []
    controlplane: root = "/var/lib/containerd"
    controlplane: state = "/run/containerd"
    controlplane: temp = ""
    controlplane: version = 2
    controlplane:
    controlplane: [cgroup]
    controlplane:   path = ""
    controlplane:
    controlplane: [debug]
    controlplane:   address = ""
    controlplane:   format = ""
    controlplane:   gid = 0
    controlplane:   level = ""
    controlplane:   uid = 0
    controlplane:
    controlplane: [grpc]
    controlplane:   address = "/run/containerd/containerd.sock"
    controlplane:   gid = 0
    controlplane:   max_recv_message_size = 16777216
    controlplane:   max_send_message_size = 16777216
    controlplane:   tcp_address = ""
    controlplane:   tcp_tls_ca = ""
    controlplane:   tcp_tls_cert = ""
    controlplane:   tcp_tls_key = ""
    controlplane:   uid = 0
    controlplane:
    controlplane: [metrics]
    controlplane:   address = ""
    controlplane:   grpc_histogram = false
    controlplane:
    controlplane: [plugins]
    controlplane:
    controlplane:   [plugins."io.containerd.gc.v1.scheduler"]
    controlplane:     deletion_threshold = 0
    controlplane:     mutation_threshold = 100
    controlplane:     pause_threshold = 0.02
    controlplane:     schedule_delay = "0s"
    controlplane:     startup_delay = "100ms"
    controlplane:
    controlplane:   [plugins."io.containerd.grpc.v1.cri"]
    controlplane:     device_ownership_from_security_context = false
    controlplane:     disable_apparmor = false
    controlplane:     disable_cgroup = false
    controlplane:     disable_hugetlb_controller = true
    controlplane:     disable_proc_mount = false
    controlplane:     disable_tcp_service = true
    controlplane:     enable_selinux = false
    controlplane:     enable_tls_streaming = false
    controlplane:     enable_unprivileged_icmp = false
    controlplane:     enable_unprivileged_ports = false
    controlplane:     ignore_image_defined_volumes = false
    controlplane:     max_concurrent_downloads = 3
    controlplane:     max_container_log_line_size = 16384
    controlplane:     netns_mounts_under_state_dir = false
    controlplane:     restrict_oom_score_adj = false
    controlplane:     sandbox_image = "registry.k8s.io/pause:3.6"
    controlplane:     selinux_category_range = 1024
    controlplane:     stats_collect_period = 10
    controlplane:     stream_idle_timeout = "4h0m0s"
    controlplane:     stream_server_address = "127.0.0.1"
    controlplane:     stream_server_port = "0"
    controlplane:     systemd_cgroup = false
    controlplane:     tolerate_missing_hugetlb_controller = true
    controlplane:     unset_seccomp_profile = ""
    controlplane:
    controlplane:     [plugins."io.containerd.grpc.v1.cri".cni]
    controlplane:       bin_dir = "/opt/cni/bin"
    controlplane:       conf_dir = "/etc/cni/net.d"
    controlplane:       conf_template = ""
    controlplane:       ip_pref = ""
    controlplane:       max_conf_num = 1
    controlplane:
    controlplane:     [plugins."io.containerd.grpc.v1.cri".containerd]
    controlplane:       default_runtime_name = "runc"
    controlplane:       disable_snapshot_annotations = true
    controlplane:       discard_unpacked_layers = false
    controlplane:       ignore_rdt_not_enabled_errors = false
    controlplane:       no_pivot = false
    controlplane:       snapshotter = "overlayfs"
    controlplane:
    controlplane:       [plugins."io.containerd.grpc.v1.cri".containerd.default_runtime]
    controlplane:         base_runtime_spec = ""
    controlplane:         cni_conf_dir = ""
    controlplane:         cni_max_conf_num = 0
    controlplane:         container_annotations = []
    controlplane:         pod_annotations = []
    controlplane:         privileged_without_host_devices = false
    controlplane:         runtime_engine = ""
    controlplane:         runtime_path = ""
    controlplane:         runtime_root = ""
    controlplane:         runtime_type = ""
    controlplane:
    controlplane:         [plugins."io.containerd.grpc.v1.cri".containerd.default_runtime.options]
    controlplane:
    controlplane:       [plugins."io.containerd.grpc.v1.cri".containerd.runtimes]
    controlplane:
    controlplane:         [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
    controlplane:           base_runtime_spec = ""
    controlplane:           cni_conf_dir = ""
    controlplane:           cni_max_conf_num = 0
    controlplane:           container_annotations = []
    controlplane:           pod_annotations = []
    controlplane:           privileged_without_host_devices = false
    controlplane:           runtime_engine = ""
    controlplane:           runtime_path = ""
    controlplane:           runtime_root = ""
    controlplane:           runtime_type = "io.containerd.runc.v2"
    controlplane:
    controlplane:           [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
    controlplane:             BinaryName = ""
    controlplane:             CriuImagePath = ""
    controlplane:             CriuPath = ""
    controlplane:             CriuWorkPath = ""
    controlplane:             IoGid = 0
    controlplane:             IoUid = 0
    controlplane:             NoNewKeyring = false
    controlplane:             NoPivotRoot = false
    controlplane:             Root = ""
    controlplane:             ShimCgroup = ""
    controlplane:             SystemdCgroup = false
    controlplane:
    controlplane:       [plugins."io.containerd.grpc.v1.cri".containerd.untrusted_workload_runtime]
    controlplane:         base_runtime_spec = ""
    controlplane:         cni_conf_dir = ""
    controlplane:         cni_max_conf_num = 0
    controlplane:         container_annotations = []
    controlplane:         pod_annotations = []
    controlplane:         privileged_without_host_devices = false
    controlplane:         runtime_engine = ""
    controlplane:         runtime_path = ""
    controlplane:         runtime_root = ""
    controlplane:         runtime_type = ""
    controlplane:
    controlplane:         [plugins."io.containerd.grpc.v1.cri".containerd.untrusted_workload_runtime.options]
    controlplane:
    controlplane:     [plugins."io.containerd.grpc.v1.cri".image_decryption]
    controlplane:       key_model = "node"
    controlplane:
    controlplane:     [plugins."io.containerd.grpc.v1.cri".registry]
    controlplane:       config_path = ""
    controlplane:
    controlplane:       [plugins."io.containerd.grpc.v1.cri".registry.auths]
    controlplane:
    controlplane:       [plugins."io.containerd.grpc.v1.cri".registry.configs]
    controlplane:
    controlplane:       [plugins."io.containerd.grpc.v1.cri".registry.headers]
    controlplane:
    controlplane:       [plugins."io.containerd.grpc.v1.cri".registry.mirrors]
    controlplane:
    controlplane:     [plugins."io.containerd.grpc.v1.cri".x509_key_pair_streaming]
    controlplane:       tls_cert_file = ""
    controlplane:       tls_key_file = ""
    controlplane:
    controlplane:   [plugins."io.containerd.internal.v1.opt"]
    controlplane:     path = "/opt/containerd"
    controlplane:
    controlplane:   [plugins."io.containerd.internal.v1.restart"]
    controlplane:     interval = "10s"
    controlplane:
    controlplane:   [plugins."io.containerd.internal.v1.tracing"]
    controlplane:     sampling_ratio = 1.0
    controlplane:     service_name = "containerd"
    controlplane:
    controlplane:   [plugins."io.containerd.metadata.v1.bolt"]
    controlplane:     content_sharing_policy = "shared"
    controlplane:
    controlplane:   [plugins."io.containerd.monitor.v1.cgroups"]
    controlplane:     no_prometheus = false
    controlplane:
    controlplane:   [plugins."io.containerd.runtime.v1.linux"]
    controlplane:     no_shim = false
    controlplane:     runtime = "runc"
    controlplane:     runtime_root = ""
    controlplane:     shim = "containerd-shim"
    controlplane:     shim_debug = false
    controlplane:
    controlplane:   [plugins."io.containerd.runtime.v2.task"]
    controlplane:     platforms = ["linux/amd64"]
    controlplane:     sched_core = false
    controlplane:
    controlplane:   [plugins."io.containerd.service.v1.diff-service"]
    controlplane:     default = ["walking"]
    controlplane:
    controlplane:   [plugins."io.containerd.service.v1.tasks-service"]
    controlplane:     rdt_config_file = ""
    controlplane:
    controlplane:   [plugins."io.containerd.snapshotter.v1.aufs"]
    controlplane:     root_path = ""
    controlplane:
    controlplane:   [plugins."io.containerd.snapshotter.v1.btrfs"]
    controlplane:     root_path = ""
    controlplane:
    controlplane:   [plugins."io.containerd.snapshotter.v1.devmapper"]
    controlplane:     async_remove = false
    controlplane:     base_image_size = ""
    controlplane:     discard_blocks = false
    controlplane:     fs_options = ""
    controlplane:     fs_type = ""
    controlplane:     pool_name = ""
    controlplane:     root_path = ""
    controlplane:
    controlplane:   [plugins."io.containerd.snapshotter.v1.native"]
    controlplane:     root_path = ""
    controlplane:
    controlplane:   [plugins."io.containerd.snapshotter.v1.overlayfs"]
    controlplane:     root_path = ""
    controlplane:     upperdir_label = false
    controlplane:
    controlplane:   [plugins."io.containerd.snapshotter.v1.zfs"]
    controlplane:     root_path = ""
    controlplane:
    controlplane:   [plugins."io.containerd.tracing.processor.v1.otlp"]
    controlplane:     endpoint = ""
    controlplane:     insecure = false
    controlplane:     protocol = ""
    controlplane:
    controlplane: [proxy_plugins]
    controlplane:
    controlplane: [stream_processors]
    controlplane:
    controlplane:   [stream_processors."io.containerd.ocicrypt.decoder.v1.tar"]
    controlplane:     accepts = ["application/vnd.oci.image.layer.v1.tar+encrypted"]
    controlplane:     args = ["--decryption-keys-path", "/etc/containerd/ocicrypt/keys"]
    controlplane:     env = ["OCICRYPT_KEYPROVIDER_CONFIG=/etc/containerd/ocicrypt/ocicrypt_keyprovider.conf"]
    controlplane:     path = "ctd-decoder"
    controlplane:     returns = "application/vnd.oci.image.layer.v1.tar"
    controlplane:
    controlplane:   [stream_processors."io.containerd.ocicrypt.decoder.v1.tar.gzip"]
    controlplane:     accepts = ["application/vnd.oci.image.layer.v1.tar+gzip+encrypted"]
    controlplane:     args = ["--decryption-keys-path", "/etc/containerd/ocicrypt/keys"]
    controlplane:     env = ["OCICRYPT_KEYPROVIDER_CONFIG=/etc/containerd/ocicrypt/ocicrypt_keyprovider.conf"]
    controlplane:     path = "ctd-decoder"
    controlplane:     returns = "application/vnd.oci.image.layer.v1.tar+gzip"
    controlplane:
    controlplane: [timeouts]
    controlplane:   "io.containerd.timeout.bolt.open" = "0s"
    controlplane:   "io.containerd.timeout.shim.cleanup" = "5s"
    controlplane:   "io.containerd.timeout.shim.load" = "5s"
    controlplane:   "io.containerd.timeout.shim.shutdown" = "3s"
    controlplane:   "io.containerd.timeout.task.state" = "2s"
    controlplane:
    controlplane: [ttrpc]
    controlplane:   address = ""
    controlplane:   gid = 0
    controlplane:   uid = 0
    controlplane: I0414 23:09:19.759551   39370 initconfiguration.go:255] loading configuration from "/var/sync/shared/kubeadm.yaml"
    controlplane: I0414 23:09:19.761847   39370 initconfiguration.go:117] detected and using CRI socket: unix:///var/run/containerd/containerd.sock
    controlplane: I0414 23:09:19.761926   39370 kubelet.go:196] the value of KubeletConfiguration.cgroupDriver is empty; setting it to "systemd"
    controlplane: I0414 23:09:19.767690   39370 version.go:187] fetching Kubernetes version from URL: https://dl.k8s.io/release/stable-1.27.txt
    controlplane: [init] Using Kubernetes version: v1.27.1
    controlplane: [preflight] Running pre-flight checks
    controlplane: I0414 23:09:21.935291   39370 common.go:128] WARNING: tolerating control plane version v1.27.1 as a pre-release version
    controlplane: I0414 23:09:21.935706   39370 checks.go:563] validating Kubernetes and kubeadm version
    controlplane: I0414 23:09:21.935721   39370 checks.go:168] validating if the firewall is enabled and active
    controlplane: I0414 23:09:21.949381   39370 checks.go:203] validating availability of port 6443
    controlplane: I0414 23:09:21.949675   39370 checks.go:203] validating availability of port 10259
    controlplane: I0414 23:09:21.949766   39370 checks.go:203] validating availability of port 10257
    controlplane: I0414 23:09:21.949783   39370 checks.go:280] validating the existence of file /etc/kubernetes/manifests/kube-apiserver.yaml
    controlplane: I0414 23:09:21.949800   39370 checks.go:280] validating the existence of file /etc/kubernetes/manifests/kube-controller-manager.yaml
    controlplane: I0414 23:09:21.949807   39370 checks.go:280] validating the existence of file /etc/kubernetes/manifests/kube-scheduler.yaml
    controlplane: I0414 23:09:21.949813   39370 checks.go:280] validating the existence of file /etc/kubernetes/manifests/etcd.yaml
    controlplane: I0414 23:09:21.949820   39370 checks.go:430] validating if the connectivity type is via proxy or direct
    controlplane: I0414 23:09:21.949835   39370 checks.go:469] validating http connectivity to first IP address in the CIDR
    controlplane: I0414 23:09:21.949851   39370 checks.go:469] validating http connectivity to first IP address in the CIDR
    controlplane: I0414 23:09:21.949858   39370 checks.go:104] validating the container runtime
    controlplane: I0414 23:09:22.007332   39370 checks.go:639] validating whether swap is enabled or not
    controlplane: I0414 23:09:22.007427   39370 checks.go:370] validating the presence of executable crictl
    controlplane: I0414 23:09:22.007449   39370 checks.go:370] validating the presence of executable conntrack
    controlplane: I0414 23:09:22.007470   39370 checks.go:370] validating the presence of executable ip
    controlplane: I0414 23:09:22.007484   39370 checks.go:370] validating the presence of executable iptables
    controlplane: I0414 23:09:22.007523   39370 checks.go:370] validating the presence of executable mount
    controlplane: I0414 23:09:22.007533   39370 checks.go:370] validating the presence of executable nsenter
    controlplane: I0414 23:09:22.007556   39370 checks.go:370] validating the presence of executable ebtables
    controlplane: I0414 23:09:22.007630   39370 checks.go:370] validating the presence of executable ethtool
    controlplane: I0414 23:09:22.007647   39370 checks.go:370] validating the presence of executable socat
    controlplane: I0414 23:09:22.007660   39370 checks.go:370] validating the presence of executable tc
    controlplane: I0414 23:09:22.007675   39370 checks.go:370] validating the presence of executable touch
    controlplane: I0414 23:09:22.007686   39370 checks.go:516] running all checks
    controlplane: I0414 23:09:22.028711   39370 checks.go:401] checking whether the given node name is valid and reachable using net.LookupHost
    controlplane: I0414 23:09:22.028777   39370 checks.go:605] validating kubelet version
    controlplane: I0414 23:09:22.183331   39370 checks.go:130] validating if the "kubelet" service is enabled and active
    controlplane: I0414 23:09:22.196626   39370 checks.go:203] validating availability of port 10250
    controlplane: I0414 23:09:22.196760   39370 checks.go:329] validating the contents of file /proc/sys/net/bridge/bridge-nf-call-iptables
    controlplane: [preflight] Pulling images required for setting up a Kubernetes cluster
    controlplane: [preflight] This might take a minute or two, depending on the speed of your internet connection
    controlplane: [preflight] You can also perform this action in beforehand using 'kubeadm config images pull'
    controlplane: I0414 23:09:22.196865   39370 checks.go:329] validating the contents of file /proc/sys/net/ipv4/ip_forward
    controlplane: I0414 23:09:22.196885   39370 checks.go:203] validating availability of port 2379
    controlplane: I0414 23:09:22.196907   39370 checks.go:203] validating availability of port 2380
    controlplane: I0414 23:09:22.196921   39370 checks.go:243] validating the existence and emptiness of directory /var/lib/etcd
    controlplane: W0414 23:09:22.200379   39370 images.go:80] could not find officially supported version of etcd for Kubernetes v1.27.1, falling back to the nearest etcd version (3.5.7-0)
    controlplane: I0414 23:09:22.200460   39370 checks.go:828] using image pull policy: IfNotPresent
    controlplane: I0414 23:09:22.250946   39370 checks.go:854] pulling: registry.k8s.io/kube-apiserver:v1.27.1
    controlplane: I0414 23:10:46.164268   39370 checks.go:854] pulling: registry.k8s.io/kube-controller-manager:v1.27.1
    controlplane: I0414 23:11:48.151716   39370 checks.go:854] pulling: registry.k8s.io/kube-scheduler:v1.27.1
    controlplane: I0414 23:12:21.827668   39370 checks.go:854] pulling: registry.k8s.io/kube-proxy:v1.27.1
    controlplane: W0414 23:12:52.126987   39370 checks.go:835] detected that the sandbox image "registry.k8s.io/pause:3.6" of the container runtime is inconsistent with that used by kubeadm. It is recommended that using "registry.k8s.io/pause:3.9" as the CRI sandbox image.
    controlplane: I0414 23:12:52.193118   39370 checks.go:854] pulling: registry.k8s.io/pause:3.9
    controlplane: I0414 23:12:58.684420   39370 checks.go:854] pulling: registry.k8s.io/etcd:3.5.7-0
    controlplane: I0414 23:15:56.873636   39370 checks.go:854] pulling: registry.k8s.io/coredns/coredns:v1.10.1
    controlplane: [certs] Using certificateDir folder "/etc/kubernetes/pki"
    controlplane: I0414 23:16:24.487980   39370 certs.go:112] creating a new certificate authority for ca
    controlplane: [certs] Generating "ca" certificate and key
    controlplane: I0414 23:16:24.717176   39370 certs.go:519] validating certificate period for ca certificate
    controlplane: [certs] Generating "apiserver" certificate and key
    controlplane: [certs] apiserver serving cert is signed for DNS names [controlplane kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local] and IPs [10.96.0.1 10.20.30.10]
    controlplane: [certs] Generating "apiserver-kubelet-client" certificate and key
    controlplane: I0414 23:16:25.105668   39370 certs.go:112] creating a new certificate authority for front-proxy-ca
    controlplane: [certs] Generating "front-proxy-ca" certificate and key
    controlplane: I0414 23:16:25.382977   39370 certs.go:519] validating certificate period for front-proxy-ca certificate
    controlplane: [certs] Generating "front-proxy-client" certificate and key
    controlplane: I0414 23:16:25.588490   39370 certs.go:112] creating a new certificate authority for etcd-ca
    controlplane: [certs] Generating "etcd/ca" certificate and key
    controlplane: I0414 23:16:25.970338   39370 certs.go:519] validating certificate period for etcd/ca certificate
    controlplane: [certs] Generating "etcd/server" certificate and key
    controlplane: [certs] etcd/server serving cert is signed for DNS names [controlplane localhost] and IPs [10.20.30.10 127.0.0.1 ::1]
    controlplane: [certs] Generating "etcd/peer" certificate and key
    controlplane: [certs] etcd/peer serving cert is signed for DNS names [controlplane localhost] and IPs [10.20.30.10 127.0.0.1 ::1]
    controlplane: [certs] Generating "etcd/healthcheck-client" certificate and key
    controlplane: [certs] Generating "apiserver-etcd-client" certificate and key
    controlplane: I0414 23:16:26.533376   39370 certs.go:78] creating new public/private key files for signing service account users
    controlplane: [certs] Generating "sa" key and public key
    controlplane: [kubeconfig] Using kubeconfig folder "/etc/kubernetes"
    controlplane: I0414 23:16:26.631048   39370 kubeconfig.go:103] creating kubeconfig file for admin.conf
    controlplane: [kubeconfig] Writing "admin.conf" kubeconfig file
    controlplane: I0414 23:16:26.805805   39370 kubeconfig.go:103] creating kubeconfig file for kubelet.conf
    controlplane: [kubeconfig] Writing "kubelet.conf" kubeconfig file
    controlplane: I0414 23:16:26.932629   39370 kubeconfig.go:103] creating kubeconfig file for controller-manager.conf
    controlplane: [kubeconfig] Writing "controller-manager.conf" kubeconfig file
    controlplane: I0414 23:16:27.238627   39370 kubeconfig.go:103] creating kubeconfig file for scheduler.conf
    controlplane: [kubeconfig] Writing "scheduler.conf" kubeconfig file
    controlplane: I0414 23:16:27.630921   39370 kubelet.go:67] Stopping the kubelet
    controlplane: [kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
    controlplane: [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
    controlplane: [kubelet-start] Starting the kubelet
    controlplane: [control-plane] Using manifest folder "/etc/kubernetes/manifests"
    controlplane: [control-plane] Creating static Pod manifest for "kube-apiserver"
    controlplane: I0414 23:16:27.873591   39370 manifests.go:99] [control-plane] getting StaticPodSpecs
    controlplane: I0414 23:16:27.873958   39370 certs.go:519] validating certificate period for CA certificate
    controlplane: I0414 23:16:27.874222   39370 manifests.go:125] [control-plane] adding volume "ca-certs" for component "kube-apiserver"
    controlplane: I0414 23:16:27.874230   39370 manifests.go:125] [control-plane] adding volume "etc-ca-certificates" for component "kube-apiserver"
    controlplane: I0414 23:16:27.874236   39370 manifests.go:125] [control-plane] adding volume "etc-pki" for component "kube-apiserver"
    controlplane: I0414 23:16:27.874240   39370 manifests.go:125] [control-plane] adding volume "k8s-certs" for component "kube-apiserver"
    controlplane: I0414 23:16:27.874243   39370 manifests.go:125] [control-plane] adding volume "usr-local-share-ca-certificates" for component "kube-apiserver"
    controlplane: I0414 23:16:27.874247   39370 manifests.go:125] [control-plane] adding volume "usr-share-ca-certificates" for component "kube-apiserver"
    controlplane: [control-plane] Creating static Pod manifest for "kube-controller-manager"
    controlplane: I0414 23:16:27.876587   39370 manifests.go:154] [control-plane] wrote static Pod manifest for component "kube-apiserver" to "/etc/kubernetes/manifests/kube-apiserver.yaml"
    controlplane: I0414 23:16:27.876687   39370 manifests.go:99] [control-plane] getting StaticPodSpecs
    controlplane: I0414 23:16:27.876859   39370 manifests.go:125] [control-plane] adding volume "ca-certs" for component "kube-controller-manager"
    controlplane: I0414 23:16:27.876946   39370 manifests.go:125] [control-plane] adding volume "etc-ca-certificates" for component "kube-controller-manager"
    controlplane: I0414 23:16:27.876952   39370 manifests.go:125] [control-plane] adding volume "etc-pki" for component "kube-controller-manager"
    controlplane: I0414 23:16:27.876955   39370 manifests.go:125] [control-plane] adding volume "flexvolume-dir" for component "kube-controller-manager"
    controlplane: I0414 23:16:27.876959   39370 manifests.go:125] [control-plane] adding volume "k8s-certs" for component "kube-controller-manager"
    controlplane: I0414 23:16:27.876963   39370 manifests.go:125] [control-plane] adding volume "kubeconfig" for component "kube-controller-manager"
    controlplane: I0414 23:16:27.876966   39370 manifests.go:125] [control-plane] adding volume "usr-local-share-ca-certificates" for component "kube-controller-manager"
    controlplane: I0414 23:16:27.876970   39370 manifests.go:125] [control-plane] adding volume "usr-share-ca-certificates" for component "kube-controller-manager"
    controlplane: [control-plane] Creating static Pod manifest for "kube-scheduler"
    controlplane: I0414 23:16:27.877640   39370 manifests.go:154] [control-plane] wrote static Pod manifest for component "kube-controller-manager" to "/etc/kubernetes/manifests/kube-controller-manager.yaml"
    controlplane: I0414 23:16:27.877729   39370 manifests.go:99] [control-plane] getting StaticPodSpecs
    controlplane: I0414 23:16:27.877878   39370 manifests.go:125] [control-plane] adding volume "kubeconfig" for component "kube-scheduler"
    controlplane: [etcd] Creating static Pod manifest for local etcd in "/etc/kubernetes/manifests"
    controlplane: I0414 23:16:27.878217   39370 manifests.go:154] [control-plane] wrote static Pod manifest for component "kube-scheduler" to "/etc/kubernetes/manifests/kube-scheduler.yaml"
    controlplane: W0414 23:16:27.878404   39370 images.go:80] could not find officially supported version of etcd for Kubernetes v1.27.1, falling back to the nearest etcd version (3.5.7-0)
    controlplane: I0414 23:16:27.880230   39370 local.go:65] [etcd] wrote Static Pod manifest for a local etcd member to "/etc/kubernetes/manifests/etcd.yaml"
    controlplane: I0414 23:16:27.880334   39370 waitcontrolplane.go:83] [wait-control-plane] Waiting for the API server to be healthy
    controlplane: I0414 23:16:27.880817   39370 loader.go:373] Config loaded from file:  /etc/kubernetes/admin.conf
    controlplane: [wait-control-plane] Waiting for the kubelet to boot up the control plane as static Pods from directory "/etc/kubernetes/manifests". This can take up to 4m0s
    controlplane: I0414 23:16:27.886011   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 3 milliseconds
    controlplane: I0414 23:16:28.566263   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 3 milliseconds
    controlplane: I0414 23:16:28.896612   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 0 milliseconds
    controlplane: I0414 23:16:29.387190   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 0 milliseconds
    controlplane: I0414 23:16:29.896894   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 1 milliseconds
    controlplane: I0414 23:16:30.387261   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 0 milliseconds
    controlplane: I0414 23:16:30.889282   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 1 milliseconds
    controlplane: I0414 23:16:31.389313   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 1 milliseconds
    controlplane: I0414 23:16:31.891430   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 0 milliseconds
    controlplane: I0414 23:16:32.387913   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 0 milliseconds
    controlplane: I0414 23:16:32.894801   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 0 milliseconds
    controlplane: I0414 23:16:33.388463   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 0 milliseconds
    controlplane: I0414 23:16:33.886871   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s  in 0 milliseconds
    controlplane: I0414 23:16:37.287305   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s 500 Internal Server Error in 2896 milliseconds
    controlplane: I0414 23:16:37.393718   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s 500 Internal Server Error in 3 milliseconds
    controlplane: I0414 23:16:37.890627   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s 500 Internal Server Error in 1 milliseconds
    controlplane: I0414 23:16:38.389841   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s 500 Internal Server Error in 2 milliseconds
    controlplane: I0414 23:16:38.889063   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s 500 Internal Server Error in 2 milliseconds
    controlplane: I0414 23:16:39.392045   39370 round_trippers.go:553] GET https://10.20.30.10:6443/healthz?timeout=10s 200 OK in 3 milliseconds
    controlplane: [apiclient] All control plane components are healthy after 11.519086 seconds
    controlplane: I0414 23:16:39.400967   39370 uploadconfig.go:112] [upload-config] Uploading the kubeadm ClusterConfiguration to a ConfigMap
    controlplane: [upload-config] Storing the configuration used in ConfigMap "kubeadm-config" in the "kube-system" Namespace
    controlplane: I0414 23:16:39.428439   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-system/configmaps?timeout=10s 201 Created in 13 milliseconds
    controlplane: I0414 23:16:39.454613   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/namespaces/kube-system/roles?timeout=10s 201 Created in 21 milliseconds
    controlplane: I0414 23:16:39.467576   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/namespaces/kube-system/rolebindings?timeout=10s 201 Created in 12 milliseconds
    controlplane: I0414 23:16:39.467778   39370 uploadconfig.go:126] [upload-config] Uploading the kubelet component config to a ConfigMap
    controlplane: [kubelet] Creating a ConfigMap "kubelet-config" in namespace kube-system with the configuration for the kubelets in the cluster
    controlplane: I0414 23:16:39.494008   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-system/configmaps?timeout=10s 201 Created in 19 milliseconds
    controlplane: I0414 23:16:39.506081   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/namespaces/kube-system/roles?timeout=10s 201 Created in 11 milliseconds
    controlplane: I0414 23:16:39.517154   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/namespaces/kube-system/rolebindings?timeout=10s 201 Created in 9 milliseconds
    controlplane: I0414 23:16:39.519209   39370 uploadconfig.go:131] [upload-config] Preserving the CRISocket information for the control-plane node
    controlplane: I0414 23:16:39.519274   39370 patchnode.go:31] [patchnode] Uploading the CRI Socket information "unix:///var/run/containerd/containerd.sock" to the Node API object "controlplane" as an annotation
    controlplane: I0414 23:16:40.024289   39370 round_trippers.go:553] GET https://10.20.30.10:6443/api/v1/nodes/controlplane?timeout=10s 200 OK in 3 milliseconds
    controlplane: I0414 23:16:40.037395   39370 round_trippers.go:553] PATCH https://10.20.30.10:6443/api/v1/nodes/controlplane?timeout=10s 200 OK in 11 milliseconds
    controlplane: [upload-certs] Skipping phase. Please see --upload-certs
    controlplane: [mark-control-plane] Marking the node controlplane as control-plane by adding the labels: [node-role.kubernetes.io/control-plane node.kubernetes.io/exclude-from-external-load-balancers]
    controlplane: [mark-control-plane] Marking the node controlplane as control-plane by adding the taints [node-role.kubernetes.io/control-plane:NoSchedule]
    controlplane: I0414 23:16:40.542025   39370 round_trippers.go:553] GET https://10.20.30.10:6443/api/v1/nodes/controlplane?timeout=10s 200 OK in 2 milliseconds
    controlplane: I0414 23:16:40.556075   39370 round_trippers.go:553] PATCH https://10.20.30.10:6443/api/v1/nodes/controlplane?timeout=10s 200 OK in 8 milliseconds
    controlplane: [bootstrap-token] Using token: i43qfo.gngtf54bcblctjl1
    controlplane: [bootstrap-token] Configuring bootstrap tokens, cluster-info ConfigMap, RBAC Roles
    controlplane: I0414 23:16:40.562749   39370 round_trippers.go:553] GET https://10.20.30.10:6443/api/v1/namespaces/kube-system/secrets/bootstrap-token-i43qfo?timeout=10s 404 Not Found in 3 milliseconds
    controlplane: I0414 23:16:40.570813   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-system/secrets?timeout=10s 201 Created in 7 milliseconds
    controlplane: [bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to get nodes
    controlplane: I0414 23:16:40.580257   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/clusterroles?timeout=10s 201 Created in 6 milliseconds
    controlplane: I0414 23:16:40.625188   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/clusterrolebindings?timeout=10s 201 Created in 44 milliseconds
    controlplane: [bootstrap-token] Configured RBAC rules to allow Node Bootstrap tokens to post CSRs in order for nodes to get long term certificate credentials
    controlplane: [bootstrap-token] Configured RBAC rules to allow the csrapprover controller automatically approve CSRs from a Node Bootstrap Token
    controlplane: I0414 23:16:40.646666   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/clusterrolebindings?timeout=10s 201 Created in 21 milliseconds
    controlplane: I0414 23:16:40.651020   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/clusterrolebindings?timeout=10s 201 Created in 4 milliseconds
    controlplane: [bootstrap-token] Configured RBAC rules to allow certificate rotation for all node client certificates in the cluster
    controlplane: I0414 23:16:40.661438   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/clusterrolebindings?timeout=10s 201 Created in 4 milliseconds
    controlplane: [bootstrap-token] Creating the "cluster-info" ConfigMap in the "kube-public" namespace
    controlplane: I0414 23:16:40.661938   39370 clusterinfo.go:47] [bootstrap-token] loading admin kubeconfig
    controlplane: I0414 23:16:40.662848   39370 loader.go:373] Config loaded from file:  /etc/kubernetes/admin.conf
    controlplane: I0414 23:16:40.662860   39370 clusterinfo.go:58] [bootstrap-token] copying the cluster from admin.conf to the bootstrap kubeconfig
    controlplane: I0414 23:16:40.663214   39370 clusterinfo.go:70] [bootstrap-token] creating/updating ConfigMap in kube-public namespace
    controlplane: I0414 23:16:40.669376   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-public/configmaps?timeout=10s 201 Created in 6 milliseconds
    controlplane: I0414 23:16:40.669490   39370 clusterinfo.go:84] creating the RBAC rules for exposing the cluster-info ConfigMap in the kube-public namespace
    controlplane: I0414 23:16:40.674743   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/namespaces/kube-public/roles?timeout=10s 201 Created in 5 milliseconds
    controlplane: I0414 23:16:40.684103   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/namespaces/kube-public/rolebindings?timeout=10s 201 Created in 8 milliseconds
    controlplane: [kubelet-finalize] Updating "/etc/kubernetes/kubelet.conf" to point to a rotatable kubelet client certificate and key
    controlplane: I0414 23:16:40.684318   39370 kubeletfinalize.go:90] [kubelet-finalize] Assuming that kubelet client certificate rotation is enabled: found "/var/lib/kubelet/pki/kubelet-client-current.pem"
    controlplane: I0414 23:16:40.686009   39370 loader.go:373] Config loaded from file:  /etc/kubernetes/kubelet.conf
    controlplane: I0414 23:16:40.689228   39370 kubeletfinalize.go:134] [kubelet-finalize] Restarting the kubelet to enable client certificate rotation
    controlplane: I0414 23:16:41.104822   39370 round_trippers.go:553] GET https://10.20.30.10:6443/apis/apps/v1/namespaces/kube-system/deployments?labelSelector=k8s-app%3Dkube-dns 200 OK in 4 milliseconds
    controlplane: I0414 23:16:41.109607   39370 round_trippers.go:553] GET https://10.20.30.10:6443/api/v1/namespaces/kube-system/configmaps/coredns?timeout=10s 404 Not Found in 2 milliseconds
    controlplane: I0414 23:16:41.126408   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-system/configmaps?timeout=10s 201 Created in 16 milliseconds
    controlplane: I0414 23:16:41.137768   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/clusterroles?timeout=10s 201 Created in 10 milliseconds
    controlplane: I0414 23:16:41.157511   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/clusterrolebindings?timeout=10s 201 Created in 17 milliseconds
    controlplane: I0414 23:16:41.164430   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-system/serviceaccounts?timeout=10s 201 Created in 5 milliseconds
    controlplane: I0414 23:16:41.181398   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/apps/v1/namespaces/kube-system/deployments?timeout=10s 201 Created in 14 milliseconds
    controlplane: [addons] Applied essential addon: CoreDNS
    controlplane: I0414 23:16:41.218852   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-system/services?timeout=10s 201 Created in 35 milliseconds
    controlplane: I0414 23:16:41.225137   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-system/configmaps?timeout=10s 201 Created in 5 milliseconds
    controlplane: I0414 23:16:41.241787   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/apps/v1/namespaces/kube-system/daemonsets?timeout=10s 201 Created in 9 milliseconds
    controlplane: I0414 23:16:41.247207   39370 round_trippers.go:553] POST https://10.20.30.10:6443/api/v1/namespaces/kube-system/serviceaccounts?timeout=10s 201 Created in 4 milliseconds
    controlplane: I0414 23:16:41.267941   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/clusterrolebindings?timeout=10s 201 Created in 20 milliseconds
    controlplane: I0414 23:16:41.273898   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/namespaces/kube-system/roles?timeout=10s 201 Created in 5 milliseconds
    controlplane: I0414 23:16:41.283444   39370 round_trippers.go:553] POST https://10.20.30.10:6443/apis/rbac.authorization.k8s.io/v1/namespaces/kube-system/rolebindings?timeout=10s 201 Created in 9 milliseconds
    controlplane: [addons] Applied essential addon: kube-proxy
    controlplane:
    controlplane: Your Kubernetes control-plane has initialized successfully!
    controlplane:
    controlplane: To start using your cluster, you need to run the following as a regular user:
    controlplane:
    controlplane:   mkdir -p $HOME/.kube
    controlplane:   sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    controlplane:   sudo chown $(id -u):$(id -g) $HOME/.kube/config
    controlplane:
    controlplane: Alternatively, if you are the root user, you can run:
    controlplane:
    controlplane:   export KUBECONFIG=/etc/kubernetes/admin.conf
    controlplane:
    controlplane: You should now deploy a pod network to the cluster.
    controlplane: Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
    controlplane:   https://kubernetes.io/docs/concepts/cluster-administration/addons/
    controlplane:
    controlplane: Then you can join any number of worker nodes by running the following on each as root:
    controlplane:
    controlplane: kubeadm join 10.20.30.10:6443 --token i43qfo.gngtf54bcblctjl1 \
    controlplane:       --discovery-token-ca-cert-hash sha256:09b2a1f4aad359f97a52ac0161673557181b66cc058953c0befaf6a6111a6432
    controlplane: I0414 23:16:41.285798   39370 loader.go:373] Config loaded from file:  /etc/kubernetes/admin.conf
    controlplane: I0414 23:16:41.286591   39370 loader.go:373] Config loaded from file:  /etc/kubernetes/admin.conf
    controlplane: serviceaccount/kube-proxy-windows created
    controlplane: clusterrolebinding.rbac.authorization.k8s.io/node:kube-proxy created
    controlplane: clusterrolebinding.rbac.authorization.k8s.io/node:god2 created
    controlplane: clusterrolebinding.rbac.authorization.k8s.io/node:god3 created
    controlplane: clusterrolebinding.rbac.authorization.k8s.io/node:god4 created
    controlplane: Testing controlplane nodes!
    controlplane: NAMESPACE     NAME                                   READY   STATUS    RESTARTS   AGE
    controlplane: kube-system   etcd-controlplane                      0/1     Running   0          2s
    controlplane: kube-system   kube-apiserver-controlplane            0/1     Running   0          2s
    controlplane: kube-system   kube-controller-manager-controlplane   0/1     Running   0          2s
    controlplane: kube-system   kube-scheduler-controlplane            0/1     Running   0          3s
==> controlplane: Running provisioner: shell...
    controlplane: Running: C:/Users/mateuszl/AppData/Local/Temp/vagrant-shell20230415-22620-1d40vaq.sh
    controlplane: running calico installer now with pod_cidr 100.244.0.0/16
    controlplane: node/controlplane untainted
    controlplane: error: taint "node-role.kubernetes.io/master" not found
    controlplane: namespace/calico-system created
    controlplane: namespace/tigera-operator created
    controlplane: customresourcedefinition.apiextensions.k8s.io/bgpconfigurations.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/bgppeers.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/blockaffinities.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/caliconodestatuses.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/clusterinformations.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/felixconfigurations.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/globalnetworkpolicies.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/globalnetworksets.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/hostendpoints.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/ipamblocks.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/ipamconfigs.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/ipamhandles.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/ippools.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/ipreservations.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/kubecontrollersconfigurations.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/networkpolicies.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/networksets.crd.projectcalico.org created
    controlplane: customresourcedefinition.apiextensions.k8s.io/apiservers.operator.tigera.io created
    controlplane: customresourcedefinition.apiextensions.k8s.io/imagesets.operator.tigera.io created
    controlplane: customresourcedefinition.apiextensions.k8s.io/installations.operator.tigera.io created
    controlplane: customresourcedefinition.apiextensions.k8s.io/tigerastatuses.operator.tigera.io created
    controlplane: serviceaccount/tigera-operator created
    controlplane: clusterrole.rbac.authorization.k8s.io/tigera-operator created
    controlplane: clusterrolebinding.rbac.authorization.k8s.io/tigera-operator created
    controlplane: deployment.apps/tigera-operator created
    controlplane: --2023-04-14 23:16:48--  https://raw.githubusercontent.com/projectcalico/calico/v3.25.1/manifests/custom-resources.yaml
    controlplane: Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 185.199.108.133, 185.199.109.133, 185.199.110.133, ...
    controlplane: Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|185.199.108.133|:443... connected.
    controlplane: HTTP request sent, awaiting response... 200 OK
    controlplane: Length: 827 [text/plain]
    controlplane: Saving to: ‘trigera-custom-resource.yaml’
    controlplane:
    controlplane:      0K                                                       100% 45.5M=0s
    controlplane:
    controlplane: 2023-04-14 23:16:48 (45.5 MB/s) - ‘trigera-custom-resource.yaml’ saved [827/827]
    controlplane:
    controlplane: installation.operator.tigera.io/default created
    controlplane: apiserver.operator.tigera.io/default created
    controlplane: installation.operator.tigera.io/default patched
    controlplane: waiting 20s for calico pods...
    controlplane: --2023-04-14 23:17:10--  https://raw.githubusercontent.com/projectcalico/calico/v3.25.1/manifests/calico-windows-vxlan.yaml
    controlplane: Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 185.199.108.133, 185.199.109.133, 185.199.110.133, ...
    controlplane: Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|185.199.108.133|:443... connected.
    controlplane: HTTP request sent, awaiting response... 200 OK
    controlplane: Length: 4157 (4.1K) [text/plain]
    controlplane: Saving to: ‘calico-windows.yaml’
    controlplane:
    controlplane:      0K ....                                                  100% 16.6M=0s
    controlplane:
    controlplane: 2023-04-14 23:17:10 (16.6 MB/s) - ‘calico-windows.yaml’ saved [4157/4157]
    controlplane:
    controlplane: configmap/calico-windows-config created
    controlplane: daemonset.apps/calico-node-windows created
    controlplane:   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
    controlplane:                                  Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100 60.8M  100 60.8M    0     0  1494k      0  0:00:41  0:00:41 --:--:--  961k
    controlplane: Successfully set StrictAffinity to: true
    controlplane: NAME                                       READY   STATUS              RESTARTS   AGE
    controlplane: calico-kube-controllers-789dc4c76b-f458q   0/1     Pending             0          44s
    controlplane: calico-node-2qgph                          0/1     Init:1/2            0          44s
    controlplane: calico-typha-6fbc8d5c5d-fjh8s              0/1     ContainerCreating   0          44s
    controlplane: csi-node-driver-r4j49                      0/2     ContainerCreating   0          44s
*********** vagrant up first run done ~~~~ ENTERING WINDOWS BRINGUP LOOP ***
cni: calico
calico: 3.25.1; containerd: 1.7.0
Bringing machine 'winw1' up with 'virtualbox' provider...
==> winw1: Importing base box 'sig-windows-dev-tools/windows-2019'...
==> winw1: Matching MAC address for NAT networking...
==> winw1: Checking if box 'sig-windows-dev-tools/windows-2019' version '1.0' is up to date...
==> winw1: Setting the name of the VM: sig-windows-dev-tools_winw1_1681514340806_56034
==> winw1: Fixed port collision for 3389 => 3389. Now on port 2200.
==> winw1: Fixed port collision for 22 => 2222. Now on port 2201.
==> winw1: Clearing any previously set network interfaces...
==> winw1: Preparing network interfaces based on configuration...
    winw1: Adapter 1: nat
    winw1: Adapter 2: hostonly
==> winw1: Forwarding ports...
    winw1: 3389 (guest) => 2200 (host) (adapter 1)
    winw1: 5985 (guest) => 55985 (host) (adapter 1)
    winw1: 5986 (guest) => 55986 (host) (adapter 1)
    winw1: 22 (guest) => 2201 (host) (adapter 1)
==> winw1: Running 'pre-boot' VM customizations...
==> winw1: Booting VM...
==> winw1: Waiting for machine to boot. This may take a few minutes...
    winw1: WinRM address: 127.0.0.1:55985
    winw1: WinRM username: vagrant
    winw1: WinRM execution_time_limit: PT2H
    winw1: WinRM transport: negotiate
==> winw1: Machine booted and ready!
[winw1] No Virtualbox Guest Additions installation found.
Copy iso file C:\Program Files\Oracle\VirtualBox\VBoxGuestAdditions.iso into the box $env:TEMP/VBoxGuestAdditions.iso


Attached          : True
BlockSize         : 0
DevicePath        : \\.\CDROM0
FileSize          : 53049344
ImagePath         : C:\Users\vagrant\AppData\Local\Temp/VBoxGuestAdditions.iso
LogicalSectorSize : 2048
Number            : 0
Size              : 53049344
StorageType       : 1
PSComputerName    :



Mounting Virtualbox Guest Additions ISO to: D
Installing Virtualbox Guest Additions 7.0.6 - guest version is unknown
VBoxCertUtil.exe: info: Successfully added 'vbox-sha1.cer' to the trusted publisher store
VBoxCertUtil.exe: info: Successfully added 'vbox-sha1-root.cer' to the trusted publisher store
VBoxCertUtil.exe: info: Successfully added 'vbox-sha1-timestamp-root.cer' to the trusted publisher store
VBoxCertUtil.exe: info: Successfully added 'vbox-sha256.cer' to the trusted publisher store
VBoxCertUtil.exe: info: Successfully added 'vbox-sha256-root.cer' to the trusted publisher store
VBoxCertUtil.exe: info: Successfully added 'vbox-sha256-timestamp-root.cer' to the trusted publisher store
VBoxCertUtil.exe: info: Successfully added 'vbox-sha1.cer' to the root store
VBoxCertUtil.exe: info: Certificate 'vbox-sha1-root.cer' is already present in the Root store and was not re-added or updated.
VBoxCertUtil.exe: info: Successfully added 'vbox-sha1-timestamp-root.cer' to the root store
VBoxCertUtil.exe: info: Successfully added 'vbox-sha256.cer' to the root store
VBoxCertUtil.exe: info: Certificate 'vbox-sha256-root.cer' is already present in the Root store and was not re-added or updated.
VBoxCertUtil.exe: info: Successfully added 'vbox-sha256-timestamp-root.cer' to the root store
Unmounting Virtualbox Guest Additions ISO from: D


Attached          : False
BlockSize         : 0
DevicePath        :
FileSize          : 53049344
ImagePath         : C:\Users\vagrant\AppData\Local\Temp/VBoxGuestAdditions.iso
LogicalSectorSize : 2048
Number            :
Size              : 53049344
StorageType       : 1
PSComputerName    :



==> winw1: Checking for guest additions in VM...
==> winw1: Setting hostname...
==> winw1: Waiting for machine to reboot...
==> winw1: Configuring and enabling network interfaces...
==> winw1: Mounting shared folders...
    winw1: C:/forked => F:/Kubernetes/sig-windows-dev-tools/forked
    winw1: C:/sync/shared => F:/Kubernetes/sig-windows-dev-tools/sync/shared
    winw1: C:/sync/windows => F:/Kubernetes/sig-windows-dev-tools/sync/windows
==> winw1: Running provisioner: shell...
    winw1: Running: sync/windows/0-containerd.ps1 as C:\tmp\vagrant-shell.ps1
    winw1: Stopping  ContainerD & Kubelet
    winw1: Downloading Calico using ContainerD - [calico: 3.25] [containerd: 1.7.0]
    winw1: Installing 7Zip
    winw1: VERBOSE: Using the provider 'PowerShellGet' for searching packages.
    winw1: VERBOSE: Using the provider 'NuGet' for searching packages.
    winw1: VERBOSE: Total package yield:'0' for the specified package '7Zip4PowerShell'.
    winw1: VERBOSE: The -Repository parameter was not specified.  PowerShellGet will use all of the registered repositories.
    winw1: VERBOSE: Getting the provider object for the PackageManagement Provider 'NuGet'.
    winw1: VERBOSE: The specified Location is 'https://www.powershellgallery.com/api/v2' and PackageManagementProvider is 'NuGet'.
    winw1: VERBOSE: Searching repository 'https://www.powershellgallery.com/api/v2/FindPackagesById()?id='7Zip4PowerShell'' for
    winw1: ''.
    winw1: VERBOSE: Total package yield:'1' for the specified package '7Zip4PowerShell'.
    winw1: VERBOSE: Performing the operation "Install Package" on target "Package '7Zip4Powershell' version '2.3.0' from
    winw1: 'PSGallery'.".
    winw1: VERBOSE: The installation scope is specified to be 'CurrentUser'.
    winw1: VERBOSE: The specified module will be installed in 'C:\Users\vagrant\Documents\WindowsPowerShell\Modules'.
    winw1: VERBOSE: The specified Location is 'NuGet' and PackageManagementProvider is 'NuGet'.
    winw1: VERBOSE: Downloading module '7Zip4Powershell' with version '2.3.0' from the repository
    winw1: 'https://www.powershellgallery.com/api/v2'.
    winw1: VERBOSE: Searching repository 'https://www.powershellgallery.com/api/v2/FindPackagesById()?id='7Zip4Powershell'' for
    winw1: ''.
    winw1: VERBOSE: InstallPackage' - name='7Zip4Powershell',
    winw1: version='2.3.0',destination='C:\Users\vagrant\AppData\Local\Temp\2054763731'
    winw1: VERBOSE: DownloadPackage' - name='7Zip4Powershell',
    winw1: version='2.3.0',destination='C:\Users\vagrant\AppData\Local\Temp\2054763731\7Zip4Powershell\7Zip4Powershell.nupkg',
    winw1: uri='https://www.powershellgallery.com/api/v2/package/7Zip4Powershell/2.3.0'
    winw1: VERBOSE: Downloading 'https://www.powershellgallery.com/api/v2/package/7Zip4Powershell/2.3.0'.
    winw1: VERBOSE: Completed downloading 'https://www.powershellgallery.com/api/v2/package/7Zip4Powershell/2.3.0'.
    winw1: VERBOSE: Completed downloading '7Zip4Powershell'.
    winw1: VERBOSE: Hash for package '7Zip4Powershell' does not match hash provided from the server.
    winw1: VERBOSE: InstallPackageLocal' - name='7Zip4Powershell',
    winw1: version='2.3.0',destination='C:\Users\vagrant\AppData\Local\Temp\2054763731'
    winw1: VERBOSE: Catalog file '7Zip4Powershell.cat' is not found in the contents of the module '7Zip4Powershell' being
    winw1: installed.
    winw1: VERBOSE: Module '7Zip4Powershell' was installed successfully to path
    winw1: 'C:\Users\vagrant\Documents\WindowsPowerShell\Modules\7Zip4Powershell\2.3.0'.
    winw1:
    winw1: Name                           Version          Source           Summary
    winw1: ----                           -------          ------           -------
    winw1: 7Zip4Powershell                2.3.0            PSGallery        Powershell module for creating and extracting 7-Zip...
    winw1: Getting ContainerD binaries
    winw1: Downloading https://github.com/containerd/containerd/releases/download/v1.7.0/containerd-1.7.0-windows-amd64.tar.gz to C:\Program Files\containerd\containerd.tar.gz
    winw1: x containerd.exe
    winw1: x ctr.exe
    winw1: x containerd-stress.exe
    winw1: x containerd-shim-runhcs-v1.exe
    winw1: Registering ContainerD as a service
    winw1: time="2023-04-14T16:37:22.206655700-07:00" level=fatal msg="The specified service already exists."
    winw1: Starting ContainerD service
    winw1: Done - please remember to add '--cri-socket "npipe:////./pipe/containerd-containerd"' to your kubeadm join command
    winw1:
    winw1:
==> winw1: Running provisioner: shell...
    winw1: Running: sync/windows/forked.ps1 as C:\tmp\vagrant-shell.ps1
    winw1:
    winw1:
    winw1:     Directory: C:\
    winw1:
    winw1:
    winw1: Mode                LastWriteTime         Length Name
    winw1: ----                -------------         ------ ----
    winw1: d-----        1/21/2022   3:44 AM                k
    winw1:
    winw1:
==> winw1: Running provisioner: shell...
    winw1: Running: sync/shared/kubejoin.ps1 as C:\tmp\vagrant-shell.ps1
    winw1: [preflight] Running pre-flight checks
    winw1: W0414 16:38:28.646150    3292 checks.go:1064] [preflight] WARNING: Couldn't create the interface used for talking to the container runtime: crictl is required by the container runtime: executable file not found in %PATH%
    winw1: [preflight] Reading configuration from the cluster...
    winw1: [preflight] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
    winw1: W0414 16:38:37.833267    3292 initconfiguration.go:120] Usage of CRI endpoints without URL scheme is deprecated and can cause kubelet errors in the future. Automatically prepending scheme "npipe" to the "criSocket" with value "unix:///var/run/unknown.sock". Please update your configuration!
    winw1: W0414 16:38:37.845328    3292 utils.go:69] The recommended value for "authentication.x509.clientCAFile" in "KubeletConfiguration" is: \etc\kubernetes\pki\ca.crt; the provided value is: /etc/kubernetes/pki/ca.crt
    winw1: [kubelet-start] Writing kubelet configuration to file "\\var\\lib\\kubelet\\config.yaml"
    winw1: [kubelet-start] Writing kubelet environment file with flags to file "\\var\\lib\\kubelet\\kubeadm-flags.env"
    winw1: [kubelet-start] Starting the kubelet
    winw1: [kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap...
    winw1:
    winw1: This node has joined the cluster:
    winw1: * Certificate signing request was sent to apiserver and a response was received.
    winw1: * The Kubelet was informed of the new secure connection details.
    winw1:
    winw1: Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
cni: calico
cni: calico
deployment.apps/nginx-deployment created
service/nginx created
deployment.apps/whoami-windows created
service/whoami-windows created
pod/netshoot created
Connection to 127.0.0.1 closed.
cni: calico
deployment.apps/whoami-windows scaled
Connection to 127.0.0.1 closed.
cni: calico
deployment.apps/whoami-windows scaled
Connection to 127.0.0.1 closed.
cni: calico


timed out waiting for the condition on pods/whoami-windows-9d46bfd7-4clgt
timed out waiting for the condition on pods/whoami-windows-9d46bfd7-krnbd
timed out waiting for the condition on pods/whoami-windows-9d46bfd7-ntqg8
Connection to 127.0.0.1 closed.
make: *** [Makefile:60: 3-smoke-test] Error 1
```

</details>

## 3. Check status of nodes

Despite the `make all` above terminated with `3-smoke-test` error the two nodes of the cluster are `Ready`

```shell
$ vagrant ssh controlplane
cni: calico
Last login: Fri Apr 14 23:39:48 2023 from 10.0.2.2
vagrant@controlplane:~$ kubectl get nodes
NAME           STATUS     ROLES           AGE   VERSION
controlplane   Ready      control-plane   23m   v1.27.1-1+95feac5269be09
winw1          NotReady   <none>          67s   v1.27.1-1+95feac5269be09
vagrant@controlplane:~$ kubectl get nodes
NAME           STATUS     ROLES           AGE     VERSION
controlplane   Ready      control-plane   24m     v1.27.1-1+95feac5269be09
winw1          NotReady   <none>          2m22s   v1.27.1-1+95feac5269be09
vagrant@controlplane:~$ kubectl get nodes
NAME           STATUS     ROLES           AGE     VERSION
controlplane   Ready      control-plane   29m     v1.27.1-1+95feac5269be09
winw1          NotReady   <none>          6m55s   v1.27.1-1+95feac5269be09
vagrant@controlplane:~$ kubectl get nodes
NAME           STATUS     ROLES           AGE   VERSION
controlplane   Ready      control-plane   34m   v1.27.1-1+95feac5269be09
winw1          NotReady   <none>          12m   v1.27.1-1+95feac5269be09
vagrant@controlplane:~$ kubectl get nodes
NAME           STATUS   ROLES           AGE   VERSION
controlplane   Ready    control-plane   35m   v1.27.1-1+95feac5269be09
winw1          Ready    <none>          13m   v1.27.1-1+95feac5269be09
vagrant@controlplane:~$ kubectl get nodes
NAME           STATUS   ROLES           AGE   VERSION
controlplane   Ready    control-plane   36m   v1.27.1-1+95feac5269be09
winw1          Ready    <none>          14m   v1.27.1-1+95feac5269be09
```

## 4. Check status of pods

At least one pod on `winw1` node has status `Running`, i.e. `calico-node-windows-bjstr`.

```
vagrant@controlplane:~$ kubectl get pods -A -o wide
NAMESPACE          NAME                                       READY   STATUS              RESTARTS      AGE   IP              NODE           NOMINATED NODE   READINESS GATES
calico-apiserver   calico-apiserver-8bbdd5967-4dc4v           1/1     Running             0             33m   100.244.49.70   controlplane   <none>           <none>
calico-apiserver   calico-apiserver-8bbdd5967-fvrrm           1/1     Running             0             33m   100.244.49.69   controlplane   <none>           <none>
calico-system      calico-kube-controllers-789dc4c76b-f458q   1/1     Running             0             36m   100.244.49.67   controlplane   <none>           <none>
calico-system      calico-node-2qgph                          1/1     Running             0             36m   10.20.30.10     controlplane   <none>           <none>
calico-system      calico-node-windows-bjstr                  1/2     Running             1 (60s ago)   15m   10.20.30.11     winw1          <none>           <none>
calico-system      calico-typha-6fbc8d5c5d-fjh8s              1/1     Running             0             36m   10.20.30.10     controlplane   <none>           <none>
calico-system      csi-node-driver-r4j49                      2/2     Running             0             36m   100.244.49.68   controlplane   <none>           <none>
default            netshoot                                   1/1     Running             0             14m   100.244.49.72   controlplane   <none>           <none>
default            nginx-deployment-7f97bd64fb-h288q          1/1     Running             0             14m   100.244.49.71   controlplane   <none>           <none>
default            whoami-windows-9d46bfd7-4clgt              0/1     ContainerCreating   0             14m   <none>          winw1          <none>           <none>
default            whoami-windows-9d46bfd7-krnbd              0/1     ContainerCreating   0             14m   <none>          winw1          <none>           <none>
default            whoami-windows-9d46bfd7-ntqg8              0/1     ContainerCreating   0             14m   <none>          winw1          <none>           <none>
kube-system        coredns-5d78c9869d-xrpcd                   1/1     Running             0             37m   100.244.49.65   controlplane   <none>           <none>
kube-system        coredns-5d78c9869d-zmtft                   1/1     Running             0             37m   100.244.49.66   controlplane   <none>           <none>
kube-system        etcd-controlplane                          1/1     Running             0             37m   10.20.30.10     controlplane   <none>           <none>
kube-system        kube-apiserver-controlplane                1/1     Running             0             37m   10.20.30.10     controlplane   <none>           <none>
kube-system        kube-controller-manager-controlplane       1/1     Running             0             37m   10.20.30.10     controlplane   <none>           <none>
kube-system        kube-proxy-ms54m                           1/1     Running             0             37m   10.20.30.10     controlplane   <none>           <none>
kube-system        kube-scheduler-controlplane                1/1     Running             0             37m   10.20.30.10     controlplane   <none>           <none>
tigera-operator    tigera-operator-549d4f9bdb-g6k97           1/1     Running             0             37m   10.20.30.10     controlplane   <none>           <none>
```

## 5. Run `kubectl` on host

Download kubeconfig from `controlplane` node:

```shell
vagrant plugin install vagrant-scp
vagrant scp controlplane:~/.kube/config ./.kubeconfig-sig-windows-dev-tools
```

Access cluster resources

```
kubectl get nodes --kubeconfig=./.kubeconfig-sig-windows-dev-tools
kubectl get pods -A --kubeconfig=./.kubeconfig-sig-windows-dev-tools
```