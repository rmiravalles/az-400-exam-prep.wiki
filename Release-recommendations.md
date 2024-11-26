# Release recommendations

This section provides recommendations for the release stage of the DevOps lifecycle. The release stage is where you deploy your application to a target environment. The target environment can be a development, test, staging, or production environment. The release stage is the final stage of the DevOps lifecycle.

## Release approval

In the release stage, you can configure approvals to ensure that the release is approved by the appropriate stakeholders before it is deployed to the target environment. You can configure manual approvals, automated approvals, or a combination of both. You can set up approvals for each stage of the release pipeline. Predeployment approvals run at the beginning of the stage, and postdeployment approvals run at the end of the stage.

### Manual approvals

Manual approvals require a user to manually approve the release before it is deployed to the target environment. Manual approvals are useful when you want to ensure that the release is approved by the appropriate stakeholders before it is deployed.

### Automated approvals

Automated approvals use predefined criteria to automatically approve the release.

### Combination of manual and automated approvals

You can configure a combination of manual and automated approvals to ensure that the release is approved by the appropriate stakeholders before it is deployed. For example, you can configure manual approvals for releases that are deployed to the production environment and automated approvals for releases that are deployed to the development environment.

## Release gates

In the release stage, you can configure gates to ensure that the release meets predefined criteria before it is deployed to the target environment.

### Predeployment gates

Predeployment gates run before the release is deployed to the target environment. Predeployment gates are useful when you want to ensure that the release meets certain criteria before it is deployed.

### Postdeployment gates

Postdeployment gates run after the release is deployed to the target environment. Postdeployment gates are useful when you want to ensure that the release meets certain criteria after it is deployed.

## GitOps release strategy

GitOps is a strategy for managing infrastructure and application deployments using Git repositories as the source of truth. With GitOps, you store the desired state of your infrastructure and application deployments in Git repositories. You use GitOps tools to automatically deploy the desired state to the target environment.

> The core principles of GitOps are declarative configuration, version control, automation, and continuous delivery.

### Declarative configuration

Declarative configuration means that you define the desired state of your infrastructure and application deployments in configuration files. You do not define the steps required to achieve the desired state.

### Version control

Version control means that you store the configuration files in a version control system such as Git. You can track changes to the configuration files over time and revert to previous versions if needed.

### Automation

Automation means that you use GitOps tools to automatically deploy the desired state to the target environment. The GitOps tools monitor the Git repositories for changes to the configuration files and automatically deploy the changes to the target environment.

### Continuous delivery

Continuous delivery means that you can deploy changes to the target environment quickly and reliably. With GitOps, you can automate the deployment process and ensure that the desired state is always deployed to the target environment.

### Immutable infrastructure

Immutable infrastructure means that your infrastructure and application components are treated as disposable entities. When you need to make changes to the infrastructure or application components, you create new entities rather than modifying existing entities.

### Rollback and recovery

Rollback and recovery means that you can easily roll back changes to the target environment if needed. With GitOps, you can revert to a previous version of the configuration files in Git and automatically deploy the previous version to the target environment.

### Observability

Observability means that you can monitor the state of the target environment and the deployment process. With GitOps, you can use monitoring tools, such as Azure Monitor, Prometheus or Grafana, to track the health and performance of the target environment and the deployment process.
