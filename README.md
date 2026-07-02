from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello! CI/CD Pipeline deployed successfully on Azure App Service."

@app.route("/health")
def health():
    return {
        "status": "Healthy",
        "service": "Azure CI/CD Pipeline Demo"
    }

if __name__ == "__main__":
    Flask==3.0.3
gunicorn==22.0.0app.run(host="0.0.0.0", port=5000)
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
trigger:
- main

pool:
  vmImage: ubuntu-latest

variables:
  imageName: flaskapp

steps:

- task: Docker@2
  inputs:
    containerRegistry: 'AzureContainerRegistry'
    repository: '$(imageName)'
    command: 'buildAndPush'
    Dockerfile: '**/Dockerfile'
    tags: |
      $(Build.BuildId)

- task: AzureWebAppContainer@1
  inputs:
    azureSubscription: 'AzureSubscription'
    appName: 'MyFlaskApp'
    containers: 'myregistry.azurecr.io/$(imageName):$(Build.BuildId)'
