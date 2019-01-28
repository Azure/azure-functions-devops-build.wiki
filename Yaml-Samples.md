There are several scenarios for deploying your Azure Functions application. The required setups and yaml files needed to deploy each of the scenarios different scenarios will be explained individually below.

For all of the scenarios you need to follow these common steps:
1. You need to create a service connection between Azure DevOps and your Azure account. [Instructions here](https://docs.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure?view=azdevops#create-an-azure-resource-manager-service-connection-using-automated-security)
2. You need to edit the yaml file so that the variables are defined. There are individual steps for the linux consumption, linux dedicated and windows below.


### Linux consumption
The [linux consumption](https://github.com/Azure/azure-functions-devops-build/tree/master/sample_yaml_builds/linux/consumption) scenario is one of the most complicated scenarios.

You need to install two external

[linux dedicated](https://github.com/Azure/azure-functions-devops-build/tree/master/sample_yaml_builds/linux/dedicated)

[windows](https://github.com/Azure/azure-functions-devops-build/tree/master/sample_yaml_builds/windows)

