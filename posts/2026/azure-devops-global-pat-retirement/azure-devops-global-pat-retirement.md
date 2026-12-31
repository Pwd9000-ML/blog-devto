---
title: 'Azure DevOps Global PATs Are Retiring: Migrate Your Pipelines to Microsoft Entra Before They Break'
published: false
description: 'Find global PATs before 27 January 2027 and migrate an Azure Pipelines checkout and a scheduled PowerShell job to Microsoft Entra.'
tags: 'azuredevops, devops, azure, security'
cover_image: 'https://raw.githubusercontent.com/Pwd9000-ML/blog-devto/main/posts/2026/azure-devops-global-pat-retirement/assets/main.png'
canonical_url: null
id: 5423378
series: null
date: '2026-12-31T10:16:10Z'
---

Your Azure DevOps personal access token (PAT) expires in June 2027. You only use it to read one Git repository. Do you need to do anything before **27 January 2027**?

That depends on what you selected in the **Organization** dropdown when you created it.

Back in 2021, I wrote about [restricting Azure DevOps PATs using Azure AD policies](https://dev.to/pwd9000/restrict-azure-devops-pat-tokens-with-azure-ad-policy-3315). At the time I was interested in how long a PAT could live and how much access it had. Today I'd like you to check one particular setting: **All accessible organizations**.

Microsoft is [retiring global PATs in Azure DevOps Services](https://devblogs.microsoft.com/devops/retirement-of-global-personal-access-tokens-in-azure-devops/). On 27 January 2027 they'll stop working, even if the expiry date on the token says otherwise. If you had 1 December 2026 in your change calendar, Microsoft postponed the retirement and [confirmed the new date on 11 December](https://devblogs.microsoft.com/devops/reduce-pat-usage-in-azure-devops-2026-refresh/).

## Which PATs are affected?

There are two settings that are quite easy to confuse here. **Which organisations** can I use this token in? And **what can I do** with it once I'm there?

| PAT in Azure DevOps Services | Affected by this retirement? |
| --- | --- |
| All accessible organizations, Code (Read), used by just one build | **Yes** |
| One organisation, Full access, used by ten builds | **No**, but I'd have a word with whoever configured those builds! |

The second PAT still has its normal expiry date and is subject to your organisation's policies. The [retirement notice](https://devblogs.microsoft.com/devops/retirement-of-global-personal-access-tokens-in-azure-devops/) also explicitly excludes **Azure DevOps Server**.

## Step 1: Find the token, then find everything that uses it

Sign in to Azure DevOps Services, open **User settings** (top right) and select **Personal access tokens**. Set **Access scope** to **All accessible organizations** and **Status** to **Active**.

You're looking at **your** PATs. An empty list tells you nothing about the account that set up your release pipeline three years ago.

For each token, get the owner to trace the references in variable groups, service connections, Key Vault and scheduled scripts. Record the secret's **name**, never its value. I'd use one row per consumer, even if the PAT is the same:

| Secret reference | Consumer | What does it actually need to do? | When will we know it works? |
| --- | --- | --- | --- |
| `PlatformReadPat` | `Orders-CI` | Check out a shared Terraform module | Next clean build |
| `PlatformReadPat` | Month-end PowerShell report | Read the repository's default branch | Next report run |

See the problem? If you fix the build today and wait for the report to run on 31 January, you'll find out about the second dependency **four days too late**.

Let's migrate both. You can [download the migration checklist](https://raw.githubusercontent.com/Pwd9000-ML/blog-devto/main/posts/2026/azure-devops-global-pat-retirement/assets/migration-checklist.txt) to use with your own pipelines.

## Step 2: Give the pipeline its own identity

In this example my application lives in the `contoso-apps` Azure DevOps organisation. The platform team maintains a private Azure Repos Git repository called `terraform-network` in the `Shared` project in `contoso-platform`.

I want to check out the module alongside my application. I don't need to deploy anything to Azure, and I certainly don't need permission to push changes back to the platform team's repository.

```text
contoso-apps                                 contoso-platform
Orders-CI                                    Shared
    |                                            |
    +-- Azure DevOps service connection          +-- terraform-network
             |                                            ^
             +-- Entra identity: orders-module-reader ----+ Read
```

The important bit here is the **type of service connection**. If you've used workload identity federation to deploy Terraform to Azure, you're probably used to selecting **Azure Resource Manager**. This time we're connecting to **Azure DevOps** itself.

With federation, the pipeline can obtain a short-lived Microsoft Entra access token for `orders-module-reader` without storing a password. There are two separate permission checks: can `Orders-CI` use the connection, and can `orders-module-reader` read the repository? You can get the first one right and still fail the checkout.

Microsoft's [August walkthrough](https://devblogs.microsoft.com/devops/you-can-now-use-the-azure-devops-service-connection-instead-of-a-pat-or-build-session-token/) shows **Azure DevOps (preview)**. The [setup guide](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/add-devops-entra-service-connection?view=azure-devops) calls it **Azure DevOps**. I couldn't verify a GA announcement for this connection type, so check your preview policy before rolling it out.

### Prerequisites

- Two Azure DevOps Services organisations connected to the **same Microsoft Entra tenant**. Cross-organisation doesn't mean cross-tenant.
- An Azure Pipelines project with access to a Microsoft-hosted Ubuntu agent. For the example, the module repository has a `main` branch with a `main.tf` file at its root.
- A Microsoft Entra service principal, permission to add it to both organisations and someone who can grant read access to the target repository.
- The **Creator** or **Administrator** role for service connections in the source project, and permission to configure a federated credential on the identity (or help from its owner).

### Configure the identity

1. In the **Microsoft Entra admin centre**, go to **App registrations** > **New registration**. Register `orders-module-reader` for your tenant. Leave the redirect URI blank. You don't need to create a client secret.
2. In **both** Azure DevOps organisations, go to **Organization settings** > **Users** > **Add users**. Add the service principal and select the relevant project. For access to Azure Repos, use **Basic** or higher. Check the licensing cost in each organisation.
3. In the target project, grant the identity **View project-level information** and **Read** on `terraform-network`. Check inherited permissions too. Adding it to the project's **Readers** group may give it access to more repositories than you intended.

One gotcha when [adding a service principal to Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/integrate/get-started/authentication/service-principal-managed-identity?view=azure-devops): if you're using the object ID, take it from **Enterprise applications**, not the object ID of the app registration.

### Create the service connection

In the **source** project:

1. Go to **Project settings** > **Service connections** > **New service connection** > **Azure DevOps**.
2. Select **Different organization** and enter `contoso-platform`.
3. Select `orders-module-reader` and name the connection `ado-platform-read`.
4. Leave **Grant access permission to all pipelines** unchecked. Save the connection and authorise only the pipeline that needs it.

If the connection is saved as a draft, check the message before changing any permissions. Azure DevOps can display the **Issuer** and **Subject identifier** for the identity owner to configure the federated credential manually. Once that's done, finish saving the connection.

## Step 3: Replace the scripted Git checkout

If your YAML currently calls a PowerShell script to build an authorisation header from a PAT and clone the second repository, you can remove that entire step for this scenario.

Here's a standalone pipeline you can run manually. Substitute your connection name, project, repository, branch and a file you expect to find in the module.

```yaml
trigger: none

pool:
  vmImage: ubuntu-latest

resources:
  repositories:
    - repository: network
      type: git
      name: Shared/terraform-network
      endpoint: ado-platform-read
      ref: refs/heads/main

steps:
  - checkout: self
    path: s/app

  - checkout: network
    path: s/modules/network

  - pwsh: |
      $module = Join-Path $env:PIPELINE_WORKSPACE 's/modules/network'
      $file = Join-Path $module 'main.tf'
      if (-not (Test-Path -LiteralPath $file -PathType Leaf)) {
          throw "Expected module file missing: $file"
      }
      $commit = git -C $module rev-parse HEAD
      if ($LASTEXITCODE -ne 0) { throw 'Could not read the module commit.' }
      Write-Host "Network module commit: $commit"
    displayName: Verify the network module checkout
```

Notice what's **missing** from `name: Shared/terraform-network`? The organisation. The `endpoint` points to the service connection we configured for `contoso-platform`. `network` is just the alias we use in the checkout step.

I've also set [both checkout paths](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/steps-checkout?view=azure-pipelines) explicitly. They're relative to `$(Pipeline.Workspace)`. If your existing build assumes the application is at the root of `s`, update its working directory to `s/app` before adding the second checkout.

### How do I know it worked?

Run the example on a fresh agent without linking the old variable group. If Azure Pipelines asks you to authorise the resource, check the pipeline and connection names before permitting it.

Compare the **Network module commit** in the log with the commit on the target branch at checkout time. Then run your actual build with the PAT reference removed.

A successful checkout doesn't prove that `terraform init` will work. If your [module source](https://developer.hashicorp.com/terraform/language/modules/configuration) still points at a Git URL, a clean Terraform initialisation will make its **own** Git request. With the root module in `s/app`, you could use `source = "../modules/network"` to consume the checkout above. If you previously pinned a release in the Git URL, pin the equivalent `ref` in the pipeline rather than silently switching to `main`.

For the same reason, if the pipeline also restores packages from Azure Artifacts, test a restore with a cold cache. Microsoft documents [using the service connection with `NuGetAuthenticate@1`](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/add-devops-entra-service-connection?view=azure-devops#access-artifact-feeds). Repository read access doesn't grant feed access.

## Step 4: What about that month-end PowerShell job?

Let's say the report runs as a scheduled task on an Azure VM. I wouldn't move it into Azure Pipelines just to get rid of a PAT.

On a dedicated VM, enable **Identity** > **System assigned** > **On** and save. Add the VM's managed identity to `contoso-platform` with the same read-only access to the target repository as above. It doesn't need access to `contoso-apps`.

Run the following on that VM using PowerShell 7 and a current Azure CLI. Change the example names to match your environment. This replaces the part of the report that looks up the default branch.

```powershell
$org = 'contoso-platform'
$project = 'Shared'
$repo = 'terraform-network'
$uri = "https://dev.azure.com/$org/$project/_apis/git/repositories/${repo}?api-version=7.1"

az login --identity --allow-no-subscriptions --output none
if ($LASTEXITCODE -ne 0) { throw 'Managed identity sign-in failed.' }

$branch = az rest --method get --url $uri `
    --resource 499b84ac-1321-427f-aa17-267ca6975798 `
    --query defaultBranch --output tsv

if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($branch)) {
    throw "Could not determine the default branch for $repo."
}
Write-Output "$repo default branch: $branch"
```

That GUID is the [Azure DevOps resource ID](https://learn.microsoft.com/en-us/azure/devops/cli/entra-tokens?view=azure-devops), not your tenant ID or subscription ID. The CLI [signs in as the VM's identity](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli-managed-identity) and handles authentication for the [repository lookup](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/repositories/get-repository?view=azure-devops-rest-7.1). There's no token for the script to print or pass around.

For a repository whose default branch is `main`, expect `terraform-network default branch: refs/heads/main`. Now run the report **as the scheduled task**, without the PAT, and compare its output with the previous report. Don't just run it in your own PowerShell session and call it a day.

I'd avoid using a shared build VM for this. Other workloads running on that machine could use its managed identity too.

## Troubleshooting

| Symptom | What I'd check first |
| --- | --- |
| The pipeline stops before the first checkout | Does `endpoint` match the connection name, and is this pipeline authorised to use it? |
| `TF401444` asks the application to sign in using a browser | Check that the service principal was added as a user in the correct Azure DevOps organisation. |
| `VS800075` says the project doesn't exist or you don't have permission | Check the target organisation, project name, project visibility permissions and the identity's access level. |
| Checkout works, but the build can't find the application | Check the working directory after adding the second checkout. |
| The VM signs in, but the repository lookup fails | Check the VM's identity in the target organisation. Granting the pipeline's identity access won't help the VM. |

## My take

If you've got a third-party integration that only supports PATs, [an organisation-scoped PAT](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops) with the minimum scopes and a short lifetime is a reasonable interim fix, provided your policies allow it. Give the exception an owner and a review date.

Once you've exercised every consumer, revoke the old global PAT, remove the redundant secret references and run the jobs again. Then look at [restricting new PAT creation](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/manage-pats-with-policies-for-administrators?view=azure-devops). Turning on that policy won't revoke the tokens you've already issued.

If I had an hour to spend on this today, I'd start with the jobs that **won't run again before 27 January**. Your CI build will probably tell you by lunchtime if you've missed something. Your month-end report won't.

### _Author_

{% user pwd9000 %}

Like, share, follow me on: :octopus: [GitHub](https://github.com/Pwd9000-ML) | :penguin: [X](https://x.com/pwd9000) | :space_invader: [LinkedIn](https://www.linkedin.com/in/marcel-pwd9000/)

Date: 31-12-2026
