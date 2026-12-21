Task 1: Jinja2 Templates

Templates let you generate config files dynamically using variables and facts.

1) Create `templates/nginx-vhost.conf.j2`:

        # Managed by Ansible -- do not edit manually
        server {
            listen {{ http_port | default(80) }};
            server_name {{ ansible_hostname }};
        
            root /var/www/{{ app_name }};
            index index.html;
        
            location / {
                try_files $uri $uri/ =404;
            }
        
            access_log /var/log/nginx/{{ app_name }}_access.log;
            error_log /var/log/nginx/{{ app_name }}_error.log;
        }

2) Create a playbook `template-demo.yml`:

        ---
        - name: Deploy Nginx with template
          hosts: web
          become: true
          vars:
            app_name: terraweek-app
            http_port: 80
        
          tasks:
            - name: Install Nginx
              yum:
                name: nginx
                state: present
        
            - name: Create web root
              file:
                path: "/var/www/{{ app_name }}"
                state: directory
                mode: '0755'
        
            - name: Deploy vhost config from template
              template:
                src: templates/nginx-vhost.conf.j2
                dest: "/etc/nginx/conf.d/{{ app_name }}.conf"
                owner: root
                mode: '0644'
              notify: Restart Nginx
        
            - name: Deploy index page
              copy:
                content: "<h1>{{ app_name }}</h1><p>Host: {{ ansible_hostname }} | IP: {{ ansible_default_ipv4.address }}</p>"
                dest: "/var/www/{{ app_name }}/index.html"
        
          handlers:
            - name: Restart Nginx
              service:
                name: nginx
                state: restarted

Run it with `--diff` to see the rendered template:

- ansible-playbook template-demo.yml --diff

        PLAY [Deploy Nginx with template] 
        
        TASK [Gathering Facts]
        ok: [worker-amazon]
        
        TASK [Install Nginx]
        ok: [worker-amazon]
        
        TASK [Create web root]
        --- before
        +++ after
        @@ -1,4 +1,4 @@
         {
             "path": "/var/www/terraweek-app",
        -    "state": "absent"
        +    "state": "directory"
         }
        
        changed: [worker-amazon]
        
        TASK [Deploy vhost config from template] 
        +++ after: /home/ubuntu/.ansible/tmp/ansible-local-1713m2ah8tuf/tmpko1j2zwt/nginx-vhost.conf.j2
        @@ -0,0 +1,15 @@
        +# Managed by Ansible -- do not edit manually
        +server {
        +    listen 80;
        +    server_name ip-172-31-32-99;
        +
        +    root /var/www/terraweek-app;
        +    index index.html;
        +
        +    location / {
        +        try_files $uri $uri/ =404;
        +    }
        +
        +    access_log /var/log/nginx/terraweek-app_access.log;
        +    error_log /var/log/nginx/terraweek-app_error.log;
        +}
        
        changed: [worker-amazon]
        
        TASK [Deploy index page] 
        --- before
        +++ after: /var/www/terraweek-app/index.html
        @@ -0,0 +1 @@
        +<h1>terraweek-app</h1><p>Host: ip-172-31-32-99 | IP: 172.31.32.99</p>
        \ No newline at end of file
        
        changed: [worker-amazon]
        
        RUNNING HANDLER [Restart Nginx]
        changed: [worker-amazon]
        
        PLAY RECAP 
        worker-amazon              : ok=6    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

*Verify*: SSH into the web server and read the generated config. Are the variables replaced with actual values?

- ssh -i "terra-automate-key" ec2-user@ec2-35-88-70-33.us-west-2.compute.amazonaws.com

- cat /etc/nginx/conf.d/terraweek-app.conf

        # Managed by Ansible -- do not edit manually
        server {
            listen 80;
            server_name ip-172-31-32-99;
        
            root /var/www/terraweek-app;
            index index.html;
        
            location / {
                try_files $uri $uri/ =404;
            }
        
            access_log /var/log/nginx/terraweek-app_access.log;
            error_log /var/log/nginx/terraweek-app_error.log;
        }

- sudo nginx -t

        nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
        nginx: configuration file /etc/nginx/nginx.conf test is successful

- curl http://$(hostname -s)

        <h1>terraweek-app</h1><p>Host: ip-172-31-32-99 | IP: 172.31.32.99

---

Task 2: Understand the Role Structure

An Ansible role has a fixed directory structure. Each directory has a specific purpose:

        roles/
          webserver/
            tasks/
              main.yml         # The main task list
            handlers/
              main.yml         # Handlers (restart services, etc.)
            templates/
              nginx.conf.j2    # Jinja2 templates
            files/
              index.html       # Static files to copy
            vars/
              main.yml         # Role variables (high priority)
            defaults/
              main.yml         # Default variables (low priority, easily overridden)
            meta/
              main.yml         # Role metadata and dependencies

Every directory contains a `main.yml` that Ansible loads automatically. You only create the directories you need.

Generate a skeleton with:

- ansible-galaxy init roles/webserver

        - Role roles/webserver was created successfully

Explore the generated directory. Read the README.md that Galaxy creates.

*Document*: What is the difference between `vars/main.yml` and `defaults/main.yml`?

|                 | defaults/main.yml                                                                  | vars/main.yml                                                           |
|-----------------|------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| Precedence      | Lowest of all variable sources                                                     | High (above inventory vars, play vars, and facts)                       |
| Overridden by   | Almost anything: inventory, group_vars, play vars, -e                              | Only a few things, such as -e extra vars, set_fact, and task-level vars |
| Purpose         | The roles public settings and their sensible defaults	The roles internal constants |                                                                         |
| Typical content | http_port: 80, app_name: myapp                                                     | Package names per OS, internal paths, fixed file locations              |

---

Task 3: Build a Custom Webserver Role

Build a complete `webserver` role from scratch:

`roles/webserver/defaults/main.yml`:

        ---
        http_port: 80
        app_name: myapp
        max_connections: 512

`roles/webserver/tasks/main.yml`:

        ---
        - name: Install Nginx
          yum:
            name: nginx
            state: present
        
        - name: Deploy Nginx config
          template:
            src: nginx.conf.j2
            dest: /etc/nginx/nginx.conf
            owner: root
            mode: '0644'
          notify: Restart Nginx
        
        - name: Deploy vhost config
          template:
            src: vhost.conf.j2
            dest: "/etc/nginx/conf.d/{{ app_name }}.conf"
            owner: root
            mode: '0644'
          notify: Restart Nginx
        
        - name: Create web root
          file:
            path: "/var/www/{{ app_name }}"
            state: directory
            mode: '0755'
        
        - name: Deploy index page
          template:
            src: index.html.j2
            dest: "/var/www/{{ app_name }}/index.html"
            mode: '0644'
        
        - name: Start and enable Nginx
          service:
            name: nginx
            state: started
            enabled: true

`roles/webserver/handlers/main.yml`:

        ---
        - name: Restart Nginx
          service:
            name: nginx
            state: restarted

`roles/webserver/templates/index.html.j2`:

        <h1>{{ app_name }}</h1>
        <p>Server: {{ ansible_hostname }}</p>
        <p>IP: {{ ansible_default_ipv4.address }}</p>
        <p>Environment: {{ app_env | default('development') }}</p>
        <p>Managed by Ansible</p>

Create the `vhost.conf.j2` and `nginx.conf.j2` templates yourself based on what you learned in Task 1.

Now call the role from a playbook `site.yml`:

        ---
        - name: Configure web servers
          hosts: web
          become: true
          roles:
            - role: webserver
              vars:
                app_name: terraweek
                http_port: 80

Run it:

- ansible-playbook site.yml

        PLAY [Configure web servers] 
        
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        
        TASK [webserver : Install Nginx] 
        ok: [worker-amazon]
        
        TASK [webserver : Deploy Nginx config] 
        changed: [worker-amazon]
        
        TASK [webserver : Deploy vhost config] 
        changed: [worker-amazon]
        
        TASK [webserver : Create web root] 
        changed: [worker-amazon]
        
        TASK [webserver : Deploy index page] 
        
        Use `ansible_facts["fact_name"]` (no `ansible_` prefix) instead.
        
        changed: [worker-amazon]
        
        TASK [webserver : Start and enable Nginx] 
        ok: [worker-amazon]
        
        RUNNING HANDLER [webserver : Restart Nginx] 
        changed: [worker-amazon]
        
        PLAY RECAP 
        worker-amazon              : ok=8    changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


*Verify*: Curl the web server. Does the custom page load?

- curl http://32.191.25.162

        <h1>terraweek</h1>
        <p>Server: ip-172-31-32-99</p>
        <p>IP: 172.31.32.99</p>
        <p>Environment: development</p>
        <p>Managed by Ansible</p>

---

Task 4: Ansible Galaxy -- Use Community Roles

Ansible Galaxy is a marketplace of pre-built roles.

1) Search for roles:

- ansible-galaxy search nginx --platforms EL

        Found 833 roles matching your search:
        
         Name                                                Description
         ----                                                -----------
         1davidmichael.ansible-role-nginx                    Nginx installation for Linux, FreeBSD and OpenBSD.
         aadl.docker-nginx-alpine                            Ansible role to manage and run the alpine nginx docker container.
         aaronpederson.nginx                                 nginx is an HTTP and reverse proxy server, a mail proxy server, and a generic TCP>
         abtris.nginx-passenger                              Ansible: nginx-passenger role
         acandid.nginx                                       Install Nginx and ssl and Create Vhost in Debian 10 and RHEL/CentOS 7
         acez.nginx                                          Ansible role to setup a nginx container
         adarnimrod.nginx                                    Install Nginx with common minimal configuration
         adfinis-sygroup.nginx                               Install and configure nginx with virtualhosts
         AdrianGPrado.coreos-nginx                           CoreOS Nginx configurable server
         adzumatokaku.nginx_role                             your description
         AerisCloud.nginx                                    Sets up nginx
         afonsog.k8s_nginx_ingress                           Install nginx ingress on k8s
         agios.nginx-unicorn                                 Nginx installation with Unicorn integration
         ajilraju.nginx                                      Demo Nginx webserver simple roles.
         alainvanhoof.alpine_nginx                           Nginx for Alpine Linux
         alecunsolo.nginx                                    Install and configure and nginx instance
         alexandrefimov.nginx_role                           your role description
         alexlapinski.raspbian_nginx                         Setup base nginx
         alikins.nginx                                       Nginx installation for Linux, FreeBSD and OpenBSD.
         alivx.ansible_cis_nginx_hardening                   Nginx CIS
         alonisser.fail2ban_nginx                            Ansible role that nginx specifc jails for fail2ban
         alvistack.kube_ingress_nginx                        Ansible Role for NGINX Ingress Controller on Kubernetes Installation
         alvistack.kubernetes_ingress_nginx                  Ansible Role for NGINX Ingress Controller on Kubernetes Installation
         alvistack.nginx                                     Ansible Role for Nginx Installation
         amaabca.nginx                                       Base Nginx Configuration for Ubuntu
         amaudy.ansible_nginx                                your role description
         aminvakil.nginx_initial                             Installs and Configures Nginx on Debian Buster
         andrelohmann.prometheus_nginx_exporter              install nginx-prometheus-exporter
         andyceo.nginx                                       Install nginx web server (nginx-naxsi), manage virtual hosts and settings for them
         ansible.django-gulp-nginx                           Ansible Container Django demo
        :


- ansible-galaxy search mysql

        Found 694 roles matching your search:
        
         Name                                                       Description
         ----                                                       -----------
         0amalpartida0.ansible_role_mysql57                         install mysql community 5.7
         tenequm.mysql                                              Simply installs MySQL 5.7 on Xenial.
         4linuxdevops.mysql-server                                  Instalacao e Configuracao do servidor MySQL
         4linuxhd.mysql_server                                      Instalacao e Configuracao do servidor MySQL
         5KYDEV0P5.skydevops-mysql                                  Install and configure MySQL Database
         6nsh.mysql_server                                          Install and configure MySQL Community Server 8.0
         abednarik.mysqld-exporter                                  Install and configure mysqld_exporter
         aboveops.ct_mysql                                          Ansible role deploys MySQL container
         acandid.mysql                                              Install MySQL 8 on RedHat/CentOS 8 and Create user and database.
         infOpen.mysql-backup                                       configure mysql-backup with xtrabackup and mysqldump
         infOpen.mysql-server                                       Install mysql-server package
         adarnimrod.mysql                                           Provision a MySQL server
         adelmosilva.mysql_server                                   Instalacao e Configuracao do servidor MySQL
         AdopteUnOps.mysql-docker                                   Ansible role to run a mysql container.
         adshafqat.ansible_role_mysql                               Solution Designer
         akli1512.ansible_role_mysql                                your role description
         albiurs.ansible_role_mysql                                 System & DevOps Engineer
         aleguedes1983.mysql_server                                 Instalacao e Configuracao do servidor MySQL
         alexandresvieira.mysql-server                              Instalacao e Configuracao do servidor MySQL
         alexrmarques.mysql_server                                  Instalacao e Configuracao do servidor MySQL
         alikins.mysql                                              MySQL server for RHEL/CentOS and Debian/Ubuntu.
         alikins.php_mysql                                          PHP MySQL support for Linux.
         alisio.mysql_server                                        Instalacao e Configuracao do servidor MySQL
         almaops.ct_mysql                                           Ansible role deploys MySQL container
         almaops.ct_mysqld_exporter                                 Ansible role creates mysqld-exporter container
         almaops.mysqld                                             Role for deploying MySQL server
         alvarooneto.mysql_server                                   Instalacao e Configuracao do servidor MySQL
         amahendran19.mysql                                         Ansible role to deploy MySQL database server.
         aminvakil.mysql_add_user                                   Adds MySQL User and DB on Debian Buster
         aminvakil.mysql_initial                                    Installs and Configures MariaDB on Debian Buster
        :

2) Install a role from Galaxy:

- ansible-galaxy install geerlingguy.docker

        Starting galaxy role install process
        - downloading role 'docker', owned by geerlingguy
        - downloading role from https://github.com/geerlingguy/ansible-role-docker/archive/8.0.1.tar.gz
        - extracting geerlingguy.docker to /home/ubuntu/.ansible/roles/geerlingguy.docker
        - geerlingguy.docker (8.0.1) was installed successfully

3) Check where it was installed:

- ansible-galaxy list

        # /home/ubuntu/.ansible/roles
        - geerlingguy.docker, 8.0.1
        # /etc/ansible/roles
        [WARNING]: - the configured path /usr/share/ansible/roles does not exist.


4) Use the installed role -- create `docker-setup.yml`:

        ---
        - name: Install Docker using Galaxy role
          hosts: web
          become: true
          roles:
            - geerlingguy.docker

Run it -- Docker gets installed with a single role call.

- ansible-playbook docker-setup.yml

        PLAY [Install Docker using Galaxy role] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Load OS-specific vars.] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : include_tasks] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : include_tasks] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : include_tasks] 
        included: /home/ubuntu/.ansible/roles/geerlingguy.docker/tasks/setup-Debian.yml for worker-ubuntu
        
        TASK [geerlingguy.docker : Ensure apt key is not present in trusted.gpg.d] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Ensure old apt source list is not present in /etc/apt/sources.list.d] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Ensure old versions of Docker are not installed.] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Ensure legacy repo file is not present.] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Ensure dependencies are installed.] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Add or remove Docker repository.] 
        changed: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Ensure handlers are notified immediately to update the apt cache.] 
        
        RUNNING HANDLER [geerlingguy.docker : apt update] 
        changed: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Install Docker packages.] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Install Docker packages (with downgrade option).] 
        changed: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Install docker-compose plugin.] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Install docker-compose-plugin (with downgrade option).] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Ensure /etc/docker/ directory exists.] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Configure Docker daemon options.] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Get Docker service status] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Patch docker.service] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Reload systemd services] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Ensure Docker is started and enabled at boot.] 
        ok: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Ensure handlers are notified now to avoid firewall conflicts.] 
        
        RUNNING HANDLER [geerlingguy.docker : restart docker] 
        changed: [worker-ubuntu]
        
        TASK [geerlingguy.docker : include_tasks] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Get docker group info using getent.] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : Check if there are any users to add to the docker group.] 
        skipping: [worker-ubuntu]
        
        TASK [geerlingguy.docker : include_tasks] 
        skipping: [worker-ubuntu]
        
        PLAY RECAP 
        worker-ubuntu              : ok=14   changed=4    unreachable=0    failed=0    skipped=13   rescued=0    ignored=0

- docker --version

        Docker version 29.10.2, build 57d3ebd

- sudo systemctl status docker

        ● docker.service - Docker Application Container Engine
             Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)
             Active: active (running) since Mon 2026-12-21 13:42:25 IST; 4min 38s ago
         Invocation: e5a88e6bb8454002b949e4af65509ff7
        TriggeredBy: ● docker.socket
               Docs: https://docs.docker.com
           Main PID: 2395 (dockerd)
              Tasks: 9
             Memory: 44.3M (peak: 45.7M)
                CPU: 626ms
             CGroup: /system.slice/docker.service
                     └─2395 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

- sudo docker run hello-world

        Unable to find image 'hello-world:latest' locally
        latest: Pulling from library/hello-world
        4f55086f7dd0: Pull complete
        d5e71e642bf5: Download complete
        Digest: sha256:8c1bdbe92e92a6c632bd8ece95b3547a40c7607df1e44fd91f649a030a4abdd1
        Status: Downloaded newer image for hello-world:latest
        
        Hello from Docker!
        This message shows that your installation appears to be working correctly.

5) Use a requirements file for managing multiple roles. Create `requirements.yml`:

        ---
        roles:
          - name: geerlingguy.docker
            version: "7.4.1"
          - name: geerlingguy.ntp

Install all at once:

- ansible-galaxy install -r requirements.yml

        Starting galaxy role install process
        [WARNING]: - geerlingguy.docker (8.0.1) is already installed - use --force to change version to 7.4.1
        - downloading role 'ntp', owned by geerlingguy
        - downloading role from https://github.com/geerlingguy/ansible-role-ntp/archive/4.0.1.tar.gz
        - extracting geerlingguy.ntp to /home/ubuntu/.ansible/roles/geerlingguy.ntp
        - geerlingguy.ntp (4.0.1) was installed successfully

- ansible-galaxy install -r requirements.yml --force

        Starting galaxy role install process
        - changing role geerlingguy.docker from 8.0.1 to 7.4.1
        - downloading role 'docker', owned by geerlingguy
        - downloading role from https://github.com/geerlingguy/ansible-role-docker/archive/7.4.1.tar.gz
        - extracting geerlingguy.docker to /home/ubuntu/.ansible/roles/geerlingguy.docker
        - geerlingguy.docker (7.4.1) was installed successfully
        - changing role geerlingguy.ntp from 4.0.1 to unspecified
        - downloading role 'ntp', owned by geerlingguy
        - downloading role from https://github.com/geerlingguy/ansible-role-ntp/archive/4.0.1.tar.gz
        - extracting geerlingguy.ntp to /home/ubuntu/.ansible/roles/geerlingguy.ntp
        - geerlingguy.ntp (4.0.1) was installed successfully

*Document*: Why use a `requirements.yml` instead of installing roles manually?

* Reproducibility: anyone, or any CI runner, who clones the repo gets the same roles with one command, with no list of manual installs to remember.
* Version pinning: version: "7.4.1" locks the role to a known-good release. Without a pin, install pulls the latest, and an upstream change can silently break your playbooks. Your own machine shows this: the unpinned install gave you 8.0.1.
* Version control: the file is committed with your code, so dependencies are documented, reviewable in pull requests, and change only by deliberate edits.
* Automation: pipelines like GitHub Actions or Jenkins can run ansible-galaxy install -r requirements.yml as a setup step before the playbook.
* Scales better: one file handles many roles, and it can also reference roles from Git URLs or private sources, as well as collections.

---

Task 5: Ansible Vault -- Encrypt Secrets

Never put passwords, API keys, or tokens in plain text. Ansible Vault encrypts sensitive data.

1) Create an encrypted file:

- ansible-vault create group_vars/db/vault.yml

It will ask for a vault password, then open an editor. Add:

        vault_db_password: SuperSecretP@ssw0rd
        vault_db_root_password: R00tP@ssw0rd123
        vault_api_key: sk-abc123xyz789

Save and exit. Open the file with `cat` -- it is fully encrypted.

- cat group_vars/db/vault.yml

        $ANSIBLE_VAULT;1.1;AES256
        30313934356330396130323162303239386536626164396335326264303466646136656464333964
        3866633932306165613935663439373863653338363166350a396162376335333964356239663561
        62316662656234336661386634633966613032313732373334653536383131393232636637643132
        6537313634326162390a366432353830366130333036636132363665633364663039306366373334
        32393632393364363631663932653434633962623165663335363030346334343839623132313239
        32326236653636613538346136663461646638316262636662356534366361613632663139303461
        38353466346135616531343534613366323330656262356130326166613635343331653565306633
        39316534353439356336653634353965393134316436643739623733656363646431663130653935
        64656262646264393962383438323564353934373932653364633235623735386535

2) Edit an encrypted file:

- ansible-vault edit group_vars/db/vault.yml

        Vault password:

3) View without editing:

- ansible-vault view group_vars/db/vault.yml

        Vault password:
        vault_db_password: SuperSecretP@ssw0rd
        vault_db_root_password: R00tP@ssw0rd12
        vault_api_key: sk-abc123xyz789

4) Encrypt an existing file:

        cat > group_vars/db/secrets.yml <<'EOF'
        ---
        vault_smtp_password: demo-smtp-pass
        EOF

- ansible-vault encrypt group_vars/db/secrets.yml

        New Vault password:
        Confirm New Vault password:
        Encryption successful

To go the other way, use ansible-vault decrypt (permanently plain) or ansible-vault rekey (change the vault password).

5) Use vault variables in a playbook -- create `db-setup.yml`:

        ---
        - name: Configure database
          hosts: db
          become: true
        
          tasks:
            - name: Show DB password (never do this in production)
              debug:
                msg: "DB password is set: {{ vault_db_password | length > 0 }}"

Run with the vault password:

- ansible-playbook db-setup.yml --ask-vault-pass

        Vault password:
        
        PLAY [Configure database] 
        
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        
        TASK [Show DB password (never do this in production)] 
        ok: [worker-amazon] => {
            "msg": "DB password is set: True"
        }
        
        PLAY RECAP 
        worker-amazon              : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

6) Use a password file (better for CI/CD):

- echo "marvins-room" > .vault_pass

- chmod 600 .vault_pass

- echo ".vault_pass" >> .gitignore

- ansible-playbook db-setup.yml --vault-password-file .vault_pass
        
        PLAY [Configure database] 
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        
        TASK [Show DB password (never do this in production)] 
        ok: [worker-amazon] => {
            "msg": "DB password is set: True"
        }
        
        PLAY RECAP 
        worker-amazon              : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


Or set it in `ansible.cfg`:

        [defaults]
        vault_password_file = .vault_pass

*Document*: Why is `--vault-password-file` better than `--ask-vault-pass` for automated pipelines?

* Non-interactive: --ask-vault-pass stops and waits for someone to type. A CI runner has no one there, so the job hangs or fails. A password file is read automatically.
* Automatable and repeatable: the same command runs unattended from cron, Jenkins, or GitHub Actions, with no human in the loop.
* Secret managed by the platform: in CI, the password is stored in a secrets manager (GitHub Actions secrets, Jenkins credentials, AWS Secrets Manager) and written to a temporary file at run time. It is never typed or hard-coded in the repo.
* Scriptable sources: the file can be an executable script that fetches the password from a vault service, so there is no password sitting on disk.
* Fewer human errors: no mistyped passwords and no sharing the password over chat.

---

Task 6: Combine Roles, Templates, and Vault

Write a complete `site.yml` that uses everything you learned today:

        ---
        - name: Configure web servers
          hosts: web
          become: true
          roles:
            - role: webserver
              vars:
                app_name: terraweek
                http_port: 80
        
        - name: Configure app servers with Docker
          hosts: app
          become: true
          roles:
            - geerlingguy.docker
        
        - name: Configure database servers
          hosts: db
          become: true
          tasks:
            - name: Create DB config with secrets
              template:
                src: templates/db-config.j2
                dest: /etc/db-config.env
                owner: root
                mode: '0600'
              
Create `templates/db-config.j2`:

        # Database Configuration -- Managed by Ansible
        DB_HOST={{ ansible_default_ipv4.address }}
        DB_PORT={{ db_port | default(3306) }}
        DB_PASSWORD={{ vault_db_password }}
        DB_ROOT_PASSWORD={{ vault_db_root_password }}

Run:

- ansible-playbook site.yml --ask-vault-pass

        Vault password:
        
        PLAY [Configure web servers] 
        
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        
        TASK [webserver : Install Nginx] 
        ok: [worker-amazon]
        
        TASK [webserver : Deploy Nginx config] 
        ok: [worker-amazon]
        
        TASK [webserver : Deploy vhost config] 
        ok: [worker-amazon]
        
        TASK [webserver : Create web root] 
        ok: [worker-amazon]
        
        TASK [webserver : Deploy index page] 
        ok: [worker-amazon]
        
        TASK [webserver : Start and enable Nginx] 
        ok: [worker-amazon]
        
        PLAY [Configure app servers with Docker] 
        
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        
        TASK [Install Docker (Amazon Linux package)] 
        ok: [worker-amazon]
        
        TASK [Start and enable Docker] 
        ok: [worker-amazon]
        
        TASK [Let ec2-user run docker without sudo] 
        changed: [worker-amazon]
        
        PLAY [Configure database servers] 
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        
        TASK [Create DB config with secrets] 
        changed: [worker-amazon]
        
        PLAY RECAP 
        worker-amazon              : ok=13   changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Verify: SSH into the db server and check `/etc/db-config.env`. Are the secrets rendered correctly? Is the file permission `600`?

- sudo cat /etc/db-config.env

        # Database Configuration -- Managed by Ansible
        DB_HOST=172.31.32.99
        DB_PORT=3306
        DB_PASSWORD=SuperSecretP@ssw0rd
        DB_ROOT_PASSWORD=R00tP@ssw0rd123

- stat -c '%a %U:%G' /etc/db-config.env

        600 root:root
