# Approach A Deployment Guide (Porch v1alpha1)

## 📋 Prerequisites

- ✅ Nephio management cluster running
- ✅ Porch v1alpha1 installed
- ✅ Workload clusters (my-ran, my-core) registered
- ✅ Multus and Whereabouts deployed
- ✅ Repositories registered with Porch

---

## 🚀 Deployment Steps

### Step 1: Create Blueprint Packages

```bash
cd networking-blueprints

# Create network-intents package
mkdir -p network-intents
cd network-intents

# Create Kptfile (copy from approach-a-complete.yaml)
cat > Kptfile <<'EOF'
# ... paste Kptfile content ...
EOF

# Create network-intents.yaml (copy from approach-a-complete.yaml)
cat > network-intents.yaml <<'EOF'
# ... paste network-intents.yaml content ...
EOF

cd ..

# Create nad-renderer package
mkdir -p nad-renderer
cd nad-renderer

# Create Kptfile
cat > Kptfile <<'EOF'
# ... paste nad-renderer Kptfile ...
EOF

# Create nad-renderer-config.yaml
cat > nad-renderer-config.yaml <<'EOF'
# ... paste nad-renderer-config.yaml ...
EOF

cd ../..

# Commit and push
git add network-intents/ nad-renderer/
git commit -m "Add network-intents and nad-renderer packages for Approach A"
git push origin main
```

---

### Step 2: Create PackageVariant Files

```bash
cd nephio-management-config

# Create the 4 PackageVariant files
mkdir -p packagevariants/networking

cd packagevariants/networking

# Create all 4 files (from approach-a-complete.yaml):
# - network-intents-my-core.yaml
# - nad-renderer-my-core.yaml
# - network-intents-my-ran.yaml
# - nad-renderer-my-ran.yaml
# - kustomization.yaml

# Commit and push
git add .
git commit -m "Add PackageVariants for Approach A"
git push origin main
```

---

### Step 3: Apply Network Intents First

```bash
kubectl config use-context nephio-mgmt

# Apply network-intents PackageVariants ONLY
kubectl apply -f packagevariants/networking/network-intents-my-core.yaml
kubectl apply -f packagevariants/networking/network-intents-my-ran.yaml

# Expected output:
# packagevariant.config.porch.kpt.dev/network-intents-my-core created
# packagevariant.config.porch.kpt.dev/network-intents-my-ran created
```

---

### Step 4: Wait and Monitor

```bash
# Wait for Porch to render (30-60 seconds)
watch -n 5 "kubectl get packagerevisions | grep network-intents"

# Press Ctrl+C when you see them appear

# Check status
kubectl get packagerevisions | grep network-intents

# Expected output:
# nephio-my-core-xxx-network-intents   network-intents   v1   Draft   ...
# nephio-my-ran-xxx-network-intents    network-intents   v1   Draft   ...
```

---

### Step 5: Approve Network Intents

```bash
# Approve network-intents packages
kubectl get packagerevisions -o name | grep network-intents | while read pr; do
  echo "Approving $pr"
  kubectl patch $pr --type=merge -p '{"spec":{"lifecycle":"Published"}}'
done

# Verify approval
kubectl get packagerevisions | grep network-intents

# Expected: Status changed to "Published"
```

---

### Step 6: Wait for Git Commits

```bash
# Wait for Porch to commit to downstream repos (30-60 seconds)
echo "Waiting for commits to downstream repos..."
sleep 60

# Verify in downstream repos
cd ../../../nephio-my-core
git pull

ls -la
# Expected to see: network-intents/ directory

cd network-intents
ls -la
# Expected to see: Kptfile, network-intents.yaml

cd ../../../nephio-my-ran
git pull

ls -la
# Expected to see: network-intents/ directory
```

---

### Step 7: Apply NAD Renderer

```bash
cd nephio-management-config

kubectl config use-context nephio-mgmt

# NOW apply nad-renderer PackageVariants
kubectl apply -f packagevariants/networking/nad-renderer-my-core.yaml
kubectl apply -f packagevariants/networking/nad-renderer-my-ran.yaml

# Expected output:
# packagevariant.config.porch.kpt.dev/nad-renderer-my-core created
# packagevariant.config.porch.kpt.dev/nad-renderer-my-ran created
```

---

### Step 8: Monitor NAD Rendering

```bash
# Wait for rendering (30-60 seconds)
watch -n 5 "kubectl get packagerevisions | grep nad-renderer"

# Press Ctrl+C when they appear

# Check status
kubectl get packagerevisions | grep nad-renderer

# Expected:
# nephio-my-core-xxx-nad-renderer   nad-renderer   v1   Draft   ...
# nephio-my-ran-xxx-nad-renderer    nad-renderer   v1   Draft   ...
```

---

### Step 9: Approve NAD Renderer

```bash
# Approve nad-renderer packages
kubectl get packagerevisions -o name | grep nad-renderer | while read pr; do
  echo "Approving $pr"
  kubectl patch $pr --type=merge -p '{"spec":{"lifecycle":"Published"}}'
done

# Verify
kubectl get packagerevisions | grep nad-renderer
```

---

### Step 10: Verify NADs Created

```bash
# Wait for commits
sleep 60

# Check downstream repos
cd ../nephio-my-core
git pull

cd nad-renderer
ls -la

# Expected to see NAD YAML files:
# - control-plane-net.yaml
# - user-plane-net.yaml

# Check content
cat control-plane-net.yaml

# Should show macvlan NAD configuration
```

---

### Step 11: Verify NADs on Clusters

```bash
# Check my-core cluster
kubectl --context=my-core get network-attachment-definitions -n free5gc

# Expected output:
# NAME                AGE
# control-plane-net   30s
# user-plane-net      30s

# Check my-ran cluster
kubectl --context=my-ran get network-attachment-definitions -n openairinterface

# Expected output:
# NAME                AGE
# control-plane-net   30s
# user-plane-net      30s
```

---

### Step 12: Inspect NAD Configuration

```bash
# View NAD details on my-core
kubectl --context=my-core get nad control-plane-net -n free5gc -o yaml

# Should show:
# spec:
#   config: |
#     {
#       "cniVersion": "0.3.1",
#       "type": "macvlan",
#       "mode": "bridge",
#       "master": "eth0",
#       "mtu": 1500,
#       "ipam": {
#         "type": "whereabouts",
#         "range": "192.168.10.0/24",
#         "gateway": "192.168.10.1",
#         ...
#       }
#     }
```

---

## ✅ Success Criteria

After completing all steps, you should have:

- ✅ 4 PackageVariants created (2 for intents, 2 for renderer per cluster)
- ✅ All PackageRevisions in "Published" state
- ✅ NetworkIntents committed to downstream repos
- ✅ NADs rendered and committed to downstream repos
- ✅ NADs deployed to both workload clusters (my-ran, my-core)
- ✅ NADs configured with macvlan and whereabouts

---

## 🧪 Test NADs

Create a test pod to verify network attachments work:

```bash
cat <<EOF | kubectl --context=my-core apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: network-test
  namespace: free5gc
  annotations:
    k8s.v1.cni.cncf.io/networks: |
      [
        {"name": "control-plane-net", "interface": "net1"},
        {"name": "user-plane-net", "interface": "net2"}
      ]
spec:
  containers:
  - name: netshoot
    image: nicolaka/netshoot
    command: ["sleep", "3600"]
EOF

# Wait for pod to run
kubectl --context=my-core wait --for=condition=ready pod/network-test -n free5gc --timeout=60s

# Check interfaces
kubectl --context=my-core exec -n free5gc network-test -- ip addr

# Expected output:
# 1: lo: ...
# 2: eth0@if... (Calico)
# 3: net1@if... (macvlan - control-plane-net)
# 4: net2@if... (macvlan - user-plane-net)

# Verify IP addresses
kubectl --context=my-core exec -n free5gc network-test -- ip addr show net1
# Should show IP from 192.168.10.0/24 range

kubectl --context=my-core exec -n free5gc network-test -- ip addr show net2
# Should show IP from 192.168.20.0/24 range

# Clean up
kubectl --context=my-core delete pod network-test -n free5gc
```

---

## 🐛 Troubleshooting

### Issue: nad-renderer can't find NetworkIntents

**Check injector is configured:**
```bash
kubectl describe packagevariant nad-renderer-my-core

# Look for:
# Injectors:
#   Name:     network-intents
#   Group:    nephio.org
#   Version:  v1alpha1
#   Kind:     NetworkIntent
```

**Check NetworkIntents exist in downstream repo:**
```bash
cd nephio-my-core/network-intents
git pull
ls -la

# Should see: network-intents.yaml
# Check content:
cat network-intents.yaml
```

---

### Issue: Packages stuck in Draft

**Check Porch logs:**
```bash
kubectl logs -n porch-system -l app=porch-server --tail=100
```

**Check PackageVariant status:**
```bash
kubectl describe packagevariant network-intents-my-core
kubectl describe packagevariant nad-renderer-my-core
```

---

### Issue: NADs not appearing on cluster

**Check ConfigSync:**
```bash
kubectl --context=my-core get rootsync -n config-management-system

# Should show: SYNCED

# Check ConfigSync logs:
kubectl --context=my-core logs -n config-management-system \
  -l app=reconciler-manager --tail=50
```

**Check what's in downstream repo:**
```bash
cd nephio-my-core/nad-renderer
git pull
ls -la

# Should see NAD YAML files
# If not, nad-fn might have failed
```

---

## 📊 Complete Status Check

Run this comprehensive check:

```bash
#!/bin/bash

echo "=== PackageVariants ==="
kubectl --context=nephio-mgmt get packagevariants | grep -E "network-intents|nad-renderer"

echo ""
echo "=== PackageRevisions ==="
kubectl --context=nephio-mgmt get packagerevisions | grep -E "network-intents|nad-renderer"

echo ""
echo "=== my-core NADs ==="
kubectl --context=my-core get nad -n free5gc

echo ""
echo "=== my-ran NADs ==="
kubectl --context=my-ran get nad -n openairinterface

echo ""
echo "=== my-core ConfigSync ==="
kubectl --context=my-core get rootsync -n config-management-system

echo ""
echo "=== my-ran ConfigSync ==="
kubectl --context=my-ran get rootsync -n config-management-system
```

---

## 🎯 Next Steps

Once NADs are successfully deployed:

1. ✅ Test network attachments with test pods
2. ✅ Deploy hello-world app with network annotations
3. ✅ Deploy Free5GC with macvlan networks
4. ✅ Deploy OAI RAN components

Your Nephio setup is now ready for 5G workloads! 🎉
