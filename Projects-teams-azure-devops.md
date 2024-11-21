# Configuring projects and teams in Azure DevOps

To configure projects and teams in Azure DevOps, you need to create an Azure DevOps organization and project, and then add teams to the project. You can also customize the project settings, manage permissions, and set up security features to control access to your project.

## Create a project in Azure DevOps

To create a project in Azure DevOps, follow these steps:

1. Sign in to your Azure DevOps organization.
2. Go to the **Projects** page.
3. Click on the **New project** button.
4. Enter a name for your project, select a process template, and choose the version control system you want to use.
5. Click on the **Create** button to create the project.

### Process templates

Azure DevOps provides several process templates that you can use to define the work item types, fields, and workflows for your project. The process template you choose will determine the features and capabilities available in your project.

- **Agile**: A process template that supports agile methodologies and is designed for teams that plan and track work using sprints and backlogs.
- **Scrum**: A process template that supports scrum methodologies and is designed for teams that plan and track work using sprints, backlogs, and user stories.
- **CMMI**: A process template that supports the Capability Maturity Model Integration (CMMI) and is designed for teams that follow formal development processes and require detailed documentation.
- **Basic**: A process template that provides a simple set of work item types and fields for teams that are new to Azure DevOps.

### Version control systems

Azure DevOps supports two version control systems:

- **Git**: A distributed version control system that allows you to track changes to your code and collaborate with other developers.
- **Team Foundation Version Control (TFVC)**: A centralized version control system that allows you to manage your code in a central repository.

## Add teams to a project

With the project in place, you can proceed to building its team structure. By default, every project includes one team which name is derived from the project name. You might also want to create additional teams. Each team must have at least one administrator. Each team administrator can add team members. By default, team members are added to the Contributors group on the project level.
