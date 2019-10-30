The goal of the project, is to eventually support multiple cloud platforms in tandem, ex. OpenStack and OpenShift. This requires that a mapping between the concepts of these multiple services be made and only the least common denominator be used.

# Identity Concepts

## Projects
Both [OpenStack](https://docs.openstack.org/keystone/latest/admin/identity-concepts.html) and [OpenShift](https://docs.openshift.com/enterprise/3.0/architecture/core_concepts/projects_and_users.html#namespaces) support the concept of a project.

OpenStack limits project names to a maximum of [64 characters](https://opendev.org/openstack/keystone/src/commit/20344d952a516c711ebf426cd8120e68e99a25eb/keystone/resource/schema.py#L17-L22).

OpenShift [limits](https://cookbook.openshift.org/projects-and-user-collaboration/why-when-i-try-to-create-a-new-project-does-it-keep-failing.html) project names to a maximum of 63 characters, with only lowercase, numbers and dashes allowed.
