# Azure Pipelines agents and pools

To build your code or deploy your software, you need to run tasks on an agent. An agent is a machine that runs the tasks in a job. Agents can be hosted agents, which are provided by Azure Pipelines, or self-hosted agents, which are machines that you set up and manage yourself.

## Microsoft-hosted agents

Microsoft-hosted agents are run by Microsoft and are available for every Azure Pipelines project. They come pre-configured with many popular tools.

Each time you run a pipeline, Azure Pipelines automatically selects an available Microsoft-hosted agent to run the job. The agent is then discarded after the job is complete.

Microsoft-hosted agents are free to use, but there are some limitations:

- You can't install additional software on a Microsoft-hosted agent.
- You can't customize the machine image that the agent runs on.
- You can't run more than one job at a time on a Microsoft-hosted agent.
- You can't run a job that takes longer than 6 hours on a Microsoft-hosted agent.
- You can't run a job that requires more than 30 GB of disk space on a Microsoft-hosted agent.
- You can't run a job that requires more than 8 GB of RAM on a Microsoft-hosted agent.
- You can't run a job that requires more than 2 cores on a Microsoft-hosted agent.
- You can't run a job that requires more than 1 GB of network bandwidth on a Microsoft-hosted agent.
- You can't run a job that requires more than 1 GB of disk I/O per second on a Microsoft-hosted agent.

## Self-hosted agents

Self-hosted agents are machines that you set up and manage yourself. You can install additional software on a self-hosted agent, and you can customize the machine image that the agent runs on.

Self-hosted agents are useful when you need more control over the environment that your code runs in.

To use a self-hosted agent, you need to install the Azure Pipelines agent software on the machine that you want to use as an agent. You can then configure your pipeline to use the self-hosted agent.

## Job types

In Azure DevOps, there are four types of jobs available:

- **Agent pool jobs**
- **Container jobs**
- **Deployment group jobs**
- **Agentless jobs or server jobs**

### Agent pool jobs

An agent job is a collection of steps that run on an agent that is part of an agent pool. An agent pool is a collection of agents that are available to run jobs.

In Azure Pipelines, pools are scoped to the organization.

When creating a build or release pipeline, you can select an agent pool to run the jobs in the pipeline.

Azure Pipelines provides a pre-defined agent pool called **Azure Pipelines** that contains Microsoft-hosted agents.

### Container jobs

A container job is a collection of steps that run in a container on an agent.

### Deployment group jobs

A deployment group job is a collection of steps that run on a machine that is part of a deployment group.

### Agentless jobs

An agentless job is a collection of steps that run directly on the Azure DevOps server.
