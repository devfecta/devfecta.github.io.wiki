# Standard SSH
## Generating a Key Pair
```
ssh-keygen -t ecdsa -b <256, 384, or 521>

ssh-keygen -f ~/<filename> -t ecdsa -b <256, 384, or 521>
```

# AWS
## SSH to AWS
```
ssh -i "<filename>.pem" ubuntu@<Public DNS (IPv4) or public IP>
```
## Upload Files to AWS
```
scp -ri <filename>.pem ./<local-directory> ubuntu@<Public DNS (IPv4) or public IP>:~/<remote-directory>
```
# Google Cloud Platform (GCP)
## Connect Using gCloud
```
gcloud compute ssh --project "<project-id>" --zone "<zone>" "<instance-name>"
```
## Copy Files to Instance
```
gcloud compute scp --recurse "<local-file-path>" "<instance-name>":~
```
## Copy Files from Instance
```
gcloud compute scp --recurse "<instance-name>":<remote-directory> <local-directory>
```