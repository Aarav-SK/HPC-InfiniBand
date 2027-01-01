<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/e870539f-0ac9-41a4-9096-0a3319205020" />
# **Lustre Physical Architecture – Understand It Like a Real HPC Storage Administrator**

Before learning installation commands, RAID configuration or troubleshooting, you should understand **how physical servers, storage disks and Lustre services are connected**.

Let's take a real-world example: an HPC cluster running Ansys Fluent, STAR-CCM+ and other simulation applications, with 100 compute nodes and 1 PB shared storage.

I'll explain it from the physical hardware level up to the application level.

# **1. First understand the physical infrastructure**

Imagine a data centre with the following physical servers.

<img width="2560" height="1660" alt="image" src="https://github.com/user-attachments/assets/691dc216-4ba7-427e-ad94-8a6dc995ed79" />


We have five main types of infrastructure:

| Physical infrastructure | Responsibility                     |
| ----------------------- | ---------------------------------- |
| Login / Master server   | User access and cluster management |
| Compute servers         | Run HPC applications               |
| MDS server              | Manage filesystem metadata         |
| OSS servers             | Serve actual file data             |
| Storage disks           | Physically hold data and metadata  |

**Important:** MDS and OSS are physical servers in this example. MDT and OST are storage targets created on their storage devices.

# **2. Understand the complete Lustre architecture**

Let's build an example with:

- 1 Master server.
- 100 Compute nodes.
- 1 MDS server.
- 4 OSS servers.
- 1 MDT.
- 8 OSTs.

<img width="578" height="411" alt="image" src="https://github.com/user-attachments/assets/4bd6a76a-cea1-4e5d-a777-8f4e70b477d0" />


Understand the architecture from left to right:

1. User logs in to Master01.
2. User submits an HPC job.
3. Slurm allocates Compute01.
4. Compute01 accesses the Lustre filesystem.
5. MDS handles metadata requests.
6. OSS servers handle actual data requests.
7. OST storage targets store the actual file contents.

Now let's understand each server separately.

# **3. MDS – Metadata Server (the manager)**
<img width="1080" height="1080" alt="image" src="https://github.com/user-attachments/assets/377711b7-9e12-4cd7-a229-4922a1d4b48b" />
Imagine one physical server:

```plaintext
Hostname: mds01
Operating System: RHEL 8
RAM: 256 GB
CPU: 32 cores
Disk: Dedicated MDT storage
```

What is its job?

Imagine a user creates a file:

```bash
touch /lustre/project1/ansys_result.dat
```

The MDS handles the metadata operations associated with creating that file.

It manages information such as:

- File name.
- Directory location.
- User ownership.
- File permissions.
- File attributes.
- File layout information.

Think of MDS as a librarian.

A librarian knows:

- Which book exists.
- Where the book is located.
- Who can access it.

But the librarian does not physically store every book.

That is the role of the storage targets and OSS servers.

# **4. MDT – Metadata Target (the manager's storage)**
<img width="1200" height="1200" alt="image" src="https://github.com/user-attachments/assets/e2cc31e5-03bf-4fe3-9540-ab35bda322ef" />

Now understand MDT.

MDS is the server, while MDT is the storage target used by the MDS.

Example:

```plaintext
Physical Server: mds01
        |
        |
   RAID Storage
        |
   Logical Volume
        |
      MDT0000
        |
   Metadata filesystem
```

MDT stores the metadata information.

For example:

```plaintext
/lustre/
    |
    +--- project1/
    |       |
    |       +--- ansys_result.dat
    |       +--- fluent_output.dat
    |
    +--- project2/
            |
            +--- simulation.dat
```

MDT stores the filesystem information required to manage these directories and files.

**Remember:**

MDS = Manager.

MDT = Storage used by the manager.

# **5. OSS – Object Storage Server (the data server)**
<img width="550" height="548" alt="image" src="https://github.com/user-attachments/assets/c8047d87-c34c-498e-9f8f-5e355f6260aa" />

Now imagine four physical OSS servers.

```plaintext
oss01
oss02
oss03
oss04
```

Each server has its own storage devices.

Example:

```plaintext
OSS01
 |
 +---- RAID Controller
 |
 +---- RAID 6
 |
 +---- Logical Volume
 |
 +---- OST0000
 +---- OST0001
```

OSS handles the data I/O requests from Lustre clients.

For example, your Ansys application writes a 100 GB result file.

The client sends data I/O requests to the relevant OSS servers, and the OSS writes the data into its OSTs.

Think of OSS as a warehouse operator.

It manages access to the storage locations where actual data is kept.

# **6. OST – Object Storage Target (actual data storage)**
<img width="970" height="546" alt="image" src="https://github.com/user-attachments/assets/78beaa40-6490-440d-b4ac-7da45c785cd4" />


OST stores actual file contents.

Example:

```plaintext
OSS01
 |
 +---- OST0000 = 20 TB
 +---- OST0001 = 20 TB

OSS02
 |
 +---- OST0002 = 20 TB
 +---- OST0003 = 20 TB

OSS03
 |
 +---- OST0004 = 20 TB
 +---- OST0005 = 20 TB

OSS04
 |
 +---- OST0006 = 20 TB
 +---- OST0007 = 20 TB
```

Total capacity:

8 OSTs × 20 TB = 160 TB.

Remember that each OST is a logical storage target. It might be backed by multiple physical disks configured in RAID.

# **7. Most important: How does a real file get stored?**

Let's understand one complete example.

**Scenario:** A user runs an Ansys Fluent simulation on Compute01.

The application creates:

```bash
/lustre/project1/ansys_result.dat
```

File size: 100 GB.
<img width="559" height="387" alt="image" src="https://github.com/user-attachments/assets/9074ce4a-ce3c-47de-953a-cce497924a19" />

Follow this flow carefully.

1. **User runs the application**

   Compute01 executes Ansys Fluent and requests a file in `/lustre/project1`.
2. **MDS receives metadata request**

   MDS checks directory information, permissions and file creation.
3. **MDT manages metadata**

   Metadata is stored on the MDT target, and Lustre establishes the file layout.
4. **Client accesses OSS servers**

   Based on the file layout, the Lustre client sends actual data I/O to the relevant OSS servers.
5. **OSS writes to OST**

   The OSS accesses its OST storage targets and writes the file contents.
6. **File becomes available**

   Other Lustre clients can access the file through the shared filesystem, subject to permissions and availability.

The most important distinction:

## **Metadata flow**

Compute node → MDS → MDT

File names, directories, permissions and layout information.

## **Actual data flow**

Compute node → OSS → OST

Simulation results, datasets, checkpoints and file contents.

# **8. Now understand Lustre striping**

Suppose the application writes a 100 GB file.

If its layout uses four OSTs, Lustre can distribute the file data across four storage targets.

<img width="2800" height="1680" alt="image" src="https://github.com/user-attachments/assets/268fcfc2-4a34-4b54-a676-aa1733c43a6c" />

Example:

```plaintext
File: ansys_result.dat
Size: 100 GB
Stripe count: 4

         Lustre Client
               |
       +-------+-------+
       |       |       |
     OSS01   OSS02   OSS03 OSS04
       |       |       |    |
      OST0    OST2    OST4 OST6
       |       |       |    |
      25GB    25GB    25GB 25GB
```

This is a simplified illustration. Actual distribution depends on stripe size, layout and OST allocation.

Check the stripe layout:

```bash
lfs getstripe /lustre/project1/ansys_result.dat
```

Create a new file with four OSTs:

```bash
lfs setstripe -c 4 -S 4M \
/lustre/project1/test.dat
```

- `-c 4` = Four OSTs.
- `-S 4M` = 4 MB stripe size.

# **9. Most important part – How to troubleshoot based on architecture**

Now imagine you are working as an HPC administrator.

Different users report different problems.

Your first job is to identify whether the issue is related to metadata, data storage, networking or the client.

| User complaint               | Component to investigate          | First commands                  |
| ---------------------------- | --------------------------------- | ------------------------------- |
| Cannot create directories    | MDS / MDT                         | `lctl dl`, `dmesg`              |
| Cannot write large files     | OSS / OST                         | `lfs df -h`, `lctl dl`          |
| One OST full                 | Individual OST                    | `lfs df -h`                     |
| Cannot mount Lustre          | MGS / LNet / client               | `lnetctl net show`, `lctl ping` |
| File access is slow          | OSS / OST / network               | I/O statistics, `ibstat`        |
| Permission denied            | MDT metadata / client credentials | `id`, `ls -ld`, `getfacl`       |
| All metadata operations slow | MDS / MDT                         | MDS CPU, MDT latency and logs   |

## **10. Learn troubleshooting through three scenarios**

### **Scenario A: User cannot create a directory**

User reports:

```bash
mkdir /lustre/project1/test
mkdir: cannot create directory: Input/output error
```

Where will you investigate?

**MDS and MDT first.**

On MDS:
Full meaning: Lustre Control – Device List.
```bash
lctl dl
dmesg -T | grep -iE 'lustre|ldiskfs'
```

On the client:

```bash
df -hT
lctl ping <mds-nid>
```

Investigate metadata target availability, MDS health and network connectivity.

### **Scenario B: User cannot write a large file**

User reports:

```plaintext
No space left on device
```

Where will you investigate?

**OSS and OST first**, but also check MDT capacity and inodes.

On a mounted client:

```bash
lfs df -h
lfs df -i
```

Check the individual OST usage.

If one OST is full, investigate its capacity and allocation. Do not assume the entire filesystem is full.

### **Scenario C: Lustre is very slow**

User reports:

```plaintext
My simulation normally completes in 2 hours.
Now it takes 5 hours.
```

Where will you investigate?

Check:

1. Compute node CPU and memory.
2. OSS CPU and memory.
3. OST disk latency and RAID health.
4. InfiniBand link status.
5. LNet statistics.
6. File stripe layout.
7. Application I/O pattern.

Useful commands:

```bash
ibstat
```

```bash
lnetctl net show
```

```bash
lfs getstripe /lustre/project1/result.dat
```

```bash
lctl dl
```

Do not immediately blame Lustre. The application, compute node, storage device or network may be the bottleneck.
Understand the complete performance layers
<img width="622" height="461" alt="image" src="https://github.com/user-attachments/assets/9d26c13c-ed6a-4ac4-970c-fbcaa3f9ec93" />
Performance investigation layers
1. Application layer
   
   Ansys, Fluent, PyTorch, MPI application I/O.
2. Client layer
   
   Compute node CPU, memory, I/O wait and Lustre client.
3. Metadata layer
   
   MDS and MDT performance.
4. Lustre network layer
   
   LNet communication.
5. Physical network layer
   
   InfiniBand NIC, cable and switch.
6. Storage service layer
   
   OSS and OST performance.
7. Physical storage layer
   
   RAID controller, disks and storage latency.
**My advice for your Senior HPC interview:** Don't start by memorising 50 Lustre commands. First draw the physical architecture on paper, identify where metadata lives, identify where actual data lives, and trace one file from a compute node to an OST. Once you can explain that flow confidently, the installation and troubleshooting commands will make much more sense.&#x20;
