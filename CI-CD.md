## CI/CD

### Docker Continuous Integration

Step of Integration:

* To deploy the application package in the Kubernetes environment we have to create the docker image.
* To create the Docker image Docker file has been written where all the software dependencies, binaries required to run the application along with the application source code has mentioned.
* By using the Docker CI in GitHub Actions docker image is created and it pushed to the Docker Hub repository.
* After finishing Docker CI part, deployment of application is done in the Kubernetes environment using the Elastic Kubernetes Service by AWS cloud.
* By using GitHub action publishers in GitHub action yaml file deployment of application is successfully done and user is able to connect to the application using arn given by the EKS cluster.
* For deployment the resources from Kubernetes like deployment.yaml, service.yaml, namespace.yaml used. To deploy them together k8s customize tool is used. * Some secret variables used to connect to the AWS account and manage the deployment process