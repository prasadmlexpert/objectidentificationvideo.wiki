# Setup GCP account
Follow the steps mentioned in [Yolov5 GCP integration](https://docs.ultralytics.com/environments/GCP-Quickstart/), also refer this page https://cloud.google.com/compute/docs/instances/create-start-instance for more settings.

Ensure to enable Allow http traffic
Note: Don't use docker from Yolov5 if you are expert please use them.

# Login to GCP account & connect to VM instance
## command line

1. Open Cloud shell 
![image](https://user-images.githubusercontent.com/60912390/189017836-2f925f6b-dc5e-495a-b4ae-c9c5ae6b8622.png)
Or open gcloud 
2. Start VM instance
gcloud compute instances start VM name

3. Open ssh
gcloud compute ssh VM name --zone=Supported zone
***
## UI
1. Goto compute engine in Project dash board
![image](https://user-images.githubusercontent.com/60912390/189018314-0335ec9c-6466-4d9a-890c-ee601f8a0475.png)

2. Goto vm instance
![image](https://user-images.githubusercontent.com/60912390/189018406-49b29b63-d12f-486b-9644-046f3c95aa9e.png)

3. Select VM instance
4. Start VM instance
5. Click SSH to connect to vm instance
***

## Capture External IP and set firewall settings

### External IP
In UI it shall be next to vm instance name
To get via google cloud run command "gcloud compute instances list"

### Set firewall settings to enable ports needed
* Using gcloud "gcloud compute firewall-rules create allow8600 --allow tcp:8600 --source-tags=VM Name --source-ranges=0.0.0.0/0 --description="enabling port 8600" --priority 500"

* Using UI
In firewall page of vm instance enable port 8600


## Setup Docker
* wget https://desktop.docker.com/linux/main/amd64/docker-desktop-4.12.0-amd64.deb 
* sudo apt-get install ./docker-desktop-4.12.0-amd64.deb 
* rm docker-desktop-4.12.0-amd64.deb

## Object detection download and setup 
* git clone https://github.com/prasadmlexpert/objectidentificationvideo.git
* cd objectidentificationvideo/Deployment/
* pip install gdown
* gdown 18zZCzMM9Fl7VXFHefMBxD9qSkSc5BEwK
* docker compose build
* docker compose up 

## Run your home page
Open one more gcloud and connect to VM via ssh as mentioned above 
* cd objectidentificationvideo/Deployment/webapp
* vim templates/static/app.js
* replace localhost with ip address of VM 
![image](https://user-images.githubusercontent.com/60912390/189020947-3366b613-aff2-4fe5-9892-a916492c76b1.png)
* in vm shell run following command "uvicorn app:app --host 0.0.0.0 --port 80 --reload

![image](https://user-images.githubusercontent.com/60912390/189021387-eab96184-e9d4-40b7-9a59-299df2e9ad26.png)

https://www.youtube.com/embed/hZiSBtU1BBo

The docker in deployment is cloned from https://github.com/GoldVelvet/YOLOv5-fastapi-celery-redis-rabbitmq.