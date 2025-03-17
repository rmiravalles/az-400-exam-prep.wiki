# Introduction to Azure Artifacts

Azure Artifacts is a package management service that allows you to create, host, and share packages with your team. It integrates with Azure DevOps and GitHub, and is a great way to manage your dependencies and artifacts in a centralized location.

## Types of packages supported by Azure Artifacts

- NuGet packages
- npm packages
- Maven packages
- Python packages
- Universal packages

A single feed can contain multiple types of packages, and you can use feeds to organize your packages based on your needs.

## What is a feed in Azure Artifacts?

A feed is a container for your packages in Azure Artifacts. It's a logical grouping of packages that you can use to manage your dependencies. You can create multiple feeds to organize your packages based on your needs, and you can control access to feeds using permissions.

## How to use Azure Artifacts

To use Azure Artifacts, you need to create a feed and publish your packages to that feed. You can then consume those packages in your projects by configuring your package manager to use the feed as a package source.

## Role-based access control in Azure Artifacts

Azure Artifacts supports role-based access control, which allows you to control who can access your feeds and packages.

### Available roles in Azure Artifacts

- **Reader**: Can list, download, install and restore packages from the feed
- **Collaborator**: Can save packages from upstream sources to the feed
- **Contributor**: Can push and unlist  packages in the feed
- **Owner**: Can perform all actions, including managing feed settings and permissions
