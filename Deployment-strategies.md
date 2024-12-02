# Deployment strategies

## Blue-green deployment

Blue-green deployment is a technique that reduces downtime and risk by running two identical production environments called Blue and Green. At any time, only one of the environments is live, with the live environment serving all production traffic. For example, if Blue is currently live, Green is idle and vice versa.

When you are ready to deploy a new version of your software, you deploy it to the environment that is not live. For example, if Blue is live, you deploy the new version to Green. Once the new version of the software is deployed to Green and you have tested it, you can switch the router to make Green live. This way, you can deploy new versions of your software with zero downtime.

![Blue-green deployment](https://learn.microsoft.com/en-us/training/wwl-azure/implement-blue-green-deployment-feature-toggles/media/blue-green-new-58f05eb7.png)

### Advantages of blue-green deployment

- **Zero downtime**: Blue-green deployment ensures that there is no downtime during the deployment process. You can deploy new versions of your software without affecting the availability of your application.
- **Rollback**: If the new version of the software has issues, you can easily switch back to the previous version by routing traffic back to the Blue environment.
- **Testing**: Blue-green deployment allows you to test the new version of the software in a production-like environment before making it live.
- **Scalability**: Blue-green deployment allows you to scale your application horizontally by adding more instances of the environment that is not live.
- **Security**: Blue-green deployment reduces the risk of security vulnerabilities by allowing you to test the new version of the software in a controlled environment before making it live.

### Disadvantages of blue-green deployment

- **Cost**: Blue-green deployment requires running two identical production environments, which can increase the cost of deployment.
- **Complexity**: Blue-green deployment requires additional infrastructure and automation to manage the two environments and switch traffic between them.
- **Data migration**: Blue-green deployment can be complex if your application requires data migration between the two environments.
- **Stateful applications**: Blue-green deployment can be challenging for stateful applications that store data locally, as the data needs to be synchronized between the two environments.
- **Resource utilization**: Blue-green deployment can lead to underutilization of resources if one of the environments is idle most of the time.
- **Dependency management**: Blue-green deployment requires careful management of dependencies to ensure that the two environments are in sync.
- **Rollback complexity**: Rolling back a blue-green deployment can be complex if the new version of the software has made changes to the database schema or data format.
- **Network configuration**: Blue-green deployment requires careful configuration of the network to ensure that traffic is routed correctly between the two environments.

## Canary deployment

Canary deployment is a technique that reduces risk by gradually rolling out a new version of your software to a small subset of users before making it available to the entire user base. The new version of the software is deployed to a small group of users, called the canary group, and monitored for issues. If the new version of the software performs well, it is gradually rolled out to more users until it is available to the entire user base.

![Canary deployment](https://learn.microsoft.com/en-us/training/wwl-azure/implement-canary-releases-dark-launching/media/canary-release-47d754eb.png)

### Advantages of canary deployment

- **Risk reduction**: Canary deployment reduces the risk of deploying a new version of the software by gradually rolling it out to a small subset of users.
- **Early feedback**: Canary deployment allows you to get early feedback on the new version of the software from a small group of users before making it available to the entire user base.
- **Rollback**: If the new version of the software has issues, you can easily roll back the deployment by stopping the rollout to the canary group.
- **Testing**: Canary deployment allows you to test the new version of the software in a production-like environment before making it available to the entire user base.

### Disadvantages of canary deployment

- **Complexity**: Canary deployment requires additional infrastructure and automation to manage the rollout to the canary group and monitor the performance of the new version of the software.
- **Resource utilization**: Canary deployment can lead to underutilization of resources if the canary group is small or if the new version of the software performs poorly.
- **Dependency management**: Canary deployment requires careful management of dependencies to ensure that the new version of the software is compatible with the existing infrastructure.
- **Rollback complexity**: Rolling back a canary deployment can be complex if the new version of the software has made changes to the database schema or data format.
- **Network configuration**: Canary deployment requires careful configuration of the network to ensure that traffic is routed correctly to the canary group.

## A/B testing

A/B testing is a technique that allows you to compare two versions of a software application to determine which one performs better. The two versions, called A and B, are identical except for one variation that might affect a user's behavior. For example, you might test two different user interfaces, two different algorithms, or two different pricing models.

A/B testing is typically used to test changes to a software application that are expected to have a measurable impact on user behavior, such as changes to the user interface, the user experience, or the performance of the application. By comparing the two versions of the software, you can determine which version performs better and make data-driven decisions about which changes to deploy to the entire user base.

## Rolling deployment

Rolling deployment is a technique that reduces downtime and risk by gradually rolling out a new version of your software to all instances of your application. The new version of the software is deployed to one instance at a time, and the traffic is gradually shifted from the old version to the new version. This way, you can deploy new versions of your software with zero downtime and minimal risk.

## Feature flags

Feature flags are a technique that allows you to control the visibility of new features in your software application. A feature flag is a configuration setting that determines whether a feature is enabled or disabled for a user or a group of users. By using feature flags, you can deploy new features to your software application without making them visible to all users. This allows you to test new features in a production-like environment before making them available to the entire user base.

## Lifecycle hooks

You can achieve these deployment strategies using lifecycle hooks in your deployment pipeline. Lifecycle hooks are custom scripts that are executed at specific points in the deployment process. For example, you can use a pre-deploy hook to run tests before deploying a new version of your software, or a post-deploy hook to send notifications after the deployment is complete. By using lifecycle hooks, you can customize the deployment process to meet the specific requirements of your software application.

### Available lifecycle hooks

- **preDeploy**: Executes before deploying a new version of your software. You can use this hook to run tests, check dependencies, or perform other tasks before deploying the new version.
- **deploy**: Executes during the deployment process. You can use this hook to deploy the new version of your software to the production environment.
- **routeTraffic**: Executes after the new version of your software is deployed. You can use this hook to switch traffic from the old version to the new version.
- **postRouteTraffic**: Executes after traffic has been routed to the new version of your software. You can use this hook to perform cleanup tasks or send notifications after the deployment is complete.
- **on: failure**: Executes when a deployment fails. You can use this hook to roll back the deployment, send notifications, or perform other tasks when a deployment fails.
- **on: success**: Executes when a deployment is successful. You can use this hook to send notifications, perform cleanup tasks, or perform other tasks when a deployment is successful.
