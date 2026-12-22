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
