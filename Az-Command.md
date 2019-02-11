The az functionapp devops-build create command allows you to setup a server side build for your Azure Functions application. It will configure all of the DevOps resources you need and the build and release steps.

To run this command follow the steps below:
1. You need to have the Azure CLI installed. To install it follow the link [here](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest).
2. You need to have created an Azure Function application. You can do this through the [portal](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal) or through the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/functionapp?view=azure-cli-latest#az-functionapp-create).
3. Make sure that you are logged into your azure account. You can do this using be running `az login`. Please note that you also need to be on the right [subscription](https://docs.microsoft.com/en-us/cli/azure/account?view=azure-cli-latest) associated with your function application.
4. run `az functionapp devops-build create --verbose` in the directory containing your functionapp (this directory contains the host.json).
