# k3s 2-VM Demo — Full Build, Start to Finish

A complete walkthrough: two VirtualBox VMs → a working k3s cluster → three apps running on it. Follow this top to bottom even if you've never touched Kubernetes before, nothing here assumes a cluster already exists.

Full blog post here: https://dasabhijeet.substack.com/p/i-didnt-understand-kubernetes-until

## What You End Up With
- 1 control plane VM (`k3s-cp`) — runs no app pods, admin-only
- 1 worker VM (`k3s-worker`) — runs every app pod
- 3 demo apps (Python, Node.js, Nginx), all pulled from public Docker images — no build step

## Prerequisites
- VirtualBox installed on your machine
- Ubuntu Server 24.04 LTS ISO downloaded (https://ubuntu.com/download/server)
- ~20 minutes

---

## Step 1 — Create a host-only network (one-time, shared by both VMs)

VirtualBox Manager → **Tools → Network Manager → Host-only Networks → Create**. This gives you a private network, typically `192.168.56.1/24`. Leave its DHCP server **disabled** — IPs are set manually in Step 4.

## Step 2 — Create the two VMs

**`k3s-cp`** (control plane): 2 vCPU, 2 GB RAM, 20 GB disk.
**`k3s-worker`** (worker): 2 vCPU, 4 GB RAM, 20 GB disk.

For both, in VM Settings → Network:
- Adapter 1: **NAT** (internet access for installing packages)
- Adapter 2: **Host-only** (select the network from Step 1 — this is how the two VMs reach each other)

Attach the Ubuntu Server ISO to each VM and boot it.

## Step 3 — Install Ubuntu Server 24.04 on both VMs

Defaults throughout the installer. Set the hostname to `k3s-cp` on one VM and `k3s-worker` on the other. On the install screen, tick **Install OpenSSH server** so you can SSH in afterward.

## Step 4 — Set a static IP on each VM

Find the host-only interface name first:
```bash
ip -br a
```
It's usually `enp0s8` (the second NIC).

**On `k3s-cp`:**
```bash
sudo netplan set ethernets.enp0s8.dhcp4=false
sudo netplan set ethernets.enp0s8.addresses="[192.168.56.10/24]"
sudo netplan apply
```

**On `k3s-worker`:**
```bash
sudo netplan set ethernets.enp0s8.dhcp4=false
sudo netplan set ethernets.enp0s8.addresses="[192.168.56.11/24]"
sudo netplan apply
```

Confirm they can reach each other:
```bash
ping -c 2 192.168.56.11      # run this from k3s-cp
```

## Step 5 — Install k3s on the control plane

On `k3s-cp`:
```bash
curl -sfL https://get.k3s.io | sh -s - server \
  --disable traefik \
  --node-taint CriticalAddonsOnly=true:NoExecute \
  --node-ip=192.168.56.10
```
The taint keeps this node admin-only — every app will run on the worker instead.

Check it's up:
```bash
sudo k3s kubectl get nodes
```

Get the join token (you'll need it in the next step):
```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

## Step 6 — Join the worker to the cluster

On `k3s-worker`, using the token from Step 5:
```bash
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.56.10:6443 K3S_TOKEN=<paste-token-here> sh -s - --node-ip=192.168.56.11
```

Back on `k3s-cp`, confirm both nodes are up:
```bash
sudo k3s kubectl get nodes
```
You should see `k3s-cp` and `k3s-worker`, both `Ready`.

## Step 7 — Make `kubectl` usable without typing `sudo k3s` every time

On `k3s-cp`:
```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```
From here on, plain `kubectl` works.

## Step 8 — Clone this repo and deploy the three apps

Do this on `k3s-cp`:
```bash
git clone <this-repo-url>
cd <repo-folder>
cp .env.example .env      # edit CP_IP / WORKER_IP if yours differ from the defaults above

kubectl apply -f manifests/python-hello.yaml
kubectl apply -f manifests/node-hello.yaml
kubectl apply -f manifests/nginx-hello.yaml
```

Confirm all three landed on the worker (not the control plane — the taint from Step 5 enforces this):
```bash
kubectl get pods -o wide
```

## Step 9 — Test each app

From anywhere that can reach `k3s-worker`'s IP:
```bash
curl http://192.168.56.11:30080/   # Python
curl http://192.168.56.11:30081/   # Node.js
curl http://192.168.56.11:30082/   # Nginx
```

## Step 10 — Tear down (optional)

```bash
kubectl delete -f manifests/python-hello.yaml
kubectl delete -f manifests/node-hello.yaml
kubectl delete -f manifests/nginx-hello.yaml
```

---

## Project Structure
```
.
├── manifests/
│   ├── python-hello.yaml   # in28min/hello-world-python, port 5000
│   ├── node-hello.yaml     # paulbouwer/hello-kubernetes, port 8080
│   └── nginx-hello.yaml    # nginx:alpine, port 80
├── .env.example            # IPs + ports reference, used in Step 8
└── README.md
```

## Notes
- No Dockerfiles, no private registry, no `docker build` anywhere in this path — every image is pulled straight from Docker Hub by the worker's kubelet.
- NodePorts are fixed (`30080`/`30081`/`30082`) to match `.env.example` — if you change one, change both.
- Want to see what happens when the worker VM dies and pods have to reschedule? That's a separate failover exercise, not covered in this quickstart — this repo only covers getting the cluster running.
