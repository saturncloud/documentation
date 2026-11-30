# Saturn Users and IAM Roles

{{% alert title="Cloud scope" %}}
This article describes AWS-specific configuration using AWS IAM and EKS IRSA. If you are installing Saturn Cloud on other cloud providers, see the [Getting Started guide](/docs) or contact us at <a href="mailto:support@saturncloud.io">support@saturncloud.io</a> for equivalent guidance.
{{% /alert %}}

Saturn Cloud allows administrators to grant access to IAM roles to Saturn users. When a user has an IAM role, their resources will be run as that IAM role, granting their resources the permission to connect to other AWS components that the role has permissions for. This can be very useful in limiting who can access items like S3 buckets.

## Requirements

The Saturn Cloud infrastructure is built on top of AWS EKS. Associating IAM roles with Saturn users leverages EKS mechanisms for mapping [IAM roles to pods via service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html). In order to do this, you must contact support@saturncloud.io in order to enable IRSA for your EKS cluster.

## Creating Roles

Roles need to have the appropriate trust relationship in order to be used with Saturn Cloud. These are straightforward to create in the AWS console.

First, navigate to the [IAM role page in the AWS console](https://console.aws.amazon.com/iamv2/home?#/roles). Click on "Create Role"

<img width=300 src="/images/docs/create-role.webp" alt-text="Create Role" class="doc-image"/>

Next, select "Web Identity", and choose the OIDC provider for your EKS cluster. Choose `sts.amazonaws.com` as the audience.

<img src="/images/docs/web-identity.webp" alt-text="Create Role" class="doc-image"/>

At this point you can continue with role creation and permissions configuration as you would with any other IAM role. The console only adds the audience (`:aud`) condition, so after the role is created, edit its trust policy to add a subject (`:sub`) condition for the Saturn Cloud service account that will use the role.

The trust policy should match this pattern:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::XXXX:oidc-provider/oidc.eks.us-west-2.amazonaws.com/id/XXXX"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.us-west-2.amazonaws.com/id/XXXX:aud": "sts.amazonaws.com",
          "oidc.eks.us-west-2.amazonaws.com/id/XXXX:sub": "system:serviceaccount:main-namespace:<name>"
        }
      }
    }
  ]
}
```

The value for "Federated" should be the ARN of your OIDC provider, and the `StringEquals` keys should start with the name of the identity provider. Replace `<name>` with the name of the service account you create in Saturn Cloud (see below).

## Attaching roles

After the role is created, attach it to users and groups within Saturn Cloud:

1. Go to **Account**, open the **Service Accounts** tab, and create a service account with the role ARN in **IAM Role Arn**. Use the same name as in the trust policy.
2. Open the user or group, go to its **Service Accounts** tab, and click **Associate a Service Account**.

You can grant users and groups multiple service accounts. If a user or group only has access to one, it will be automatically attached to their resources. Otherwise, they can choose which one to attach to each resource.

{{% enterprise_docs_view %}}
