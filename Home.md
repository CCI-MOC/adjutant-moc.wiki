# Overview
We want to create a set of services to enable tenants to provision and self-manage projects across a variety of cloud platforms. 

##  Terminology
* Cloud Platform - Services such as OpenStack, OpenShift, Kubernetes.
* Project - A container for resources. In cloud platforms, resources (virtual machines, pods, images, volumes, etc) are owned and contained by a project rather than a user.
* Onboarding - The process of getting started with a cloud provider, aka creating a project, selecting the services and adding collaborators.

# Design
Adjutant-MOC is built as a [feature set](Adjutant#feature-sets) on top of [adjutant](Adjutant). This allows it to build upon the foundational concepts and functionality of adjutant, while including its own set of functionality.

##  Current Functionality

### Sign Up
This task allows an authenticated user to request a project. It requires the user to specify a project_name, description, organization, organization_role, phone number, MOC sponsor or point of contact.
