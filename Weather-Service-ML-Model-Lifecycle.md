This page documents how the trained machine learning model is prepared, distributed, and updated across the cluster nodes for inference.

## Overview

Our trained model (≤ 15 GB) is required on all cluster nodes for inference.  
Because the model updates rarely and our cluster size is small (3 nodes), we use **Ansible** to push the model to each node via `rsync`. This approach avoids the operational complexity of shared storage while ensuring consistent, versioned model deployments.

The lifecycle consists of:

1. **Local Training** – Model is trained locally or on a dedicated training machine.
    
2. **Staging** – Trained model is copied to a staging directory on the Ansible control machine.
    
3. **Distribution** – Ansible `synchronize` pushes the model to each cluster node.
    
4. **Activation** – A symlink `current` points to the active model version on each node.
    
5. **Update** – A new version is pushed, and the symlink is updated.
    
6. **Consumption** – Application workloads read the model from the `current` symlink.

---
## Directory Structure

On the **control machine** (Ansible host):

```bash
/srv/models/   
	v1/     
		model.bin     
		config.json   
	v2/     
		...
```

On **cluster nodes**:

```bash
/opt/models/
	v1/
		current -> /opt/models/v1
```

---

## Deployment Process

### 1. Place model in staging

After training, copy the model directory to the Ansible control machine:

```bash
cp -r model/ /srv/models/v1/
```

Each model version is stored under `/srv/models/<version>/`.

---

### 2. Distribute with Ansible

Run Ansible playbook.

### 3. Update to a new model version

1. Stage the new version on the control machine:
    
	```bash
	scp -r model/ ansible-control:/srv/models/v2/
	```
    
2. Change `model_version` in the playbook vars (or pass as an extra var):
    
	```bash
	ansible-playbook -i inventory deploy-model.yml -e model_version=v2
	```
    
3. The `current` symlink is updated, making the new model live instantly.

---

## Benefits of This Approach

- **Simplicity** – No extra storage services required.
    
- **Versioning** – Multiple versions can coexist; rollbacks are simple.
    
- **Consistency** – All nodes receive identical model data.
    
- **Automation** – Fully integrated into our Ansible-based infrastructure provisioning.

---

## Integration with Application

Our workloads are configured to read the model from:

```bash
/opt/models/current
```

This path remains constant; only the symlink target changes during updates.  
This design ensures zero code changes for model upgrades.