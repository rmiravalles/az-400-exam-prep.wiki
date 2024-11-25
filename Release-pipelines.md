# Release pipelines

Release pipelines are a way to automate the deployment of applications to a target environment. They are a sequence of stages that describe the steps to deploy an application to a target environment. Each stage in a release pipeline can have one or more jobs, and each job can have one or more tasks. A task is a unit of work that needs to be done in a job. For example, a task can be to copy files to a target machine, run a script, or publish an artifact.

Release pipelines are defined in a YAML file that is stored in the repository. The YAML file describes the stages, jobs, and tasks that are required to deploy an application to a target environment. The YAML file is used by Azure Pipelines to create a release pipeline that automates the deployment of the application.

## Components of a release pipeline

A release pipeline consists of the following components:

- **Stages**: A stage is a logical grouping of tasks that are executed in sequence. Each stage in a release pipeline represents a phase in the deployment process. For example, you can have a stage for building the application, a stage for running tests, and a stage for deploying the application to a target environment.
- **Jobs**: A job is a collection of tasks that are executed on an agent. Every stage in a release pipeline has at least one job. A job can contain multiple tasks, and each task can run on the same agent or a different agent.
- **Tasks**: A task is a unit of work that needs to be done in a job. For example, a task can be to copy files to a target machine, run a script, or publish an artifact.
- **Variables**: Variables are used to store values that can be used in tasks. For example, you can use variables to store the connection string to a database or the path to a file.
- **Triggers**: Triggers are used to define when a release pipeline should be triggered. For example, you can trigger a release pipeline when a new build is available or when a new artifact is published. A trigger can be:
  - **Continuous deployment trigger**: A continuous deployment trigger is used to automatically trigger a release pipeline when a new build is available.
  - **Scheduled trigger**: A scheduled trigger is used to trigger a release pipeline at a specific time.
  - **Manual trigger**: A manual trigger is used to manually trigger a release pipeline.
- **Approvals**: Approvals are used to define who can approve a release before it is deployed to a target environment. For example, you can require that a release is approved by a specific user or a group of users before it is deployed.
- **Artifacts**: Artifacts are the files that are produced by a build pipeline and consumed by a release pipeline. For example, an artifact can be a package that contains the application code and configuration files.

## Artifact sources

An artifact source is a location where the artifacts that are consumed by a release pipeline are stored. An artifact source can be a build pipeline, a GitHub repository, or a file share. When you define an artifact source in a release pipeline, you specify the location of the artifacts and the version of the artifacts that should be consumed by the release pipeline.

> In general, the idea about build and release pipelines and Continuous Delivery is to build once and deploy many times. It means that an artificat will be deployed to multiple environments. The artifact is the same, but the configuration is different. This is called immutability.

## Release jobs

A job is a collection of tasks that are executed sequentially on an agent. Every build or deployment pipeline has at least one job. A job can contain multiple tasks, and each task can run on the same agent or a different agent. A job can also have dependencies on other jobs, which means that it will only run if the other jobs have completed successfully.
