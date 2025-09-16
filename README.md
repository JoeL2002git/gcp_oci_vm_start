# VM Lifecycle on GCP and Azure — Tutorial

## Video
Loom: <[GCP](https://www.loom.com/share/192128c6d3774e14a8fb78575aba9cad?sid=4d6d9f51-ca97-434e-b48d-27a470861a1a)>
           <[Azure](https://www.loom.com/share/86b0c05758ad42cab2efca573427de24)>

## Prereqs
- Cloud access to GCP and Azure
- No PHI/PII; smallest/free-tier shapes

---

## Google Cloud (GCP)
### Create
1. Console → Compute Engine → Create instance
2. Region/zone: Northern Virginia
3. Machine type: Shared-core e2-micro 
4. Image: Ubuntu LTS
5. Boot disk: default minimal
6. Network: default VPC; ephemeral public IP

![alt text](image-1.png)

### Start/Stop
- Start: GCP 0 minutes 0 second
- Stop: GCP 3 minutes 41 second

![alt text](image-2.png)

### Delete
- Delete instance and verify no disks/IPs remain
- Delete: GCP 3 minutes 49 second

![alt text](image.png)

---

## Azure
### Create
1. Compartment: test1
2. Avalility Zone: Zone 3
3. Image: Ubuntu Server 
4. Size: B-Series B1ls
5. Administrator Account: Set own username/password
6. Boot volume: default minimal

![alt text](image-3.png)

### Start/Stop
- Start: Azure 0 minutes 0 second
- Stop: Azure 4 minutes 47 second

![alt text](image-4.png)

### Terminate
- Terminate and delete boot volume; verify cleanup
- Delete: Azure 5 minutes 15 second

![alt text](image-5.png)

---

## Reflections
### Similarities
- Virtualization concept are similar
    - Both VM allows you to run operating systems and applications in an isolated environments
    - Both support multiple operating system such as Linux and Windows
- Resource Abstraction
    - Both VM allows user to configure CPU, memory, storage, and networking resources
    - Both offer scalability and are pay as you go

### Differences
- Google VM is has a strong integration with Google services while Azure VM is more integrated with Microsoft ecosystem suych as SQL Server, Office 365, etc.
- Azure has a larger global presence while google has less region but still very high performance
- Google VM feels easier to use
- Google VM is better for AI/ML and big data while Azure VM is better for enterprise and window heavy environments


### Preference (OCI vs GCP) and Why
Personally if I have to choose, I would choose Google virtual machine because its beginner friendly, has one of the best network performance, and it tends to be cheaper than that of Azure. Google cloud VM platform has a clean, easy to use interface that makes learning less overwhelming. They also integrate powerful tools like BigQuery that are often used in modern tech. For student like myself, Google provides free credit which gives me hands on experience without paying heavy upfront costs. It is important to not that if I am working with microsoft services such as Office 365 and SQL Server, I may lean toward Azure VM instead. 
