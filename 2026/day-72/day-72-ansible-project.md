Task 1: Plan the Project Structure

1) Create the complete project layout:

        ansible-docker-project/
          ansible.cfg
          inventory.ini
          site.yml                          # Master playbook
          group_vars/
            all.yml                         # Common variables
            web/
              vars.yml                      # Nginx variables
              vault.yml                     # Encrypted Docker Hub credentials
          roles/
            common/                         # Shared setup for all servers
              tasks/main.yml
            docker/                         # Docker installation and container management
              tasks/main.yml
              templates/
                docker-compose.yml.j2
              handlers/main.yml
              defaults/main.yml
            nginx/                          # Nginx reverse proxy
              tasks/main.yml
              templates/
                nginx.conf.j2
                app-proxy.conf.j2
              handlers/main.yml
              defaults/main.yml

Generate the role skeletons:

- mkdir -p ansible-docker-project/roles

- cd ansible-docker-project

- ansible-galaxy init roles/common

        - Role roles/common was created successfully

- ansible-galaxy init roles/docker

        - Role roles/docker was created successfully

- ansible-galaxy init roles/nginx

        - Role roles/nginx was created successfully

Set up your `ansible.cfg` and `inventory.ini` using what you built on Day 68.

`ansible.cfg`

        [defaults]
        inventory = inventory.ini
        roles_path = roles
        remote_user = ubuntu
        private_key_file = /home/ubuntu/keys/terra-automate-key
        host_key_checking = False   # lab use only
        interpreter_python = auto_silent
        vault_password_file = .vault_pass
        
        [privilege_escalation]
        become = True
        become_method = sudo
        
        [ssh_connection]
        pipelining = True

`inventory.ini`

        [web]
        worker-ubuntu ansible_host=35.91.252.48

---

Task 2: Build the Common Role

The `common` role runs on every server -- baseline packages and setup.

`roles/common/tasks/main.yml`:

        ---
        - name: Update package cache
          apt:
            update_cache: true
          tags: common
        
        - name: Install common packages
          apt:
            name: "{{ common_packages }}"
            state: present
          tags: common
        
        - name: Set hostname
          hostname:
            name: "{{ inventory_hostname }}"
          tags: common
        
        - name: Set timezone
          timezone:
            name: "{{ timezone }}"
          tags: common
        
        - name: Create deploy user
          user:
            name: deploy
            groups: sudo
            shell: /bin/bash
            state: present
            append: true
          tags: common

(Use apt instead of yum if your instances run Ubuntu)

`group_vars/all.yml`:

        ---
        timezone: Asia/Kolkata
        project_name: devops-app
        app_env: development
        common_packages:
          - vim
          - curl
          - wget
          - git
          - htop
          - tree
          - jq
          - unzip

---

Task 3: Build the Docker Role

This role installs Docker, starts the service, pulls images, and runs containers.

`roles/docker/defaults/main.yml`:

        ---
        docker_app_image: nginx
        docker_app_tag: latest
        docker_app_name: myapp
        docker_app_port: 8080
        docker_container_port: 80

`roles/docker/tasks/main.yml`: Write tasks that:

1) Install Docker dependencies (`yum-utils`, `device-mapper-persistent-data`, `lvm2`)

2) Add the Docker CE repository

3) Install Docker CE

4) Start and enable the Docker service

5) Add the `deploy` user to the `docker` group

6) Install Docker Compose (via pip or direct download)

7) Log in to Docker Hub using vault-encrypted credentials:

        - name: Log in to Docker Hub
          community.docker.docker_login:
            username: "{{ vault_docker_username }}"
            password: "{{ vault_docker_password }}"
          become_user: deploy
          when: vault_docker_username is defined

8) Pull the application image:

        - name: Pull application image
          community.docker.docker_image:
            name: "{{ docker_app_image }}"
            tag: "{{ docker_app_tag }}"
            source: pull

9) Run the container:

        - name: Run application container
          community.docker.docker_container:
            name: "{{ docker_app_name }}"
            image: "{{ docker_app_image }}:{{ docker_app_tag }}"
            state: started
            restart_policy: always
            ports:
              - "{{ docker_app_port }}:{{ docker_container_port }}"

10) Verify the container is running:

        - name: Wait for container to be healthy
          uri:
            url: "http://localhost:{{ docker_app_port }}"
            status_code: 200
          retries: 5
          delay: 3
          register: health_check
          until: health_check.status == 200

`roles/docker/tasks/main.yml`

        ---
        - name: Install and run Docker
          tags: docker
          block:
            - name: Install Docker dependencies
              apt:
                name: [ca-certificates, curl, acl, python3-requests]
                state: present
                update_cache: true
        
            - name: Create keyring directory
              file:
                path: /etc/apt/keyrings
                state: directory
                mode: "0755"
        
            - name: Add Docker GPG key
              get_url:
                url: https://download.docker.com/linux/ubuntu/gpg
                dest: /etc/apt/keyrings/docker.asc
                mode: "0644"
        
            - name: Add Docker CE repository
              apt_repository:
                repo: >-
                  deb [arch={{ 'arm64' if ansible_facts['architecture'] == 'aarch64' else 'amd64' }}
                  signed-by=/etc/apt/keyrings/docker.asc]
                  https://download.docker.com/linux/ubuntu
                  {{ ansible_facts['distribution_release'] }} stable
                state: present
        
            - name: Install Docker CE and Compose
              apt:
                name:
                  - docker-ce
                  - docker-ce-cli
                  - containerd.io
                  - docker-compose-plugin
                state: present
                update_cache: true
              notify: Restart Docker
        
            - name: Start and enable Docker
              service:
                name: docker
                state: started
                enabled: true
        
            - name: Add deploy user to docker group
              user:
                name: deploy
                groups: docker
                append: true
        
            - name: Log in to Docker Hub
              community.docker.docker_login:
                username: "{{ vault_docker_username }}"
                password: "{{ vault_docker_password }}"
              become_user: deploy
              when: vault_docker_username is defined
        
            - name: Pull application image
              community.docker.docker_image:
                name: "{{ docker_app_image }}"
                tag: "{{ docker_app_tag }}"
                source: pull
              become_user: deploy
        
            - name: Run application container
              community.docker.docker_container:
                name: "{{ docker_app_name }}"
                image: "{{ docker_app_image }}:{{ docker_app_tag }}"
                state: started
                restart_policy: always
                ports:
                  - "{{ docker_app_port }}:{{ docker_container_port }}"
        
            - name: Wait for container to be healthy
              uri:
                url: "http://localhost:{{ docker_app_port }}"
                status_code: 200
              register: health_check
              until: health_check.status == 200
              retries: 5
              delay: 3

Tag all tasks with `docker`.

`roles/docker/handlers/main.yml`:

        ---
        - name: Restart Docker
          service:
            name: docker
            state: restarted

Install the required Ansible collection (needed for `community.docker` modules):

- ansible-galaxy collection install community.docker

---

Task 4: Build the Nginx Role

This role installs Nginx and configures it as a reverse proxy to the Docker container.

`roles/nginx/defaults/main.yml`:

        ---
        nginx_http_port: 80
        nginx_upstream_port: 8080
        nginx_server_name: "_"

`roles/nginx/tasks/main.yml`: Write tasks that:

1) Install Nginx

2) Remove the default Nginx site config

3) Deploy the main Nginx config from a template

4) Deploy the reverse proxy config from a template

5) Test Nginx config before reloading:

        - name: Test Nginx configuration
          command: nginx -t
          changed_when: false

6) Start and enable Nginx

7) Use a handler to reload Nginx when any config changes

`roles/nginx/tasks/main.yml`

        ---
        - name: Configure Nginx reverse proxy
          tags: nginx
          block:
            - name: Install Nginx
              apt:
                name: nginx
                state: present
                update_cache: true
        
            - name: Remove default Nginx site
              file:
                path: /etc/nginx/sites-enabled/default
                state: absent
              notify: Reload Nginx
        
            - name: Deploy main Nginx config
              template:
                src: nginx.conf.j2
                dest: /etc/nginx/nginx.conf
                mode: "0644"
              notify: Reload Nginx
        
            - name: Deploy reverse proxy config
              template:
                src: app-proxy.conf.j2
                dest: /etc/nginx/conf.d/app-proxy.conf
                mode: "0644"
              notify: Reload Nginx
        
            - name: Test Nginx configuration
              command: nginx -t
              changed_when: false
        
            - name: Start and enable Nginx
              service:
                name: nginx
                state: started
                enabled: true

Tag all tasks with `nginx`.

`roles/nginx/templates/app-proxy.conf.j2`:

        # Reverse Proxy to Docker Container -- Managed by Ansible
        upstream docker_app {
            server 127.0.0.1:{{ nginx_upstream_port }};
        }
        
        server {
            listen {{ nginx_http_port }};
            server_name {{ nginx_server_name }};
        
            location / {
                proxy_pass http://docker_app;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
            }
        
            location /health {
                access_log off;
                default_type text/plain;
                return 200 'OK';
            }
        
        {% if app_env == 'production' %}
            access_log /var/log/nginx/{{ project_name }}_access.log;
            error_log /var/log/nginx/{{ project_name }}_error.log;
        {% else %}
            access_log /var/log/nginx/{{ project_name }}_access.log;
            error_log /var/log/nginx/{{ project_name }}_error.log debug;
        {% endif %}
        }

`roles/nginx/templates/nginx.conf.j2`

        # Managed by Ansible
        user www-data;
        worker_processes auto;
        pid /run/nginx.pid;
        include /etc/nginx/modules-enabled/*.conf;
        
        events {
            worker_connections 1024;
        }
        
        http {
            include /etc/nginx/mime.types;
            default_type application/octet-stream;
        
            sendfile on;
            keepalive_timeout 65;
            server_tokens off;
        
            access_log /var/log/nginx/access.log;
            error_log /var/log/nginx/error.log;
        
            include /etc/nginx/conf.d/*.conf;
        }

`roles/nginx/handlers/main.yml`:

        ---
        - name: Reload Nginx
          service:
            name: nginx
            state: reloaded
        
        - name: Restart Nginx
          service:
            name: nginx
            state: restarted

---

Task 5: Encrypt Docker Hub Credentials with Vault

1) Create the vault file:

- ansible-vault create group_vars/web/vault.yml

Add:

        vault_docker_username: your-dockerhub-username
        vault_docker_password: your-dockerhub-token

2) Create a vault password file for convenience:

- echo "YourVaultPassword" > .vault_pass

- chmod 600 .vault_pass

- echo ".vault_pass" >> .gitignore

3) Reference it in `ansible.cfg`:

        [defaults]
        inventory = inventory.ini
        host_key_checking = False
        vault_password_file = .vault_pass

---

Task 6: Write the Master Playbook and Deploy

`site.yml`:

        ---
        - name: Apply common configuration
          hosts: all
          become: true
          roles:
            - common
          tags: common
        
        - name: Install Docker and run containers
          hosts: web
          become: true
          roles:
            - docker
          tags: docker
        
        - name: Configure Nginx reverse proxy
          hosts: web
          become: true
          roles:
            - nginx
          tags: nginx

Deploy the full stack:

# Dry run first -- always
- ansible-playbook site.yml --check --diff

        PLAY [Apply common configuration] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [common : Update package cache] 
        changed: [worker-ubuntu]
        
        TASK [common : Install common packages] 
        ok: [worker-ubuntu]
        
        TASK [common : Set hostname] 
        ok: [worker-ubuntu]
        
        TASK [common : Set timezone] 
        ok: [worker-ubuntu]
        
        TASK [common : Create deploy user] 
        ok: [worker-ubuntu]
        
        PLAY [Install Docker and run containers] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [docker : Install Docker dependencies] 
        Solving dependencies...
        The following NEW packages will be installed:
          acl
        0 upgraded, 1 newly installed, 0 to remove and 78 not upgraded.
        changed: [worker-ubuntu]
        
        TASK [docker : Create keyring directory] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker GPG key] 
        changed: [worker-ubuntu]
        
        TASK [docker : Add Docker CE repository] *
        --- before: /dev/null
        +++ after: /etc/apt/sources.list.d/download_docker_com_linux_ubuntu.list
        @@ -0,0 +1 @@
        +deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu resolute stable
        
        changed: [worker-ubuntu]
        
        TASK [docker : Install Docker CE and Compose] 
        ok: [worker-ubuntu]
        
        TASK [docker : Start and enable Docker] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add deploy user to docker group] 
        ok: [worker-ubuntu]
        
        TASK [docker : Log in to Docker Hub] 
        changed: [worker-ubuntu]
        
        TASK [docker : Pull application image] 
        changed: [worker-ubuntu]
        
        TASK [docker : Run application container] 
        --- before
        +++ after
        @@ -1,3 +1,3 @@
         {
        -    "exists": false
        +    "exists": true
         }
        
        changed: [worker-ubuntu]
        
        TASK [docker : Wait for container to be healthy] 
        skipping: [worker-ubuntu]
        
        PLAY [Configure Nginx reverse proxy] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Install Nginx] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Remove default Nginx site] 
        --- before
        +++ after
        @@ -1,4 +1,4 @@
         {
             "path": "/etc/nginx/sites-enabled/default",
        -    "state": "link"
        +    "state": "absent"
         }
        
        changed: [worker-ubuntu]
        
        TASK [nginx : Deploy main Nginx config] 
        --- before: /etc/nginx/nginx.conf
        +++ after: /home/ubuntu/.ansible/tmp/ansible-local-33646ipfdjic/tmp_0jltwcs/nginx.conf.j2
        @@ -1,35 +1,23 @@
        +# Managed by Ansible
         user www-data;
         worker_processes auto;
        -error_log /var/log/nginx/error.log;
         pid /run/nginx.pid;
        +include /etc/nginx/modules-enabled/*.conf;
        
         events {
             worker_connections 1024;
         }
        
         http {
        -    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
        -                    '$status $body_bytes_sent "$http_referer" '
        -                    '"$http_user_agent"';
        +    include /etc/nginx/mime.types;
        +    default_type application/octet-stream;
        
        -    access_log /var/log/nginx/access.log main;
        +    sendfile on;
        +    keepalive_timeout 65;
        +    server_tokens off;
        
        -    sendfile            on;
        -    tcp_nopush          on;
        -    keepalive_timeout   65;
        -    types_hash_max_size 4096;
        +    access_log /var/log/nginx/access.log;
        +    error_log /var/log/nginx/error.log;
        
        -    include             /etc/nginx/mime.types;
        -    default_type        application/octet-stream;
        -
        -    server {
        -        listen       80;
        -        server_name  _;
        -        root         /usr/share/nginx/html;
        -        index        index.html;
        -
        -        location / {
        -            try_files $uri $uri/ =404;
        -        }
        -    }
        +    include /etc/nginx/conf.d/*.conf;
         }
        
        changed: [worker-ubuntu]
        
        TASK [nginx : Deploy reverse proxy config] 
        --- before
        +++ after: /home/ubuntu/.ansible/tmp/ansible-local-33646ipfdjic/tmpowq3gdb9/app-proxy.conf.j2
        @@ -0,0 +1,26 @@
        +# Reverse Proxy to Docker Container -- Managed by Ansible
        +upstream docker_app {
        +    server 127.0.0.1:8080;
        +}
        +
        +server {
        +    listen 80;
        +    server_name _;
        +
        +    location / {
        +        proxy_pass http://docker_app;
        +        proxy_set_header Host $host;
        +        proxy_set_header X-Real-IP $remote_addr;
        +        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        +        proxy_set_header X-Forwarded-Proto $scheme;
        +    }
        +
        +    location /health {
        +        access_log off;
        +        default_type text/plain;
        +        return 200 'OK';
        +    }
        +
        +    access_log /var/log/nginx/devops-app_access.log;
        +    error_log /var/log/nginx/devops-app_error.log debug;
        +}
        
        changed: [worker-ubuntu]
        
        TASK [nginx : Test Nginx configuration] 
        skipping: [worker-ubuntu]
        
        TASK [nginx : Start and enable Nginx] 
        ok: [worker-ubuntu]
        
        RUNNING HANDLER [nginx : Reload Nginx] 
        changed: [worker-ubuntu]
        
        PLAY RECAP 
        worker-ubuntu              : ok=24   changed=11   unreachable=0    failed=0    skipped=2    rescued=0    ignored=0


# Full deploy
- ansible-playbook site.yml

        PLAY [Apply common configuration] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [common : Update package cache] 
        changed: [worker-ubuntu]
        
        TASK [common : Install common packages] 
        ok: [worker-ubuntu]
        
        TASK [common : Set hostname] 
        ok: [worker-ubuntu]
        
        TASK [common : Set timezone] 
        ok: [worker-ubuntu]
        
        TASK [common : Create deploy user] 
        ok: [worker-ubuntu]
        
        PLAY [Install Docker and run containers] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [docker : Install Docker dependencies] 
        changed: [worker-ubuntu]
        
        TASK [docker : Create keyring directory] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker GPG key] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker CE repository] 
        changed: [worker-ubuntu]
        
        TASK [docker : Install Docker CE and Compose] 
        ok: [worker-ubuntu]
        
        TASK [docker : Start and enable Docker] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add deploy user to docker group] 
        ok: [worker-ubuntu]
        
        TASK [docker : Log in to Docker Hub] 
        changed: [worker-ubuntu]
        
        TASK [docker : Pull application image] 
        changed: [worker-ubuntu]
        
        TASK [docker : Run application container] 
        changed: [worker-ubuntu]
        
        TASK [docker : Wait for container to be healthy] 
        ok: [worker-ubuntu]
        
        PLAY [Configure Nginx reverse proxy] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Install Nginx] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Remove default Nginx site] 
        changed: [worker-ubuntu]
        
        TASK [nginx : Deploy main Nginx config] 
        changed: [worker-ubuntu]
        
        TASK [nginx : Deploy reverse proxy config] 
        changed: [worker-ubuntu]
        
        TASK [nginx : Test Nginx configuration] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Start and enable Nginx] 
        ok: [worker-ubuntu]
        
        RUNNING HANDLER [nginx : Reload Nginx] 
        changed: [worker-ubuntu]
        
        PLAY RECAP 
        worker-ubuntu              : ok=26   changed=10   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Use tags for selective execution:

# Only set up Docker and containers
- ansible-playbook site.yml --tags docker

        PLAY [Apply common configuration] 
        
        PLAY [Install Docker and run containers] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [docker : Install Docker dependencies] 
        ok: [worker-ubuntu]
        
        TASK [docker : Create keyring directory] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker GPG key] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker CE repository] 
        ok: [worker-ubuntu]
        
        TASK [docker : Install Docker CE and Compose] 
        ok: [worker-ubuntu]
        
        TASK [docker : Start and enable Docker] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add deploy user to docker group] 
        ok: [worker-ubuntu]
        
        TASK [docker : Log in to Docker Hub] 
        ok: [worker-ubuntu]
        
        TASK [docker : Pull application image] 
        ok: [worker-ubuntu]
        
        TASK [docker : Run application container] 
        ok: [worker-ubuntu]
        
        TASK [docker : Wait for container to be healthy] 
        ok: [worker-ubuntu]
        
        PLAY [Configure Nginx reverse proxy] 
        
        PLAY RECAP 
        worker-ubuntu              : ok=12   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

# Only update Nginx config
- ansible-playbook site.yml --tags nginx
        
        PLAY [Apply common configuration] 
        
        PLAY [Install Docker and run containers] 
        
        PLAY [Configure Nginx reverse proxy] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Install Nginx] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Remove default Nginx site] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Deploy main Nginx config] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Deploy reverse proxy config] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Test Nginx configuration] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Start and enable Nginx] 
        ok: [worker-ubuntu]
        
        PLAY RECAP 
        worker-ubuntu              : ok=7    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

# Skip common setup
- ansible-playbook site.yml --skip-tags common

        PLAY [Apply common configuration] 
        
        PLAY [Install Docker and run containers] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [docker : Install Docker dependencies] 
        ok: [worker-ubuntu]
        
        TASK [docker : Create keyring directory] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker GPG key] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker CE repository] 
        ok: [worker-ubuntu]
        
        TASK [docker : Install Docker CE and Compose] 
        ok: [worker-ubuntu]
        
        TASK [docker : Start and enable Docker] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add deploy user to docker group] 
        ok: [worker-ubuntu]
        
        TASK [docker : Log in to Docker Hub] 
        ok: [worker-ubuntu]
        
        TASK [docker : Pull application image] 
        ok: [worker-ubuntu]
        
        TASK [docker : Run application container] 
        ok: [worker-ubuntu]
        
        TASK [docker : Wait for container to be healthy] 
        ok: [worker-ubuntu]
        
        PLAY [Configure Nginx reverse proxy] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Install Nginx] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Remove default Nginx site] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Deploy main Nginx config] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Deploy reverse proxy config] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Test Nginx configuration] 
        ok: [worker-ubuntu]
        
        TASK [nginx : Start and enable Nginx] 
        ok: [worker-ubuntu]
        
        PLAY RECAP 
        worker-ubuntu              : ok=19   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Verify:

1) Curl the server on port 8080 -- does the Docker container respond directly?

-  curl -I http://localhost:8080

        HTTP/1.1 200 OK
        Server: nginx/1.31.11
        Date: Tue, 22 Dec 2026 08:37:55 GMT
        Content-Type: text/html
        Content-Length: 896
        Last-Modified: Wed, 02 Dec 2026 17:52:24 GMT
        Connection: keep-alive
        ETag: "6b105ad8-380"
        Accept-Ranges: bytes

2) Curl the server on port 80 -- does Nginx reverse proxy the request to the container?

- curl -I http://localhost

        HTTP/1.1 200 OK
        Server: nginx
        Date: Tue, 22 Dec 2026 08:38:41 GMT
        Content-Type: text/html
        Content-Length: 896
        Connection: keep-alive
        Last-Modified: Wed, 02 Dec 2026 17:52:24 GMT
        ETag: "6b105ad8-380"
        Accept-Ranges: bytes

- curl http://localhost/health

        OK

3) Check `docker ps` on the server -- is the container running with the correct port mapping?

- sudo docker ps

        CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                  NAMES
        b85be106e539   nginx:latest   "/docker-entrypoint.…"   9 minutes ago   Up 9 minutes   0.0.0.0:8080->80/tcp   myapp

---

Task 7: Bonus -- Deploy a Different App and Re-Run

Change the Docker image to something else. Update `group_vars/all.yml` or pass extra vars:

- ansible-playbook site.yml --tags docker -e "docker_app_image=httpd"

        PLAY [Apply common configuration] 
        
        PLAY [Install Docker and run containers] 
        
        TASK [Gathering Facts] 
        ok: [worker-ubuntu]
        
        TASK [docker : Install Docker dependencies] 
        ok: [worker-ubuntu]
        
        TASK [docker : Create keyring directory] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker GPG key] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add Docker CE repository] 
        ok: [worker-ubuntu]
        
        TASK [docker : Install Docker CE and Compose] 
        ok: [worker-ubuntu]
        
        TASK [docker : Start and enable Docker] 
        ok: [worker-ubuntu]
        
        TASK [docker : Add deploy user to docker group] 
        ok: [worker-ubuntu]
        
        TASK [docker : Log in to Docker Hub] 
        ok: [worker-ubuntu]
        
        TASK [docker : Pull application image] 
        changed: [worker-ubuntu]
        
        TASK [docker : Run application container] 
        changed: [worker-ubuntu]
        
        TASK [docker : Wait for container to be healthy] 
        ok: [worker-ubuntu]

        PLAY [Configure Nginx reverse proxy] 
        
        PLAY RECAP 
        worker-ubuntu              : ok=12   changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


The old container should be replaced with the new one. Nginx still proxies traffic -- no config change needed.

Now run the full playbook one more time:

- ansible-playbook site.yml

The output should show mostly `ok` with zero or minimal `changed`. This proves your entire setup is idempotent.

Reflect and document:

1) How many total tasks ran?

        worker-ubuntu              : ok=25   changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

2) Map each Ansible concept to the day you learned it:

| Day | Concept Used                          |
|-----|---------------------------------------|
| 68  | Inventory, ad-hoc commands, SSH setup |
| 69  | Playbooks, modules, handlers          |
| 70  | Variables, facts, conditionals, loops |
| 71  | Roles, templates, Galaxy, Vault       |
| 72  | Everything combined in one project    |

3) What would you add for production? (SSL with certbot, monitoring, log rotation, multi-container Compose)

* HTTPS with Certbot and auto-renewal
* Pinned image tags instead of latest
* Binding the container to 127.0.0.1:8080, so only Nginx can reach it
* Log rotation for Docker logs, plus monitoring with Prometheus and Grafana
* Multi-container Docker Compose using your docker-compose.yml.j2
* CI/CD with GitHub Actions, and SSH host key checking turned on

4) Clean up your EC2 instances when done. If you used Terraform: `terraform destroy`. If manual: terminate from the console.
