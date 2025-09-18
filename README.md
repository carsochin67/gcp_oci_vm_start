# VM Lifecycle on GCP and OCI — Tutorial

## Video
Loom/Zoom: (https://www.loom.com/share/1e45b85a06294a7795bdc1d0b34a99e7?sid=f383659d-875c-4650-b7a8-ab3f96586c59)

## Prereqs
- Cloud access to GCP and OCI
- No PHI/PII; smallest/free-tier shapes

---

## Google Cloud (GCP)
### Create
1. Console → Compute Engine → Create instance
2. Region/zone: uscentral1 Iowa
3. Machine type: <smallest available/free-eligible>
4. Image: Ubuntu LTS
5. Boot disk: default minimal
6. Network: default VPC; ephemeral public IP

![App screenshot](image-1.png)

### Start/Stop
- Start: ![App screenshot](image-3.png)
- Stop: ![App screenshot](image-8.png)

![GCP running](images/gcp_running.png)

### Delete
- Delete instance and verify no disks/IPs remain

![alt text](image-9.png)

---

## Oracle Cloud (OCI)
### Create
1. Compartment: <name>
2. Networking: VCN with Internet Connectivity (defaults)
3. Shape: <smallest/free-eligible>
4. Image: Ubuntu (or Oracle Linux)
5. Public IP: ephemeral
6. Boot volume: default minimal

![App Screenshot](image-5.png)

### Start/Stop
- Start: ![alt text](image-10.png)
- Stop: ![alt text](image-11.png)

![App Screenshot](image-7.png)

### Terminate
- Terminate and delete boot volume; verify cleanup

![alt text](image-12.png)

---

## Reflections
### Similarities
- Both have an access bar on the side
- Nicely organized

### Differences
- Google seemed more user friendly
- Oracle was more rigid and seemed to take longer than Google

### Preference (OCI vs GCP) and Why
- I think overall I perfer Google. It was overall more intuitive and easier to use. I liked that Google had a refresh button for the instances so if I wanted to refresh the instances I could, where as in Oracle I had to refresh the whole page. Both were interesting to interact with, perhaps I perfer Google because it was a more familiar environment compared to Oracle as well.