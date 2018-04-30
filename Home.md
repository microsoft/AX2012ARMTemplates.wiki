# Welcome to the AX2012ARMTemplates wiki!

Using the ARM templates and scripts in this project, you can deploy a High Availability - AX 2012 R3 Environment in Azure Resource Manager. 

To execute the template and deploy an environment: 
1. In your Azure subscription, create a blob storage that would be accessible during the template execution. 
2. Download the highavailabilitytemplate.parameter.json file in this project. Review and modify the parameters accordingly to suit your deployment. 
3. Copy all files required by various parameters such as FileAxLicenseUri, FileAxSetupUri to the blob storage.
4. Use the following PowerShell commands to execute the template.

Login-AzureRmAccount 

Select-AzureRmSubscription -SubscriptionName YOUR-SUBSCRIPTION-NAME

New-AzureRmResourceGroup -Name AX2012R3ARMRG -Location EastUS -Verbose -Force -ErrorAction Stop

New-AzureRmResourceGroupDeployment -Name AX2012R3ARMDeployment -ResourceGroupName AX2012R3ARMRG -TemplateUri https://<YOUR RG>.blob.core.windows.net/<YOUR BLOB>/HighAvailabilityTemplate.json -TemplateParameterFile c:\armtest\HighAvailabilityTemplate.parameters.json -Force -Verbose

For more details refer [AX2012_ARM_Template_Documentation.pdf](https://github.com/Microsoft/AX2012ARMTemplates/blob/master/AX2012_ARM_Template_Documentation.pdf) file in this project. 