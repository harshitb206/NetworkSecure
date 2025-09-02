### Network Security Projects For Phising Data

Setup github secrets:
AWS_ACCESS_KEY_ID=

AWS_SECRET_ACCESS_KEY=

AWS_REGION = us-east-1

AWS_ECR_LOGIN_URI = 367622938201.dkr.ecr.eu-north-1.amazonaws.com/networkssecurity
ECR_REPOSITORY_NAME = networkssecurity


Docker Setup In EC2 commands to be Executed
#optinal

sudo apt-get update -y

sudo apt-get upgrade

#required

curl -fsSL https://get.docker.com -o get-docker.sh

sudo sh get-docker.sh

sudo usermod -aG docker ubuntu

newgrp docker

**********
run on anaconda only ,vs code has some issue
to run it I used the anaconda prompt:
1) d:
cd Data from c drive every essential\Harshit1 from c\amity\PROJECTS CODING\networksecurity
2) conda activate "D:\Data from c drive every essential\Harshit1 from c\amity\PROJECTS CODING\networksecurity\venv"
3) for fastAPi,paste  uvicorn app:app --reload
4) AWS Access Key ID [None]: AKIAVLGAI3ZM3ULKGUFD
AWS Secret Access Key [None]: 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
Default region name [None]: us/east/1
Default output format [None]: json
