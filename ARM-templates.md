# Introduction to ARM templates

Azure Resource Manager (ARM) templates are JSON files that define the resources you need to deploy for your solution. The template can be used to deploy the resources consistently and repeatedly. The template can be used to create, update, and delete resources in your Azure subscription.

# ARM template components

An ARM template consists of the following components:

- Parameters: Values that are provided when the deployment is executed to customize the deployment.
- Variables: Values that are used as JSON fragments in the template to simplify the template.
- Resources: Resources that are deployed or updated in a resource group.
- Outputs: Values that are returned after the deployment is complete.
- Functions: Functions that are used to simplify the template.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "",
  "parameters": { },
  "variables": { },
  "functions": [ ],
  "resources": [ ],
  "outputs": { }
}
```

## Parameters

Parameters are used to customize the deployment. They are defined in the parameters section of the template. Parameters can have default values, and they can be used to specify the values for the resources in the template.

```json
"parameters": {
  "location": {
    "type": "string",
    "defaultValue": "[resourceGroup().location]",
    "metadata": {
      "description": "Location for all resources."
    }
  }
}
```

## Variables

Variables are used to simplify the template. They are defined in the variables section of the template. Variables can be used to store values that are used multiple times in the template.

```json
"variables": {
  "nicName": "myVMNic",
  "addressPrefix": "10.0.0.0/16",
  "subnetName": "Subnet",
  "subnetPrefix": "10.0.0.0/24",
  "publicIPAddressName": "myPublicIP",
  "virtualNetworkName": "MyVNET"
}
```

## Resources

Resources are the Azure resources that are deployed or updated in a resource group. They are defined in the resources section of the template. Resources can have dependencies on other resources, and they can be nested.

```json
"resources": [
  {
    "type": "Microsoft.Network/virtualNetworks",
    "apiVersion": "2020-11-01",
    "name": "[variables('virtualNetworkName')]",
    "location": "[parameters('location')]",
    "properties": {
      "addressSpace": {
        "addressPrefixes": [
          "[variables('addressPrefix')]"
        ]
      }
    }
  }
]
```

## Outputs

Outputs are values that are returned after the deployment is complete. They are defined in the outputs section of the template. Outputs can be used to get information about the resources that were deployed.

```json
"outputs": {
  "virtualNetworkId": {
    "type": "string",
    "value": "[resourceId('Microsoft.Network/virtualNetworks', variables('virtualNetworkName'))]"
  }
}
```

## Functions

Functions are used to simplify the template. They are defined in the functions section of the template. Functions can be used to generate values, manipulate strings, and perform other operations.

```json
"functions": [
  {
    "namespace": "variables",
    "members": {
      "generateName": {
        "parameters": [
          {
            "name": "name",
            "type": "string"
          }
        ],
        "output": {
          "type": "string",
          "value": "[concat(parameters('location'), '-', parameters('environment'), '-', parameters('name'))]"
        }
      }
    }
  }
]
```
