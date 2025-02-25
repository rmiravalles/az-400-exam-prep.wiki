# Deployment gates

Deployment gates are a feature of Azure DevOps that allow you to define checks that must be passed before a deployment can proceed. These checks can be manual or automated, and can include things like:

- Approvals from specific users or groups
- Automated tests
- Quality checks
- Performance checks
- Security checks
- Compliance checks
- Other custom checks

Deployment gates can be added to a release pipeline to ensure that the release meets the necessary criteria before it is deployed to a target environment. This helps to ensure that the release is of high quality and that it meets the required standards before it is made available to users.

Deployment gates can be configured to run in sequence or in parallel, and can be set to automatically retry if they fail. They can also be configured to wait for a specified amount of time before proceeding, to allow for manual intervention if necessary.

You can enable gates at the start of a stage (Pre-deployment conditions) or at the end of a stage (Post-deployment conditions) or for both.

The following gates are available in Azure DevOps by default:

- Invoke Azure Function
- Query Azure Monitor Alert
- Invoke REST API
- Query Work Items
- Check Azure Policy compliance