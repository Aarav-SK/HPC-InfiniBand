<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/e870539f-0ac9-41a4-9096-0a3319205020" />
1. Why do we need MDS?
2. Why do we need MDT?
3. Why do we need OSS?
4. How many physical servers are required?
5. Where do we connect the physical disks?
6. How does a compute node access the storage?

# 1. Imagine a real HPC cluster with 100 compute nodes

Suppose a company is building an HPC cluster for Ansys Fluent, STAR-CCM+ and other engineering applications.

Their requirement:

- 100 compute nodes.
- 2 login nodes.
- 1 PB shared Lustre storage.
- Slurm workload manager.
- All compute nodes must access the same shared filesystem.

The administrator needs to build a storage system that allows all 100 compute nodes to read and write simulation data simultaneously.

We cannot simply connect one hard disk to each compute node. Instead, we build a shared parallel filesystem.

# 2. How many physical servers do we need?

Let's create an illustrative Lustre infrastructure.

## Example HPC Lustre deployment

# 2

**MDS servers**

Metadata service, active/standby

# 1

**MDT**

Metadata storage target (example)

# 8

**OSS servers**

Object storage services

# 64

**OSTs**

8 targets per OSS, illustrative

---

**Physical server count:**

- 2 MDS servers (HA pair).
- 8 OSS servers.
- Total = 10 physical servers.
- 1 MDT and 64 OSTs are storage targets, not additional server counts.

This is an example design, not a mandatory Lustre configuration. MGS can also be hosted on an existing MDS, and the required number of OSS servers depends on storage capacity, bandwidth and workload.

# 3. Understand each physical server in the data centre

## A. MDS server – Metadata management

Imagine you have a physical server named:

```plaintext
mds01
mds02
```

Both are configured for high availability.

What does MDS do?

Suppose a user executes:

```bash
mkdir /lustre/project1
```

The MDS receives the metadata request.

It handles:

- Directory creation.
- File names.
- User ownership.
- File permissions.
- Directory structure.
- File layout information.

**Where is metadata stored?**

Metadata is stored in MDT, which is backed by storage devices connected to the MDS.

Think of MDS as the manager and MDT as the manager's storage.

## B. MDT – Metadata storage

MDT is not normally a separate physical server.

It is a storage target backed by a block device, such as a RAID logical volume or storage LUN.

Example:

```plaintext
Physical Server: mds01
        |
        |
   RAID Storage
        |
      MDT0000
        |
   Metadata filesystem
        |
   File names
   Directories
   Permissions
   Ownership
```

For example:

```plaintext
/lustre/
    |
    |--- project1/
    |      |
    |      |--- simulation1.dat
    |      |--- simulation2.dat
    |
    |--- project2/
           |
           |--- output.dat
```

MDT stores the metadata needed to locate and manage these files.

It does not store the normal bulk contents of the simulation files.

## C. OSS server – Actual data handling

Now let's take eight physical OSS servers.

```plaintext
oss01
oss02
oss03
oss04
oss05
oss06
oss07
oss08
```

Each server has storage devices connected to it.

For example:

```plaintext
OSS01
 |
 +---- OST0000
 |
 +---- OST0001
 |
 +---- OST0002
 |
 +---- OST0003
 |
 +---- OST0004
 |
 +---- OST0005
 |
 +---- OST0006
 |
 +---- OST0007
```

The OSS handles read/write requests for these OSTs.

For example, when your Ansys application writes a 100 GB result file, the Lustre client sends the data I/O requests to the relevant OSS servers.

The OSS writes the data into the underlying storage.

## D. OST – Actual file data storage

This is where your actual simulation data is stored.

Example:

```plaintext
OSS01
 |
 +---- OST0000 --> 20 TB
 +---- OST0001 --> 20 TB
 +---- OST0002 --> 20 TB
 +---- OST0003 --> 20 TB
 +---- OST0004 --> 20 TB
 +---- OST0005 --> 20 TB
 +---- OST0006 --> 20 TB
 +---- OST0007 --> 20 TB
```

One important clarification:

**One OST does not necessarily mean one physical disk.**

An OST is a Lustre storage target, usually backed by a filesystem on a block device. That block device might be a RAID volume built from multiple physical disks.

# 4. How does a 100 GB file get stored? Real-time scenario

This is the most important part.

Imagine your Slurm cluster has 100 compute nodes, and a user submits an Ansys Fluent job.

Job output:

```plaintext
/lustre/project1/ansys_result.dat
```

File size: 100 GB.

Follow this sequence:

**Step 1 – Compute node requests file creation**

```bash
touch /lustre/project1/ansys_result.dat
```

The Lustre client on the compute node communicates with MDS.

**Step 2 – MDS checks metadata**

MDS checks the directory and user permissions using MDT.

**Step 3 – File layout is established**

Lustre determines which OSTs will hold the file data.

**Step 4 – Actual data writing**

The compute node sends data to the relevant OSS servers.

**Step 5 – OSS writes the data**

The OSS writes the data into its OST storage targets.

**Step 6 – File is available**

Other compute nodes can access the same file through the shared Lustre filesystem, subject to permissions.

Remember:

- MDS/MDT: Manage file information.
- OSS/OST: Handle and store file contents.

# 5. How do we get 1 PB storage?

Let's calculate with our example architecture.

Assume:

- 8 OSS physical servers.
- Each OSS has 8 OSTs.
- Each OST has 20 TB raw capacity.

## Illustrative capacity calculation

# 8

OSS servers

# 64

Total OSTs

# 20 TB

Raw capacity per OST

# 1.28 PB

Total raw capacity

---

\\[ 8\times8\times20=1280\ TB \\]

Using decimal units: 1,000 TB = 1 PB.

This is 1.28 PB raw capacity, not 1 PB usable capacity.

After RAID protection, filesystem overhead, reserved capacity and operational headroom, usable capacity will be lower.

If the customer requires 1 PB usable, we must size the underlying disks accordingly.

Also, the eight OSTs per OSS are logical targets; they don't necessarily correspond to eight individual physical disks.

# 6. Complete physical architecture

Here is how I would explain the complete setup in an interview:

```plaintext
                HPC COMPUTE CLUSTER
             +----------------------+
             | Compute Node 01      |
             | Compute Node 02      |
             | Compute Node 03      |
             |        ...           |
             | Compute Node 100     |
             +----------+-----------+
                        |
                    LNet Network
                        |
           +------------+------------+
           |                         |
       MDS01                      MDS02
       Active                     Standby
           |
         MDT0000
           |
   Metadata Storage
           |
     +-----+-------------------------------+
     |             |             |         |
   OSS01         OSS02         OSS03 ... OSS08
     |             |             |         |
   OSTs          OSTs          OSTs      OSTs
     |             |             |         |
   Disks         Disks         Disks     Disks
     +-------------+-------------+---------+
                   |
             1 PB Shared Storage
```

The diagram is simplified. Actual deployments use the appropriate HA configuration, shared or replicated metadata storage, network paths and storage protection.

## 7. What happens if a physical server fails?

This is another important interview question.

| Failure                     | Impact                                                                   |
| --------------------------- | ------------------------------------------------------------------------ |
| MDS active server fails     | Standby MDS may take over if HA is configured correctly                  |
| MDT storage fails           | Metadata operations become unavailable                                   |
| OSS server fails            | OSTs served by that OSS become unavailable                               |
| One OST becomes unavailable | Files using that OST may have I/O failures                               |
| LNet network fails          | Clients may lose connectivity to storage                                 |
| One physical disk fails     | RAID/storage protection may maintain service, depending on configuration |

Note: Lustre is not automatically a backup system. HA, RAID and storage replication must be designed separately.

## 8. What commands will you use in this real environment?

Suppose you log in to a compute node.

```bash
# Check Lustre mount
df -hT

# Check Lustre capacity
lfs df -h

# Check inode capacity
lfs df -i

# Check OST list
lfs osts

# Check file striping
lfs getstripe /lustre/project1/ansys_result.dat

# Check Lustre devices
lctl dl

# Check LNet network
lnetctl net show

# Check Lustre kernel errors
dmesg -T | grep -i lustre
```

These are the commands you should practise before the interview.

---

## 9. Test your understanding

Let me ask you one practical question.

**Scenario:** Your HPC cluster has 100 compute nodes and 8 OSS servers. One OSS server, `oss03`, suddenly goes down.

What will happen?

**Select the correct answer:**

Only the OSTs managed by oss03 are affected; other OSS servers can continue serving their OSTs.

The entire Lustre filesystem is always deleted.

MDS automatically becomes OSS03.

All compute nodes must be reinstalled.

[Check my answer]

**My suggestion:** Understand this physical architecture first. Once you understand which server manages metadata and which servers handle actual storage data, Lustre troubleshooting becomes much easier.
