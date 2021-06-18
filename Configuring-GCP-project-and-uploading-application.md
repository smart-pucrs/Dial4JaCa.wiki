# Configuring GCP project and uploading application

To install the SDK, add the URI of the Cloud SDK distribution as a package source. 
```
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] http://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
```
Import the Google Cloud Platform public key.  
```
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
```
Update the package list and install the Cloud SDK.  
```
sudo apt-get update && sudo apt-get install google-cloud-sdk  
```
To start the SDK, run the following command.
```
gcloud init
```
![](resources/img/gcloudinit.png)

Follow the instructions to select an already created project or create a new project.

To configure Docker to use GCloud, run the following command. 
```
gcloud auth configure-docker
```
The command below is used to add a tag to the image we just created and define the URL where we will send it to. 
```
docker tag chatbot-integration gcr.io/<YourProjectId>/chatbot-integration
```
To upload the image to the GCP use the following command. 
```
docker push gcr.io/<YourProjectId>/chatbot-integration
```

Access https://console.cloud.google.com/ (make sure the project is selected correctly). In the side menu select the option `Container Registry`.

_NOTE: You need to have billing activated on your account to use GCP._

![](resources/img/containerRegistry.png)

The container we just loaded will be listed.  
![](resources/img/containersList.png)

Now, it will be necessary to initialize the image that we have just created in a new container. To do this, access the menu `Cloud Run`.  
![](resources/img/menuCloudRun.png)

Click on `Create Service`.

![](resources/img/criarServico.png)

Informe the name of the service and click `Next`.

![](resources/img/servicoTela1.png)

click in `Select` and look for the image we upload.

![](resources/img/servicoTela2.png)

Click on `Show advanced settings` and change the amount of `Allocated memory` to 512MB and click `Next`.

![](resources/img/servicoTela3.png)


Check the option `Allow unauthenticated invocations` and click `Create`.

![](resources/img/servicoTelaNew.png)

On the next screen, when the flag indicating the status is green, the URL will also be available to be copied.

![](resources/img/servicoTela4.png)

You can use the URL address to test with Postman in the same way as before.

#### Useful links:
- https://cloud.google.com/sdk/docs/quickstart-debian-ubuntu
- https://cloud.google.com/run/docs/using-gcp-services?hl=pt-BR
- https://cloud.google.com/run/docs/testing/local?hl=pt-BR