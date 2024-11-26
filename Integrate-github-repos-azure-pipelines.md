# Integrating GitHub Repos with Azure Pipelines

Integrating GitHub repositories with Azure Pipelines allows you to automate your build and release processes. You can use Azure Pipelines to build, test, and deploy your code from GitHub to a variety of targets.

## How to integrate GitHub Repos with Azure Pipelines

To integrate GitHub repositories with Azure Pipelines, you need to follow these steps:

1. **Create a new pipeline**: In Azure Pipelines, create a new pipeline and select GitHub as the source repository. You will need to authorize Azure Pipelines to access your GitHub repositories.
2. **Select the repository**: Choose the GitHub repository you want to build and deploy.
3. **Configure the pipeline**: Define the build and release steps in your pipeline. You can use predefined tasks or create custom tasks to build, test, and deploy your code.
4. **Trigger the pipeline**: Once the pipeline is configured, you can trigger it manually or set up triggers to run it automatically when code changes are pushed to the repository.

## How to authorize Azure Pipelines to access GitHub repositories

To authorize Azure Pipelines to access your GitHub repositories, you need to create a service connection in Azure DevOps. Here's how you can do it:

1. **Create a new service connection**: In Azure DevOps, go to the project settings and select "Service connections" under "Pipelines". Click on "New service connection" and choose "GitHub".
2. **Authorize Azure Pipelines**: Follow the prompts to authorize Azure Pipelines to access your GitHub repositories. You will need to sign in to your GitHub account and grant the necessary permissions.
3. **Configure the service connection**: Provide a name for the service connection and save it. You can now use this service connection to access your GitHub repositories in Azure Pipelines.
4. **Use the service connection in your pipeline**: When creating a new pipeline in Azure Pipelines, select the service connection you created to access your GitHub repositories.

## Methods to authenticate with GitHub

There are several methods to authenticate with GitHub when integrating GitHub repositories with Azure Pipelines:

1. **Personal Access Token (PAT)**: You can use a Personal Access Token to authenticate with GitHub. This token allows Azure Pipelines to access your GitHub repositories on your behalf.
2. **OAuth**: You can use OAuth to authenticate with GitHub. This method requires you to sign in to your GitHub account and grant permissions to Azure Pipelines.
3. **GitHub App**: You can use a GitHub App to authenticate with GitHub. This method allows you to grant specific permissions to Azure Pipelines.
4. **GitHub Actions Token**: You can use a GitHub Actions Token to authenticate with GitHub. This token allows Azure Pipelines to access your GitHub repositories for specific actions.
5. **SSH Key**: You can use an SSH key to authenticate with GitHub. This method requires you to set up an SSH key in your GitHub account and provide the private key to Azure Pipelines.
6. **Username and Password**: You can use your GitHub username and password to authenticate with GitHub. This method is not recommended for security reasons.
