# AWS EBS Storage – Complete Guide

## 1. Introduction to AWS EBS (00:00 – 03:11)

**Amazon Elastic Block Store (EBS):**  
EBS provides block-level storage volumes for EC2 instances. Volumes are persistent and durable, surviving instance stops or terminations.

**Key Features:**
- Persistent storage
- Can be attached/detached from instances
- Supports snapshots for backups
- Multiple volume types (SSD/HDD)

**Use Cases:**
- Databases (MySQL, PostgreSQL, MongoDB)
- Application servers
- File storage
- Boot/root volumes

**Tip:** Match EBS type to workload requirements. Use `io2` or `gp3` for databases, `st1` or `sc1` for archival storage.

---

## 2. Key Points About EBS (03:11 – 11:43)

**Volume Types:**

| Type      | Use Case                  | Performance                   |
|----------|--------------------------|-------------------------------|
| gp3      | General purpose SSD      | Balanced cost & performance  |
| io2      | Provisioned IOPS SSD     | High IOPS for databases      |
| st1      | Throughput Optimized HDD | Large sequential workloads   |
| sc1      | Cold HDD                 | Rarely accessed data         |
| Magnetic | Legacy                   | Not recommended              |

**Size & IOPS:**  
- 1 GB to 16 TB volumes  
- IOPS depends on volume type  

**Snapshots:**  
- Point-in-time backups stored in S3  
- Can restore in same or different regions  

**Encryption:**  
- AWS KMS encryption supported  
- Snapshots of encrypted volumes are automatically encrypted

---

## 3. Creating & Attaching New EBS (11:43 – 14:57)

### Step-by-Step:
1. Go to AWS Console → EC2 → Volumes → Create Volume
2. Select volume type, size, and AZ (must match instance)
3. Attach to EC2 instance: Select volume → Actions → Attach Volume → Choose instance ID & device name (e.g., `/dev/sdf`)

**Tip:** Always attach volumes in the same AZ as your instance.

---

## 4. Modify Size of EBS (14:57 – 16:08)

### Steps:
1. Select volume → Actions → Modify Volume
2. Increase size, change type, or adjust IOPS
3. Monitor status → “modifying” → completed
4. Resize file system inside instance:
   - Linux: `sudo resize2fs /dev/xvdf`
   - Windows: Disk Management → Extend Volume

**Tip:** Avoid reducing volume size; may cause data loss.

---

## 5. Detach and Delete EBS (16:08 – 17:05)

- **Detach Volume:** Ensure volume is not in use → Actions → Detach → Confirm  
- **Delete Volume:** Only if backup exists → Actions → Delete → Confirm  

**Tip:** Take a snapshot before deletion.

---

## 6. Snapshot of EBS (Backup) (17:05 – 24:09)

- **Create Snapshot:** Select volume → Actions → Create Snapshot → Name & Tag  
- **Restore Volume:** Snapshots → Create Volume → Attach to EC2  
- **Automate Backups:** AWS Backup → Schedule snapshots → Retention policies  

**Tip:** Snapshots are incremental → saves cost.

---

## 7. Mount New EBS into Linux (24:09 – 27:54)

### Steps:
1. Identify volume: `lsblk`
2. Format volume (if new): `sudo mkfs -t ext4 /dev/xvdf`
3. Create mount point: `sudo mkdir /mnt/myvolume`
4. Mount volume: `sudo mount /dev/xvdf /mnt/myvolume`
5. Update `/etc/fstab` for auto-mount

---

## 8. Unmount EBS (27:54 – 30:33)

- Unmount: `sudo umount /mnt/myvolume`  
- Detach in AWS Console if no longer needed  

**Tip:** Always unmount before detaching to prevent data corruption.

---

## 9. Copy Snapshot to Other Region and AZ (30:33 – 32:38)

### Steps:
1. Snapshots → Actions → Copy → Select destination region  
2. Wait for copy to complete  

**Benefits:**
- Disaster recovery  
- Regional failover  
- Cross-AZ deployment  

**Tip:** Copy encrypted snapshots to maintain security.

---

## 10. Encryption and Lifecycle Management (32:38 – End)

- **Encryption:** Use AWS KMS keys; encrypt at creation or later  
- **Lifecycle Management:** Automate snapshot creation/deletion using AWS Backup; set retention policies

**Tip:** Regularly review lifecycle policies to optimize cost.

---

## Practical Tips
- Always take snapshots before modifying or deleting volumes  
- Use meaningful names and tags for volumes & snapshots  
- Monitor CloudWatch metrics for performance and usage  
- Automate using AWS CLI: `aws ec2 describe-volumes`  

---
