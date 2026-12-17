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

- ansible-galaxy search mysql

2) Install a role from Galaxy:

- ansible-galaxy install geerlingguy.docker

3) Check where it was installed:

- ansible-galaxy list

4) Use the installed role -- create `docker-setup.yml`:

        ---
        - name: Install Docker using Galaxy role
          hosts: app
          become: true
          roles:
            - geerlingguy.docker

Run it -- Docker gets installed with a single role call.

5) Use a requirements file for managing multiple roles. Create `requirements.yml`:

        ---
        roles:
          - name: geerlingguy.docker
            version: "7.4.1"
          - name: geerlingguy.ntp

Install all at once:

- ansible-galaxy install -r requirements.yml

*Document*: Why use a `requirements.yml` instead of installing roles manually?


