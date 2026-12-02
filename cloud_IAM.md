# Cloud IAM and the Principle of Least Privilege

## 1. What is IAM?

**Identity and Access Management (IAM)** is a system for controlling who can access cloud resources and what actions they can perform.

For example, a cloud application may need to read files from object storage, while a developer may need permission to deploy updates. IAM helps grant each identity only the access it needs.

IAM commonly manages:

- **Identities:** users, groups, and service identities or roles
- **Authentication:** verifying who or what is making a request
- **Authorization:** deciding which actions are allowed
- **Policies:** rules that define permissions

Authentication and authorization are related, but they answer different questions:

| Concept | Question |
|---|---|
| Authentication | Who are you? |
| Authorization | What are you allowed to do? |

## 2. The principle of least privilege

The **principle of least privilege** means giving an identity only the permissions required to perform its current task, and no more.

Suppose a website needs to display images stored in a cloud bucket.

- The website needs permission to read those images.
- It does not need permission to delete the bucket.
- It does not need permission to create new users.
- It does not need administrator access to the entire cloud account.

Giving the website broad permissions would increase the damage possible if its credentials were stolen or its code were compromised.

## 3. How IAM permissions work

An access decision commonly depends on:

- **Principal:** the user, role, or service making the request
- **Action:** the operation being requested, such as reading or deleting a file
- **Resource:** the cloud resource the action targets
- **Policy:** the rules used to evaluate the request
- **Conditions:** optional requirements, such as the request coming from a particular network or time period

A simplified policy might mean:

> Allow the application to read objects from the `website-images` bucket, but do not allow it to delete objects or change bucket settings.

The exact policy format differs between cloud providers.

## 4. Users, groups, and roles

These terms are common in IAM systems, though their exact behavior varies by provider.

### Users

A user represents a person or a specific identity that can make requests.

### Groups

A group collects users so permissions can be managed together. For example, a `Developers` group might receive access to development resources.

### Roles

A role is an identity with a set of permissions that can often be assumed temporarily by a person or service.

Roles are useful for applications because they can provide temporary credentials instead of requiring long-lived access keys to be stored in code.

## 5. Why broad permissions are risky

Imagine a student project that stores uploaded assignment files in cloud storage.

If the application has full administrative access, a bug or stolen credential could potentially:

- Delete files
- Change storage permissions
- Create or modify resources
- Access unrelated data

If the application has only permission to upload files to one specific location, the potential damage is much smaller.

**Least privilege reduces the impact of mistakes and compromised credentials.** It does not replace other security controls, but it limits what an identity can do.

## 6. Good IAM practices

1. **Grant only required permissions.** Avoid administrator access for routine tasks.
2. **Prefer temporary credentials.** Use roles or other short-lived credentials where supported.
3. **Do not hard-code secrets.** Never commit access keys, passwords, or tokens to a public repository.
4. **Review permissions regularly.** Remove access that is no longer needed.
5. **Separate environments.** Development and production should not automatically share the same permissions.
6. **Enable multi-factor authentication (MFA).** Use it for human accounts where supported, especially privileged accounts.
7. **Audit access.** Review logs and permission changes to detect unexpected activity.

## 7. Example: permissions for a student web application

Consider a simple application with three identities:

| Identity | Required access |
|---|---|
| Developer | Deploy application updates to the development environment |
| Web application | Read public images from one storage location |
| Database service | Access its own database |

The web application should not inherit the developer's deployment permissions. Each identity should receive only the access required for its own job.

This separation makes the system easier to secure and easier to troubleshoot.

## 8. Common mistakes

- Giving every user administrator permissions because it is convenient
- Sharing one access key across multiple people and applications
- Storing credentials in source code or configuration files committed to GitHub
- Leaving unused accounts and permissions active
- Assuming that authentication alone means a request is authorized
- Giving an application permissions to resources it does not use

## 9. Quick review

1. What is the difference between authentication and authorization?
2. Explain the principle of least privilege in your own words.
3. Why might a role be safer than a long-lived access key for an application?
4. What is one risk of giving a web application administrator permissions?
5. Why should development and production permissions be separated?

## 10. Practical challenge

Design IAM permissions for a small student portal with these components:

- A developer who deploys application updates
- A web application that reads profile pictures
- A database that stores student records

For each identity, write down:

1. Which resources it needs to access
2. Which actions it needs to perform
3. One permission it should **not** receive

**Goal:** Create the narrowest set of permissions that still lets each component do its job.

## Key takeaway

IAM controls access to cloud resources. The principle of least privilege keeps that access limited, reducing the damage that can result from mistakes, compromised credentials, or insecure applications.
