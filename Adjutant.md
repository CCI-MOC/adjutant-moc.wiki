# What is Adjutant?
[Adjutant](https://docs.openstack.org/adjutant/latest/) is a workflow framework for automating admin operations in OpenStack. It provides some standard actions that fill in the missing functionality in the [Identity service](https://docs.openstack.org/keystone/latest/) and also allows for writing your own business-logic actions and connections to external systems. The sky is the limit!

## Terminology
There are several concepts that are necessary to help understand how adjutant works.

## Actions
Actions are a single unit of a workflow that needs automating, ex. creating a new project, setting the quota on a project, adding a user to the project.

## Tasks
Tasks are an entire workflow and are divided into several actions. For example, the sign up task will be composed of the actions of: creating a project, setting the quota, and adding the person who requested one. Firing up a task can be restricted to a specific subset of users, or be unrestricted. It can also necessitate admin approval after being fired up, or be automatically approved without intervention.

## Tokens
After being approved, a task may require an additional step of user input. This is performed by minting a UUID token, which the user can submit together with the additional information required to allow the operation to continue where it left off.

## Delegate APIs
These are action-less tasks that query and return the state of the system but do not perform any modifications on it. For example, querying the access list of a project or requesting billing information.

## Feature Sets
These are collection of actions, tasks, and delegate APIs that can extend the already present functionality in adjutant, replacing its plugin mechanism.