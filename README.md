# AWS Serverless SaaS Workshop
The goal of this workshop is to build a multi-tenant Software-as-a-Service (SaaS) solution using AWS Serverless Services, such as Amazon API Gateway, Amazon Cognito, AWS Lambda, Amazon DynamoDB, AWS CodePipeline, and Amazon CloudWatch.

By the end of this workshop you will be able to understand the challenges that are unique to a SaaS based delivery, such as onboarding, tenant isolation, data partitioning, tenant deployment pipelines, observability, and how to address them using AWS Serverless services.

This workshop is inspired by the [SaaS Factory Serverless SaaS reference solution](https://github.com/aws-samples/aws-saas-factory-ref-solution-serverless-saas). At the end of this workshop, you will build a fully functional SaaS application that will be similar to this reference solution.

# Security notice for existing deployments (2026-12-08)

**This affects you only if you deployed Lab5, Lab6, Solution/Lab5 or Solution/Lab6 before 2026-12-08.** Fixing the source does not change a stack that is already deployed, so if you have a live deployment you need to take action.

**What was wrong.** The Admin API's resource policy allows every signed AWS principal by default and relies on an explicit `Deny` per privileged route. The `Deny` protecting `PUT /provisioning/{tenantid}` named the path parameter literally. The resource in those statements is an execute-api ARN compared against the *requested path*, not an OpenAPI route key, so `{tenantid}` was matched as a literal string and never equalled a real path such as `/PUT/provisioning/tenant-abc`. The statement applied to no request. That route deletes a tenant's CloudFormation stack, and in this workshop every non-Platinum tenant shares one stack.

**Are you affected?** In your deployed copy, run:

```bash
grep -n "PUT/provisioning" Lab6/server/nested_templates/apigateway.yaml
```

substituting whichever variant you deployed. If it reads `/PUT/provisioning/{tenantid}` you are affected. If it reads `/PUT/provisioning/*` you already have the fix.

**Immediate remediation, smallest blast radius.** Patch the policy on the live API without touching anything else — replace the one `Resource` value with `.../PUT/provisioning/*`:

```bash
aws apigateway update-rest-api --rest-api-id <your-admin-api-id> \
  --patch-operations op=replace,path=/policy,value='<your corrected policy JSON>'
```

This takes effect immediately. It does leave your deployed stack drifted from its template, so follow it with the redeploy below.

**Converging your infrastructure as code.** This repository has no tagged releases, and `main` has moved on for reasons unrelated to this fix. Review what you are about to apply before applying it:

```bash
git log --oneline <your-deployed-commit>..127c147
git diff <your-deployed-commit> 127c147 -- Lab6/server
```

Then, from the `server` directory of the variant you deployed (`Lab5/server`, `Lab6/server`, `Solution/Lab5/server` or `Solution/Lab6/server`):

```bash
sam build -t shared-template.yaml --use-container
sam deploy --config-file shared-samconfig.toml --region=<the region you deployed to> --confirm-changeset
```

Notes on those commands:

- `--use-container` is required, not conventional: the shared layer includes `python-jose[cryptography]`, which has native components that must be built against the Lambda runtime. Docker needs to be running.
- `--confirm-changeset` is deliberate. `shared-samconfig.toml` ships with `confirm_changeset = false`, so without it `sam deploy` applies the whole diff without showing you what it is changing.
- Omitting `--parameter-overrides` is safe. SAM reuses the stack's existing values for any parameter you do not override, so your Cognito callback URL parameters are left alone.
- **Only the shared stack needs redeploying.** The affected resource policy exists only on the Admin API in `shared-template.yaml`; there is no copy in `tenant-template.yaml`. Your tenant stacks are unaffected.
- This is an **in-place** update to the existing REST API. Its API id and invoke URL do not change, so no client configuration needs updating.

**Checking whether the route was invoked.** Neither source below is conclusive on its own, so treat this as indicative:

- The `AdminApiGatewayAccessLogs` log group (30-day retention) records the caller identity and the *templated* `resourcePath`. Look for `PUT` entries on `/provisioning/{tenantid}` whose `caller` is not your `TenantManagementLambdaExecutionRole`. The log format captures neither the request body nor the resolved path, so it will not tell you which tenant was targeted.
- Cross-check CloudFormation deletion events on your tenant stacks against the tenant-management service's own logs. CloudTrail attributes the delete to the Lambda's role either way, so it does not by itself distinguish a legitimate deprovision from an induced one.

**What this fix does not change.** Stated so the notice is not read as a clean bill of health:

- The resource policy remains a blocklist — a blanket `Allow` for `Principal: "*"` on `execute-api:/*/*/*`, with safety depending on each privileged route having a matching `Deny`. A route added without one is open by default.
- `DeProvisionTenantLambdaExecutionRole` still grants `Action: "*"` on `Resource: "*"`, as its own source comment acknowledges.
- The deprovisioning handler still takes the tenant id from the request body rather than from the `{tenantid}` path parameter.

These are workshop simplifications rather than patterns to copy into production. This sample is example code for learning, not a supported product, and should not be deployed as-is for production use.

Reported through the [AWS Vulnerability Reporting Program](https://aws.amazon.com/security/vulnerability-reporting/) by **mindthehack**. Fixed in [PR #78](https://github.com/aws-samples/aws-serverless-saas-workshop/pull/78), commit `127c147`.

# Starting the workshop
Follow this link for detailed instructions to run this workshop in your AWS Account: https://catalog.us-east-1.prod.workshops.aws/v2/workshops/b0c6ad36-0a4b-45d8-856b-8a64f0ac76bb/en-US

## Development Environment Options

This workshop provides two options for setting up your development environment:

1. **VSCode Server (Recommended)**: A modern, feature-rich development environment that replaces Cloud9 (which is being deprecated). See the [VSCodeSetup](./VSCodeSetup/README.md) directory for instructions.

2. **Cloud9 (Legacy)**: The original Cloud9-based development environment. This option is maintained for backward compatibility but is not recommended for new deployments. See the [Cloud9Setup](./Cloud9Setup/README.md) directory for instructions.

For more details on the VSCode Server setup, see the [event-engine-assets](./event-engine-assets/README.md) directory.

# License
The documentation is made available under the Creative Commons Attribution-ShareAlike 4.0 International License. See the LICENSE file.

The sample code within this documentation is made available under the MIT-0 license. See the LICENSE-SAMPLECODE file.
