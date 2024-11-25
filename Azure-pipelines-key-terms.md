# Azure pipelines key terms

## Introduction

Azure Pipelines is a cloud-based service that you can use to automatically build and test your code project and make it available to other users. It works with just about any language or project type. Azure Pipelines combines continuous integration (CI) and continuous delivery (CD) to constantly and consistently test and build your code and ship it to any target.

![Azure Pipelines](https://learn.microsoft.com/en-us/training/wwl-azure/explore-azure-pipelines/media/key-pipeline-concepts-overview-ca80c85c.png)

## Key terms

### Pipeline

A pipeline is a set of instructions that define how your code is built, tested, and deployed. Pipelines are made up of one or more stages, which are made up of one or more jobs. Each job runs on an agent, which is a machine that runs the tasks in the job. Pipelines are defined in a YAML file that is stored in your code repository.

### Job

A job is a set of tasks that run on an agent. Jobs are used to define the steps that need to be taken to build, test, or deploy your code. Each job runs on a separate agent, which can be a virtual machine, container, or hosted agent.

### Agent

An agent is a machine that runs the tasks in a job. Agents can be hosted agents, which are provided by Azure Pipelines, or self-hosted agents, which are machines that you set up and manage yourself. Agents run on Windows, Linux, or macOS.

### Artifact

An artifact is a file or set of files that are produced by a job and can be used by other jobs in the pipeline. Artifacts are used to pass data between jobs, such as build outputs or test results. Artifacts can be stored in Azure Pipelines or in an external location.

### Build

A build is the process of compiling source code into executable code. It represents one execution of a pipeline.

> The build pipeline compiles, tests, and eventually produces an immutable package stored in a secure place (storage account, database, and so on).

### Release

A release is the process of deploying code to a target environment, such as development, staging, or production. It represents one execution of a pipeline.

> The release pipeline then uses a secure connection to this secured place to get the build artifact and do extra actions to deploy it to an environment.

### Stage

A stage is a group of jobs that run in parallel. Stages are used to define the different phases of your pipeline, such as build, test, and deploy. Each stage can have one or more jobs, which run on the same agent.

### Task

A task is a single unit of work that is performed by an agent. Tasks are used to define the individual steps that need to be taken to build, test, or deploy your code. Tasks can be built-in tasks that are provided by Azure Pipelines, or custom tasks that you create yourself.

### Trigger

A trigger is an event that starts a pipeline run. Triggers can be manual, scheduled, or continuous. Manual triggers require a user to start the pipeline run, scheduled triggers start the pipeline run at a specific time, and continuous triggers start the pipeline run whenever there is a change to the code repository.

## Azure Pipelines visual designer

Azure Pipelines provides a visual designer that you can use to create and edit your pipelines. The visual designer allows you to define your pipeline using a graphical interface, rather than writing the YAML file by hand. You can use the visual designer to add tasks, configure triggers, and define variables for your pipeline. This is often referred to as the classic editor, or Classic Pipelines.

![Azure Pipelines visual designer](https://learn.microsoft.com/en-us/training/wwl-azure/describe-pipelines-concurrency/media/flowchart-edit-code-94cc665f.png)

## Azure Pipelines YAML

Azure Pipelines also allows you to define your pipelines using YAML, which is a human-readable data serialization format. YAML pipelines are defined in a YAML file that is stored in your code repository. YAML pipelines provide a more flexible and powerful way to define your pipelines, and are often used for more complex scenarios.

The ability to define pipelines using YAML helps you to manage your pipeline as code, which means that you can version control your pipeline definition, and track changes to your pipeline over time.

> While there's a slightly higher learning curve to using YAML, it's now the recommended way to define your pipelines in Azure Pipelines.
