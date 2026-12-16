<!--
SPDX-FileCopyrightText: 2026 Dominik Wombacher <dominik@wombacher.cc>

SPDX-License-Identifier: Apache-2.0
-->

# Security and best practice review

Review date: 2026-12-16. Focus: security, hardening and AWS best practices.

## Table of Contents

* [Scope](#scope)
* [How to use this document](#how-to-use-this-document)
* [Background](#background)
* [Open decisions](#open-decisions)
* [Finding index](#finding-index)
* [High findings](#high-findings)
* [Medium findings](#medium-findings)
* [Low findings](#low-findings)
* [Notes on findings of the org review](#notes-on-findings-of-the-org-review)
* [Checked without finding](#checked-without-finding)
* [Open checks](#open-checks)
* [Suggested order of work](#suggested-order-of-work)
* [How the facts were verified](#how-the-facts-were-verified)
* [Check commands](#check-commands)

## Scope

| Repository | Commit | Role |
| --- | --- | --- |
| `infra-automation` (this repo) | `32bd74b` | Automation account, OpenTofu backend, KMS key |
| `infra-aws-org` | `522dd6b` | Management account, SCPs, RCPs |
| `git-repo-mgmt` | `182990e` | OpenTofu code that creates repos, roles and accounts |
| `build-helper-scripts` | `7ea23bf` | Reusable mirror workflow |

This repo was read in full. The other three were read where they connect to
this repo.

`infra-aws-org/REVIEW.md` is the org review. Its findings are named "org H2"
and so on in this document. Findings that the org review lists for this repo
are not repeated here: org H2, H4, M7, L4, L7, L15, L16 and the GitHub side
of org H1. This document holds new findings only.

No AWS access was available. All statements about deployed state come from
the code. Everything that needs a look at the account is listed in
[Open checks](#open-checks).

## How to use this document

* Each finding has an ID, the affected files with line numbers, the problem,
  a fix plan and a source.
* Fix one finding per change. Follow the workflow in
  [Check commands](#check-commands).
* Code snippets are drafts. None of them was deployed or tested.
* Line numbers drift. If a line does not match, search for the `Sid` or the
  resource name that the finding mentions.
* Severity: High means a path to full control or to all state data. Medium
  means a control that does not do what its name says, or a clear gap. Low
  means cleanup, consistency and small hardening.

## Background

### Identifiers

| Item | Value |
| --- | --- |
| Automation account | `992382418145`, in OU `Shared` |
| Management account | `992382651568` |
| Organization ID | `o-37w8eaobo2` |
| State bucket | `dominik-wombacher-iac-opentofu`, `eu-central-1` |
| Replica bucket | `dominik-wombacher-iac-opentofu-replica`, `eu-west-1` |
| Lock table | `dominik-wombacher-iac-opentofu` |
| KMS alias | `alias/backend-encryption`, multi-region key |

### How the parts work together

1. Four stacks are deployed by CloudFormation Git sync from the GitHub repo
   `wombelix/infra-automation`, branch `main`. Each `stack-deployment-*.yaml`
   file is one stack. Git sync deploys every push with the role
   `CustomerServiceRoleForCloudformationInfraAutomation`.
2. The stack `iam-cfn-roles` holds that role and the Git sync role. It is
   deployed by hand with `task iam-cfn-roles:deploy`.
3. `cfn/iac.yaml` creates the state bucket, the lock table, the GitHub OIDC
   provider, `GitRepoMgmtRole` and the permissions boundary
   `GitRepoMgmtPermissionBoundary`.
4. `git-repo-mgmt` assumes `GitRepoMgmtRole` through GitHub OIDC. It creates
   one role `GitHubOIDC-<repo>-ResourceAccess` per repo in this account, with
   the boundary and with inline policies per feature.
5. The mirror workflow of `build-helper-scripts` runs in most repos. It
   assumes the `ResourceAccess` role of the calling repo and reads a shared
   SSH deploy key from Parameter Store.
6. One KMS key encrypts the state objects, the client-side encrypted state,
   the lock table and the SecureString parameters.

### Facts about the platform that the findings rely on

* A resource-based policy with `"Principal": "*"` grants access to all
  principals in the account of the resource, limited only by its
  `Condition`. A missing allow in the identity policy, the permissions
  boundary or a session policy does not take that access away. Only an
  explicit deny does. Source:
  <https://docs.aws.amazon.com/ram/latest/userguide/getting-started-terms-and-concepts.html>
* Inside one account, an allow in the bucket policy is enough for an S3
  call. The identity policy does not need the same allow. KMS keys and role
  trust policies are exceptions. Source:
  <https://aws.amazon.com/blogs/security/announcing-an-update-to-iam-role-trust-policy-behavior/>
* The automation account is a member account. The SCPs and RCPs of
  `infra-aws-org` apply to it. The cost SCP allows only a short list of
  services there, among them `iam`, `s3`, `dynamodb`, `kms`, `sts`,
  `cloudformation` and Parameter Store.

## Open decisions

No decision was taken during this review. Each row has a recommendation.

| Topic | Recommendation |
| --- | --- |
| M3, two unused roles | Delete both if open check C1 shows no use. |
| M4, record of state access | Server access logs to a new log bucket, after org M2. |
| M5, Object Lock on the state bucket | Not now. Do the bucket policy step first. |
| L1, key rotation | Turn on. Cost is at most 2 USD per month and key. |
| L3, lock table | Keep the table until a move to native S3 locking is planned. |
| L5, stack policies | Termination protection yes, stack policies to consider. |

## Finding index

| ID | Severity | Title |
| --- | --- | --- |
| H1 | High | Every repo role can read and overwrite the state of all repos |
| H2 | High | A push to `main` gives full control of the automation account |
| M1 | Medium | `GitRepoMgmtRole` can create roles without the boundary |
| M2 | Medium | OIDC trust uses names only and does not bind the workflow |
| M3 | Medium | Two unused roles with full state and KMS access |
| M4 | Medium | No record of who reads or writes state |
| M5 | Medium | State history protection covers API deletes only |
| L1 | Low | KMS key rotation is off |
| L2 | Low | Writes are not forced to the backend KMS key |
| L3 | Low | Lock table settings |
| L4 | Low | Replication role and replica bucket policy |
| L5 | Low | Stack protection is unknown |
| L6 | Low | Comments that contradict the code |

## High findings

### H1 Every repo role can read and overwrite the state of all repos

Where:

* `cfn/iac.yaml:168-196`, bucket policy statements
  `AllowOrganizationListBucket` and `AllowOrganizationStateAccess`
* `cfn/iac.yaml:222-237`, lock table resource policy
* `git-repo-mgmt/modules/repos/aws_iam.tf:70-88`, path limit in the inline
  policy
* `git-repo-mgmt/modules/repos/aws_iam.tf:198-216`, `kms:Decrypt` for the
  deploy key feature

Problem: the bucket policy and the lock table policy allow `Principal: "*"`
with a condition on the role name `GitHubOIDC-*-ResourceAccess`. The comment
in line 167 says that path limits come from the policies attached to the
role. For roles in the automation account that is not the case. The allow in
the resource policy is enough on its own, see
[Background](#facts-about-the-platform-that-the-findings-rely-on).

Effect per role in this account with that name:

| Action | Granted by | Scope |
| --- | --- | --- |
| `s3:ListBucket` | bucket policy | whole bucket |
| `s3:GetObject`, `s3:PutObject` | bucket policy | `opentofu-states/*` |
| Lock table read, write, delete | table policy | all items |
| `kms:Decrypt` | inline policy of the role | backend key, no condition |

`git-repo-mgmt` sets `enable_aws_iam_role` for 16 repos. All 16 have the
deploy key feature, which grants `kms:Decrypt` on the backend key. Only
`domain-mgmt` has the backend feature. So a role such as
`GitHubOIDC-dotfiles-ResourceAccess` can:

* list all state files and download each of them, because S3 needs
  `kms:Decrypt` of the caller for SSE-KMS objects and the role has it
* decrypt the client-side encrypted state, because
  `git-repo-mgmt/terraform.tf:7-19` uses the same KMS key
* overwrite any state file. `kms:GenerateDataKey` is missing, but a request
  with the header for SSE-S3 needs no KMS call, see L2. The old version
  stays as a noncurrent version.
* delete or change lock items of other repos, which blocks their runs

Each role trusts `repo:wombelix/<repo>:ref:refs/heads/main`. A push to `main`
of any of these repos, or code in any workflow that runs there, is therefore
enough. The path limit in the inline policy of `domain-mgmt` has no effect.

The fix of org H2 step 1 does not close this. It adds the automation account
to `aws:PrincipalAccount`, and these roles are in that account.

Not tested against AWS. Open check C3 holds the test.

Fix plan in this repo:

1. Remove the line with `GitHubOIDC-*-ResourceAccess` from
   `AllowOrganizationListBucket`, from `AllowOrganizationStateAccess` and
   from the table policy. Roles in this account then get access from their
   inline policies only. `git-repo-mgmt` already writes these with the
   prefix `opentofu-states/<repo>/*`.
2. Do it in the same change as org H2 step 1. Both edit the same statements.
3. If org M4 ends with deleting `OpenTofuRemoteBackendAccessRole` in the
   management account, the three statements have no principal left. Remove
   them and the `OrganizationId` parameter of the bucket and table.
4. Fix the comment in line 167.

Risk of the change: `domain-mgmt` has used the wide allow so far. Its inline
policy allows `s3:ListBucket` only with the prefix condition
`opentofu-states/domain-mgmt/*`. Run `tofu plan` in `domain-mgmt` after the
deploy. `git-repo-mgmt` itself uses `GitRepoMgmtRole`, which has its own
identity policy and is not affected.

Follow-up in `git-repo-mgmt`, see its `REVIEW.md`:

* Limit the lock table access per repo with `dynamodb:LeadingKeys`.
* Limit `kms:Decrypt` of the deploy key feature with the encryption context
  of Parameter Store.

Check after the fix: open check C3 must end with access denied.

### H2 A push to main gives full control of the automation account

Where:

* `cfn/iam-cfn-roles.yaml:133-153`, statement `IAMRoleManagement`
* `cfn/iam-cfn-roles.yaml:154-178`, statements `IAMManagedPolicyManagement`
  and `IAMOIDCProviderManagement`
* `cfn/iam-cfn-roles.yaml:47-132`, statements for KMS, S3 and DynamoDB
* `cfn/iam-cfn-roles.yaml:179-197`, statement `CloudFormationManagement`
* `cfn/iam-cfn-roles.yaml:35-41`, trust policy

Problem: this is the counterpart of org H1 for this account. Git sync
deploys every push to `main` without approval. The execution role may
create and change any IAM role on `Resource: "*"`, attach any managed
policy, change any trust policy and pass any role, all without a
permissions boundary. The comment in line 27 calls this least privilege.

What a pushed template can do:

* Create a role with `AdministratorAccess` and any trust.
* Add an inline policy to the execution role itself with an
  `AWS::IAM::RolePolicy` resource.
* Change the trust of `GitRepoMgmtRole`. `AccountVendingRole` in the
  management account trusts that role by ARN
  (`infra-aws-org/cfn/iac.yaml:262-268`). Whoever controls it creates and
  closes accounts and decides which repo role may assume each
  `<repo>-ProjectRole`.
* Change any `GitHubOIDC-*-ResourceAccess` role. Each `ProjectRole` trusts
  one of them, so this is admin access to every project account.
* Read the forge tokens under `/secrets/` in Parameter Store.
* Change both KMS key policies and both bucket policies.

The SCPs limit the services of this account. They do not limit IAM, S3,
KMS or STS, so they do not stop any step of this list.

Other gaps in the same role:

* `iam:PassRole` on `*` without `iam:PassedToService`. The templates pass
  one role: the replication role to S3.
* `iam:AttachRolePolicy` and `iam:DetachRolePolicy` are not needed. No
  template uses `ManagedPolicyArns`.
* `CloudFormationManagement` is not needed. No template has nested stacks
  or StackSets.
* The S3 statement is on all buckets and holds actions that no template
  uses, for example `s3:PutBucketAcl`, `s3:PutBucketWebsite`,
  `s3:PutBucketCORS`, `s3:PutAccelerateConfiguration`,
  `s3:PutBucketNotification` and `s3:PutInventoryConfiguration`.
* The DynamoDB and KMS statements are on `*`.
* The trust policy has no `aws:SourceAccount` condition. The Git sync role
  in the same file has one.

Fix plan, AWS side, in `cfn/iam-cfn-roles.yaml`:

1. `IAMRoleManagement`: replace `Resource: "*"` with the four roles of the
   templates: `OpenTofuRemoteBackendRole`, `OpenTofuStateEncryptionRole`,
   `GitRepoMgmtRole` and `OpenTofuRemoteBackendReplicationRole`. Drop the
   first two if M3 ends with deleting them. The execution role is then no
   longer able to change itself.
2. Remove `iam:AttachRolePolicy` and `iam:DetachRolePolicy`.
3. Move `iam:PassRole` to its own statement:

   ```yaml
   - Sid: PassReplicationRoleToS3
     Effect: Allow
     Action: iam:PassRole
     Resource: !Sub "arn:${AWS::Partition}:iam::${AWS::AccountId}:role/OpenTofuRemoteBackendReplicationRole"
     Condition:
       StringEquals:
         iam:PassedToService: s3.amazonaws.com
   ```

4. `IAMManagedPolicyManagement`: scope to
   `policy/GitRepoMgmtPermissionBoundary` and to the new boundary of step 6.
5. `IAMOIDCProviderManagement`: scope to
   `oidc-provider/token.actions.githubusercontent.com`.
   `iam:ListOpenIDConnectProviders` needs `*` and its own statement.
6. Add a managed policy to the `iam-cfn-roles` stack as permissions
   boundary for the four roles. It allows the union of what they need
   today, taken from their policies in `cfn/iac.yaml` and
   `cfn/iac-replica.yaml`. Add the condition `iam:PermissionsBoundary` with
   its ARN to the statement for `iam:CreateRole`, `iam:PutRolePolicy`,
   `iam:DeleteRolePolicy` and `iam:UpdateAssumeRolePolicy`. All four
   actions support this condition key.
7. The four roles exist already. Setting `PermissionsBoundary` on them in
   the templates calls `iam:PutRolePermissionsBoundary`. Grant it with the
   same condition, so only this boundary can be set. Do not grant
   `iam:DeleteRolePermissionsBoundary`.
8. Remove the statement `CloudFormationManagement`.
9. Scope S3 to both bucket ARNs and remove the unused actions. Scope
   DynamoDB to the table ARN. For KMS, keep `kms:CreateKey` and
   `kms:ListAliases` on `*` and limit the other actions with
   `aws:ResourceTag/Environment` or `kms:ResourceAliases`. Use IAM last
   accessed data on the role to find more unused actions.
10. Add `aws:SourceAccount` to the trust policy, as in org M6. Org M6 notes
    that `aws:SourceArn` for stack operations is not verified. That still
    holds. Test with `aws:SourceAccount` alone first.
11. Deploy with `task iam-cfn-roles:diff` and `task iam-cfn-roles:deploy`.
    Then push a small change to each of the four stacks and check that Git
    sync still works.

What stays after this fix: a push can still change both bucket policies,
both KMS key policies, the boundary of `git-repo-mgmt` and the trust of
`GitRepoMgmtRole`, inside the new boundary. That is the purpose of the
repo. The GitHub side of org H1 remains the main control and applies to
this repo as written there.

## Medium findings

### M1 GitRepoMgmtRole can create roles without the boundary

Where: `cfn/iac.yaml:460-478` and `526-531`.

Problem:

* `CreateBackendAccessRoles` allows `iam:CreateRole` on
  `GitHubOIDC-*-ResourceAccess` without the condition
  `iam:PermissionsBoundary`. The comment says "boundary not evaluated".
  `iam:CreateRole` does support this condition key, see
  [How the facts were verified](#how-the-facts-were-verified).
* `AttachPermissionBoundary` allows `iam:PutRolePermissionsBoundary` with a
  condition. `DenyRemovingPermissionBoundary` denies the same action on
  `*`. The deny wins, so the allow has no effect.

Result: `GitRepoMgmtRole` can create a role with a matching name and no
boundary. All other actions need the boundary, so it cannot add policies to
such a role and cannot repair it. Until H1 is fixed, the name alone gives
such a role access to the state bucket and the lock table.

`git-repo-mgmt` passes the boundary in `CreateRole`
(`modules/repos/aws_iam.tf:59`), so the condition does not break it.

Fix plan:

1. Add the condition to `CreateBackendAccessRoles`. Move `iam:TagRole` to
   the statement `ManageTaggedBackendAccessRoles`, which has the condition
   already.

   ```yaml
   - Sid: CreateBackendAccessRoles
     Effect: Allow
     Action: iam:CreateRole
     Resource:
       - !Sub "arn:${AWS::Partition}:iam::${AWS::AccountId}:role/GitHubOIDC-*-ResourceAccess"
     Condition:
       StringEquals:
         "iam:PermissionsBoundary": !Ref GitRepoMgmtPermissionBoundary
   ```

2. Remove the statement `AttachPermissionBoundary`.
3. Fix both comments.
4. Run open check C2 to find existing roles without the boundary.
5. Run `tofu plan` in `git-repo-mgmt`. Then add a test repo role and remove
   it again.

### M2 OIDC trust uses names only and does not bind the workflow

Where: `cfn/iac.yaml:257-260`, `317-320` and `428-431`.

Problem: the three trust policies compare `sub` with
`repo:wombelix/<repo>:ref:refs/heads/main`.

* Names can change owner. AWS recommends the immutable claims
  `repository_id` and `repository_owner_id` in trust policies, because a
  freed name can be claimed by another account. Source:
  <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html>
* Any workflow file on `main` matches, also a reusable workflow from
  another repo. That is the base of org M7: the mirror workflow of
  `build-helper-scripts` can assume `GitRepoMgmtRole`.

IAM offers `job_workflow_ref`, `repository_id` and `repository_owner_id` as
condition keys for `token.actions.githubusercontent.com`. Org M7 lists this
as not verified. It is confirmed by the page above and by the service
reference.

Fix plan for `GitRepoMgmtRole`:

```yaml
Condition:
  StringEquals:
    token.actions.githubusercontent.com:aud: sts.amazonaws.com
    token.actions.githubusercontent.com:sub: repo:wombelix/git-repo-mgmt:ref:refs/heads/main
    token.actions.githubusercontent.com:repository_owner_id: "<owner id>"
    token.actions.githubusercontent.com:repository_id: "<repo id>"
    token.actions.githubusercontent.com:job_workflow_ref: wombelix/git-repo-mgmt/.github/workflows/opentofu.yml@refs/heads/main
```

1. Read the real claim values first, see open check C8. Not verified here:
   the exact value of `job_workflow_ref` for a job that calls a reusable
   workflow. The GitHub docs describe it as the ref path of the reusable
   workflow. Source:
   <https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect>
2. `git-repo-mgmt/modules/repos/locals.tf:296-303` notes a second `sub`
   format with IDs for repos created or renamed since 2026-07-15. A rename
   of `git-repo-mgmt` changes its `sub`. The trust then fails closed until
   this template is updated.
3. Deploy, then run the OpenTofu workflow of `git-repo-mgmt` once. The
   mirror workflow there must still pass, because it uses the
   `ResourceAccess` role.
4. Apply the same to the two roles of M3 if they stay.

### M3 Two unused roles with full state and KMS access

Where: `cfn/iac.yaml:246-346`, `OpenTofuRemoteBackendRole` and
`OpenTofuStateEncryptionRole`.

Problem: both roles trust GitHub Actions of this repo on `main`. This repo
has no OpenTofu code and one workflow, the mirror. A search over the local
checkouts of all repos finds the role names only in this repo, in the org
review and in a blog post from 2024.

`OpenTofuRemoteBackendRole` can read and write all of `opentofu-states/*`
and use the backend key. `OpenTofuStateEncryptionRole` can use the backend
key. The only code that can assume them today is the mirror workflow, see
org M7.

Fix plan:

1. Run open check C1 for the last-used date of both roles.
2. If unused: delete both roles, their policies, the two parameters and
   the two outputs from `cfn/iac.yaml` and `stack-deployment-iac.yaml`.
   Check first that no other stack imports the two exports.
3. If used by hand through Identity Center: keep the second trust
   statement and remove the GitHub statement.

### M4 No record of who reads or writes state

Where: `cfn/iac.yaml:81-133`. Commit `d454bb6` removed the access logging.

Problem: nothing records object level access to the state bucket. The
organization trail of org H3 is planned with management events only. After
an incident there is no way to tell who read a state file.

Why the removed logging never delivered: it had no destination bucket, so
the logs went to the state bucket itself. That bucket uses SSE-KMS as
default encryption. AWS requires SSE-S3 on the destination bucket. Source:
<https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshooting-server-access-logging.html>.
A second possible cause is the RCP statement `EnforceEncryption` of org M2,
which denies `s3:PutObject` without the encryption header. Not verified:
which of the two applied.

Options:

| Option | Cost | Notes |
| --- | --- | --- |
| Server access logs to a new log bucket | Storage only | Best effort delivery, hours of delay |
| S3 data events in the org trail of org H3 | Per event | Complete, needs an event selector for this bucket |

Fix plan for the first option:

1. Fix org M2 first.
2. Add a log bucket to `cfn/iac.yaml`: SSE-S3, Block Public Access, a
   lifecycle rule with expiry, no Object Lock, and the bucket policy for
   `logging.s3.amazonaws.com` with `aws:SourceArn` and `aws:SourceAccount`
   that commit `d454bb6` removed.
3. Set `LoggingConfiguration` with `DestinationBucketName` on the state
   bucket.
4. The RCP statement `EnforceConfusedDeputyProtection` applies to the log
   delivery. Check after one day that log objects arrive.
5. The execution role needs the new bucket in its S3 scope, see H2.

### M5 State history protection covers API deletes only

Where: `cfn/iac.yaml:145-155` and `cfn/iac-replica.yaml:124-134`,
statement `DenyDeletingOpenTofuStateFiles`.

Problem: the statement denies `s3:DeleteObject` and
`s3:DeleteObjectVersion` on `*.tfstate` for everyone except the Identity
Center admin role. Two other ways to lose history stay open:

* A lifecycle rule with expiry. Deny statements in a bucket policy do not
  stop lifecycle actions. AWS lists `s3:PutLifecycleConfiguration` as the
  third action that such a deny needs. Sources:
  <https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-lifecycle.html>
  and
  <https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html>
* `s3:PutBucketVersioning` with status `Suspended`. Later writes then
  replace the object without a new version.

Who can do this today: principals in this account with these IAM actions.
That is the CloudFormation execution role and the admin role. The backend
roles cannot.

Fix plan:

1. Add a statement to both bucket policies:

   ```yaml
   - Sid: DenyChangingStateRetention
     Effect: Deny
     Principal: "*"
     Action:
       - "s3:PutLifecycleConfiguration"
       - "s3:PutBucketVersioning"
     Resource: !GetAtt OpenTofuRemoteBackendBucket.Arn
     Condition:
       ArnNotLike:
         aws:PrincipalArn:
           - !Sub "arn:${AWS::Partition}:iam::${AWS::AccountId}:role/aws-reserved/sso.amazonaws.com/*AWSReservedSSO_AdministratorAccess_*"
           - !Sub "arn:${AWS::Partition}:iam::${AWS::AccountId}:role/CustomerServiceRoleForCloudformationInfraAutomation"
   ```

2. The replica policy grants `s3:PutBucketVersioning` to the replication
   role. Remove that grant first, see L4.
3. Limit of this fix: the execution role stays exempt and can also change
   the bucket policy. A pushed template can still remove history. Only H2
   on the GitHub side or Object Lock closes that.
4. To consider: Object Lock in governance mode with a default retention of
   some days. It protects versions against lifecycle expiry too. The root
   SCP denies `s3:BypassGovernanceRetention`. Not verified: that Object
   Lock can be enabled on this existing bucket through CloudFormation
   without replacement, and how it interacts with replication.

## Low findings

### L1 KMS key rotation is off

Where: `cfn/kms.yaml:21-28`. The comment gives cost as the reason.

The first and the second rotation each add 1 USD per month to a key. Later
rotations add nothing. Source: <https://aws.amazon.com/kms/pricing/>. Not
verified: if a replica key is charged for rotations as well.

Fix: set `EnableKeyRotation: True`. Old ciphertext stays readable, KMS
keeps all key versions. The execution role has `kms:EnableKeyRotation`.

### L2 Writes are not forced to the backend KMS key

Where: `cfn/iac.yaml:135-196`.

Default encryption applies only to requests without an encryption header.
A writer can send the header for SSE-S3 and store a state file that needs
no KMS permission to read. This is also what lets a role without
`kms:GenerateDataKey` overwrite state in H1.

Fix: add a deny statement to the bucket policy. Both condition keys are
listed for `s3:PutObject` in the service reference.

```yaml
- Sid: DenyWritesWithOtherEncryption
  Effect: Deny
  Principal: "*"
  Action: "s3:PutObject"
  Resource: !Sub "${OpenTofuRemoteBackendBucket.Arn}/*"
  Condition:
    StringNotEqualsIfExists:
      "s3:x-amz-server-side-encryption": "aws:kms"
      "s3:x-amz-server-side-encryption-aws-kms-key-id":
        Fn::ImportValue: !Sub ${KMSStackName}-KMSKeyBackendEncryptionArn
```

Not verified: that the two keys in one block act as intended here. Keys in
one block are combined with AND, so this draft denies only when both
differ. Split it into two statements if a test shows that. Test with a
write without header, one with SSE-S3 and one with another KMS key.

To consider: `BucketKeyEnabled: true` lowers the number of KMS requests.
It changes the encryption context from the object ARN to the bucket ARN,
which rules out conditions per object path. Decide together with the
follow-up of H1.

### L3 Lock table settings

Where: `cfn/iac.yaml:199-244`.

* `DeletionPolicy: Delete` with `UpdateReplacePolicy: Retain`. A stack
  delete removes the table, a replacement keeps it. Use `Retain` for both
  or add a comment with the reason.
* `DeletionProtectionEnabled` is not set. It is a boolean property of
  `AWS::DynamoDB::Table` and has no cost.
* The comment in line 144 mentions `*.tflock` files of native S3 locking.
  `git-repo-mgmt/terraform.tf:27` uses `dynamodb_table`. Native locking
  needs `s3:DeleteObject` on the lock file. No role policy and no boundary
  in this repo grants it. Add that before a move to native locking. The
  table and its resource policy can go after such a move.

### L4 Replication role and replica bucket policy

Where: `cfn/iac-replica.yaml:31-76` and `135-146`.

Compared with the AWS policy for replication of SSE-KMS objects. Source:
<https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-config-for-kms-objects.html>

* `AllowReplicationFromPrimary` grants `s3:PutBucketVersioning` on the
  replica bucket to the replication role. Same-account replication does
  not need it. Remove it together with `s3:GetBucketVersioning`.
* The role has no `s3:GetReplicationConfiguration` on the source bucket.
  The AWS policy lists it.
* `kms:Decrypt` and `kms:Encrypt` have no conditions. The AWS policy adds
  `kms:ViaService` and `kms:EncryptionContext:aws:s3:arn` to both.
* Run open check C4 before and after the change. It shows if replication
  works today.

### L5 Stack protection is unknown

The Git sync stacks are created in the console. The repo does not show if
termination protection is on. All data resources have
`DeletionPolicy: Retain`, so a stack delete loses no data. It does delete
the roles, the OIDC provider and both bucket policies.

* Turn on termination protection for the five stacks, see open check C5.
* To consider: a stack policy that denies `Update:Replace` and
  `Update:Delete` on both buckets, both KMS keys and the table. Neither the
  execution role nor the Git sync role has `cloudformation:SetStackPolicy`,
  so a push cannot lift it. Not verified: how Git sync reports a change
  that a stack policy blocks.

### L6 Comments that contradict the code

* `cfn/iam-cfn-roles.yaml:27`: "least-privilege". See H2.
* `cfn/iac.yaml:167`: "Path restrictions are enforced by the roles
  attached policies". See H1.
* `cfn/iac.yaml:349`: the boundary "can ONLY access OpenTofu backend
  resources". It also allows Parameter Store reads under `/projects/*` and
  `sts:AssumeRole` on `*-ProjectRole`. The README describes the second.
* `cfn/iac.yaml:460` and `469`: see M1.
* `cfn/iac.yaml:651-668`: `!Sub` with a map that repeats the parameter
  `ReplicaRegion`. The short form of lines 596-600 does the same.

## Notes on findings of the org review

New facts for findings that stay in the scope of the org review.

* Org H2: the table there says that `GitHubOIDC-<x>-ResourceAccess` has no
  access to the KMS key. That is right for the KMS key policy. Roles in
  the automation account get KMS access from their inline policies, see
  H1.
* Org M7: `job_workflow_ref` is available as condition key, see M2. The
  mirror workflow itself uses movable refs:
  `wombelix/params2env@main`, `actions/checkout@v7`,
  `aws-actions/configure-aws-credentials@v6` and a checkout of the default
  branch of `build-helper-scripts`.
* Org L15: since September 2024 S3 Lifecycle does not transition objects
  below 128 KB by default. State files are usually smaller. Both transition
  rules then do nothing. Open check C7 shows which default applies. Source:
  <https://docs.aws.amazon.com/cli/v1/reference/s3api/put-bucket-lifecycle-configuration.html>
* Org L16: the two CodeConnections connection IDs in
  `cfn/iam-cfn-roles.yaml:12-16` belong to that list.
* New cross-repo topic, recorded in `git-repo-mgmt/REVIEW.md`: 16 repos
  read one shared SSH deploy key for mirroring.

## Checked without finding

* Both buckets: all four Block Public Access settings, versioning, TLS
  only, `DeletionPolicy: Retain`.
* The exemption in `DenyDeletingOpenTofuStateFiles` uses the path
  `aws-reserved/sso.amazonaws.com/`. Only Identity Center can create roles
  there.
* OIDC provider: audience `sts.amazonaws.com`, all trust policies compare
  `sub` with `StringEquals` and a full ref.
* Git sync role: `aws:SourceAccount` and `aws:SourceArn` per connection,
  policy as in the AWS docs for Git sync.
* `GitRepoMgmtRole` cannot change itself, the boundary policy or roles
  without the boundary. Apart from M1 the boundary design holds.
* SSH private keys are written with ephemeral values and write-only
  attributes in `git-repo-mgmt`. They are not in the state.
* KMS key: `BypassPolicyLockoutSafetyCheck: False`, deny for
  `kms:ScheduleKeyDeletion`, 30 days pending window, `Retain`.
* No secret in the repo. The gitleaks hook passes.

## Open checks

None of these commands was run. Run them in the automation account,
region `eu-central-1`, unless stated. If a command fails on its syntax,
check it with `--help`.

C1, last use of the roles of M3. Expected: no date, or an old one.

```bash
aws iam get-role --role-name OpenTofuRemoteBackendRole \
  --query Role.RoleLastUsed
aws iam get-role --role-name OpenTofuStateEncryptionRole \
  --query Role.RoleLastUsed
```

C2, repo roles and their boundary, for M1. Expected: every role shows the
ARN of `GitRepoMgmtPermissionBoundary`.

```bash
aws iam list-roles \
  --query "Roles[?starts_with(RoleName,'GitHubOIDC-')].RoleName" \
  --output text | tr '\t' '\n' | while read -r role; do
  aws iam get-role --role-name "$role" \
    --query "[Role.RoleName,Role.PermissionsBoundary.PermissionsBoundaryArn]" \
    --output text
done
```

C3, test of H1. The Identity Center admin role may assume the repo roles.
Expected today: the download works. Expected after the fix: access denied.
Delete the file afterwards.

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::992382418145:role/GitHubOIDC-dotfiles-ResourceAccess \
  --role-session-name review-h1
```

```bash
# with the credentials from the first command
aws s3api list-objects-v2 --bucket dominik-wombacher-iac-opentofu \
  --prefix opentofu-states/ --query 'Contents[].Key'
aws s3api get-object --bucket dominik-wombacher-iac-opentofu \
  --key opentofu-states/git-repo-mgmt/terraform.tfstate review-h1.tfstate
```

C4, replication, for L4. Expected: `COMPLETED`.

```bash
aws s3api head-object --bucket dominik-wombacher-iac-opentofu \
  --key opentofu-states/git-repo-mgmt/terraform.tfstate \
  --query ReplicationStatus
```

C5, stack protection, for L5. Run in both regions.

```bash
aws cloudformation describe-stacks \
  --query "Stacks[].[StackName,EnableTerminationProtection,RoleARN]" \
  --output table
```

C6, Parameter Store. Expected: everything under `/secrets/` is a
`SecureString`. Note the KMS key per parameter.

```bash
aws ssm describe-parameters \
  --query "Parameters[].[Name,Type,KeyId]" --output table
```

C7, lifecycle default, for the note on org L15.

```bash
aws s3api get-bucket-lifecycle-configuration \
  --bucket dominik-wombacher-iac-opentofu \
  --query TransitionDefaultMinimumObjectSize
aws s3api list-object-versions --bucket dominik-wombacher-iac-opentofu \
  --prefix opentofu-states/ \
  --query "Versions[].[Key,Size,StorageClass,IsLatest]" --output table
```

C8, token claims, for M2. After a run of the OpenTofu workflow and of the
mirror workflow in `git-repo-mgmt`, read the claims of both calls from the
CloudTrail event history. The event `AssumeRoleWithWebIdentity` shows the
subject. If `job_workflow_ref` is not in the event, print the token claims
in a test workflow. Never print the token itself.

```bash
event=AssumeRoleWithWebIdentity
aws cloudtrail lookup-events --max-results 20 \
  --lookup-attributes "AttributeKey=EventName,AttributeValue=$event" \
  --query "Events[].CloudTrailEvent"
```

## Suggested order of work

1. Run the open checks C1 to C8 and note the results in this file.
2. GitHub side of org H1 for this repo.
3. H1 together with org H2 step 1.
4. M3, because its result shrinks H2 and M2.
5. M2, then org M7.
6. H2.
7. M1.
8. L4, then M5.
9. Org M2, then M4.
10. Low findings, in any order.

## How the facts were verified

* AWS documentation, through the links in each finding.
* Condition keys come from the public AWS service reference. To repeat a
  lookup, replace the service prefix and the action name:

  ```bash
  curl -sS https://servicereference.us-east-1.amazonaws.com/v1/iam/iam.json \
    | jq '.Actions[] | select(.Name=="CreateRole") | .ActionConditionKeys'
  ```

  Looked up this way: `iam:PermissionsBoundary` for `CreateRole`,
  `PutRolePolicy`, `DeleteRole`, `UpdateAssumeRolePolicy`,
  `AttachRolePolicy` and `PutRolePermissionsBoundary`.
  `iam:PassedToService` for `PassRole`. `dynamodb:LeadingKeys` for
  `GetItem` and `DeleteItem`. The GitHub claims for
  `sts:AssumeRoleWithWebIdentity`. The two encryption keys for
  `s3:PutObject`. `s3:PutLifecycleConfiguration` and
  `s3:PutBucketVersioning` have no condition key of their own.
* Use of role names: a text search over the local checkouts of all repos.
* Repo counts in H1: `grep` for the feature flags in
  `git-repo-mgmt/repo_*.tf`.
* Statements marked "Not verified" could not be confirmed from docs or
  code. Confirm them before acting on them.

## Check commands

The repo defines its checks in `.pre-commit-config.yaml`: whitespace and
YAML hooks, markdownlint, REUSE, gitleaks, cfn-lint, shellcheck and
actionlint. The commit message hook is commitizen.

```bash
pre-commit run --all-files
```

At the reviewed commit these hooks passed: `check-yaml`, `check-json`,
`check-added-large-files`, `reuse`, `gitleaks`, `cfn-lint` and
`shellcheck`. Not run during the review: the two whitespace fixers and the
two hooks that need Docker.

For a change to a Git sync stack: push, then watch the Git sync tab of the
stack. For the `iam-cfn-roles` stack:

```bash
task iam-cfn-roles:diff
task iam-cfn-roles:deploy
```

Changes to the bucket policy, the table policy and both KMS key policies
take effect at once for all repos. Test a change with one repo role first,
as in open check C3.
