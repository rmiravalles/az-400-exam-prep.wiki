# GitHub Actions

GitHub Actions is a feature of GitHub that allows you to automate your workflow. It is a CI/CD tool that allows you to build, test, and deploy your code directly from GitHub. GitHub Actions are defined in a YAML file that is stored in the repository. The YAML file describes the steps that are required to build, test, and deploy your code. GitHub Actions can be triggered by events such as a push to a branch, a pull request, or a new release.

Actions are executed on GitHub-hosted runners or self-hosted runners. GitHub-hosted runners are virtual machines that are hosted by GitHub. They are pre-configured with the tools and libraries that are required to build, test, and deploy your code. Self-hosted runners are machines that you manage yourself. You can use self-hosted runners to run actions on your own infrastructure.

## Components of a GitHub Actions workflow

GitHub tracks **events** that occur in your repository and **triggers** **workflows** based on those events. Workflows can also start on a schedule or be triggered manually. A workflow is a configurable automated process made up of one or more **jobs**. Each job runs on a separate runner, and each job can contain multiple steps. A step is a unit of work that needs to be done in a job. For example, a step can be to run a script, publish an artifact, or send a notification.

![GitHub Actions workflow](https://learn.microsoft.com/en-us/training/wwl-azure/introduction-to-github-actions/media/actions-structure-1b8448db.png)

### Syntax of a GitHub Actions workflow

A GitHub Actions workflow is defined in a YAML file that is stored in the `.github/workflows` directory of the repository. The YAML file describes the jobs, steps, and triggers that are required to automate the workflow.

Syntax elements of a GitHub Actions workflow:

- **Name**: The name of the workflow.
- **On**: The event that triggers the workflow.
- **Jobs**: The jobs that are executed in the workflow.
- **Runs-on**: The runner that the job runs on.
- **Steps**: The steps that are executed in a job.
- **Uses**: The action that is used in a step.
- **Run**: Tells the job to execute a command on the runner.

## Events

Events are implemented by the `on` keyword in the workflow file. Events can be triggered by a variety of actions.

### Scheduled events

Scheduled events are triggered at a specific time. You can use scheduled events to run a workflow at a specific time, such as every day at midnight.

```yaml
on:
  schedule:
    - cron: '0 8-17 * * 1-5'
```

### Code events

Code events are triggered by actions such as pushing code to a branch, creating a pull request, or creating a release.

```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  release:
    types: [published]
```

### External events

External events are triggered by external actions such as a repository dispatch event or a workflow run event.

```yaml
on:
  repository_dispatch:
    types: [my-event-type]
  workflow_run:
    workflows: ["my-workflow"]
    types:
      - completed
```

### Webhook events

Webhook events are triggered by a webhook event.

```yaml
on:
  webhook:
    types: [pull_request]
```

## Jobs

Jobs are implemented by the `jobs` keyword in the workflow file. Jobs are the units of work that are executed in a workflow. Each job runs on a separate runner. Steps in a job are executed on the same runner and share the same filesystem. By default, jobs run in parallel, but you can configure them to run sequentially.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      - name: Build code
        run: npm run build
      - name: Test code
        run: npm test
```

### Jobs with dependencies

You can define jobs that depend on other jobs. Jobs with dependencies run after the jobs that they depend on have completed successfully.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      - name: Build code
        run: npm run build

  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      - name: Test code
        run: npm test
```
