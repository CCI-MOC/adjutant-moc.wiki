The recommended method of deploying Adjutant-MOC on the MOC is through the Ansible playbooks located in `/playbooks`. The are specific to CentOS 7 and untested on CentOS 8. These facilitate the deployment on both staging and production with the goal of making the two environments as similar to each other to prevent issues in configuration rather than the code itself.

Note that the container must have previously been built and pushed to Docker Hub or a registry that the node has access to.

# Using Ansible Playbook
Copy the `hosts.sample.ini` file to `hosts.ini` and edit the vars and hosts as necessary. Documentation for each of the vars is provided in the file itself as a single source of truth.

After that, the playbook can be run as `ansible-playbook -i hosts.ini site.yaml`.

Access to the host is configured via an Apache HTTPD proxy.

The configuration for adjutant is located in the folder `/app/adjutant/conf` which gets mapped to the container's `/etc/adjutant`. Logs are therefore located at `/app/adjutant/conf/adjutant.log`.

# Upgrades
WIP