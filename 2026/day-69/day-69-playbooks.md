Task 1: Your First Playbook

1) Create `install-nginx.yml`:
   
        ---
        - name: Install and start Nginx on web servers
          hosts: servers
          become: true
        
          vars:
            web_root: "{{ '/var/www/html' if ansible_facts['os_family'] == 'Debian' else '/usr/share/nginx/html' }}"
        
          tasks:
            - name: Install Nginx on RedHat family (RHEL, CentOS, Rocky, Amazon Linux)
              ansible.builtin.dnf:
                name: nginx
                state: present
              when: ansible_facts['os_family'] == "RedHat"
        
            - name: Install Nginx on Debian family (Ubuntu, Debian)
              ansible.builtin.apt:
                name: nginx
                state: present
                update_cache: true
              when: ansible_facts['os_family'] == "Debian"
        
            - name: Start and enable Nginx
              ansible.builtin.service:
                name: nginx
                state: started
                enabled: true
        
            - name: Create a custom index page
              ansible.builtin.copy:
                content: "<h1>Deployed by Ansible - TerraWeek Server</h1>"
                dest: "{{ web_root }}/index.html"

        
(Use `apt` instead of `yum` if your instances run Ubuntu)

Run it:

- ansible-playbook install-nginx.yml

        TASK [Gathering Facts] 
        ok: [worker-amazon]
        ok: [worker-redhat]
        ok: [worker-ubuntu]
        
        TASK [Install Nginx on RedHat family (RHEL, CentOS, Rocky, Amazon Linux)] 
        skipping: [worker-ubuntu]
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        TASK [Install Nginx on Debian family (Ubuntu, Debian)] 
        skipping: [worker-amazon]
        skipping: [worker-redhat]
        ok: [worker-ubuntu]
        
        TASK [Start and enable Nginx] 
        ok: [worker-ubuntu]
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        TASK [Create a custom index page] 
        ok: [worker-ubuntu]
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        PLAY RECAP 
        worker-amazon              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
        worker-redhat              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
        worker-ubuntu              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

Read the output carefully -- every task shows `changed`, `ok`, or `failed`.

Now run it again. Notice that tasks show `ok` instead of `changed`. This is idempotency -- Ansible only makes changes when needed.

Verify: Curl the web server's public IP. Do you see your custom page?

- curl http://54.202.25.78

        <h1>Deployed by Ansible - TerraWeek Server</h1>

- curl http://54.214.190.242

        <h1>Deployed by Ansible - TerraWeek Server</h1>

- curl http://35.91.57.196

        <h1>Deployed by Ansible - TerraWeek Server</h1>

---

Task 2: Understand the Playbook Structure

Open your playbook and annotate each part in your notes:

        ---                                    # YAML document start
        - name: Play name                      # PLAY -- targets a group of hosts
          hosts: servers                       # Which inventory group to run on
          become: true                         # Run tasks as root (sudo)
        
          tasks:                               # List of TASKS in this play
            - name: Task name                  # TASK -- one unit of work
              module_name:                     # MODULE -- what Ansible does
                key: value                     # Module arguments

Answer:

1) What is the difference between a play and a task?

        A play maps a group of hosts to the work done on them. It declares hosts, optional settings like become, vars, and gather_facts, and holds a list of tasks. A task is a single action inside a play: one module call (dnf, copy, service) with its arguments. In your playbook, "Install and start Nginx on web servers" is the play, and each - name: under tasks: is a task.

2) Can you have multiple plays in one playbook?

        Yes. A playbook is a YAML list of plays, run top to bottom.

3) What does `become: true` do at the play level vs the task level?

        become: true makes Ansible escalate privileges (sudo by default) before running a task.
        
        Play level: applies to every task in that play. This is what your playbook uses, which is why package installs and writes to /usr/share/nginx/html work.
        Task level: applies to that one task only, and overrides the play setting. Useful when most tasks run as the SSH user but one needs root

4) What happens if a task fails -- do remaining tasks still run?

        By default, Ansible stops running remaining tasks on that failed host, but other hosts keep going. The failed host is marked failed=1 in the recap, and the playbook exits with a non-zero code at the end.

---

Task 3: Learn the Essential Modules

Practice each of these modules by writing a playbook called `essential-modules.yml` with multiple tasks:

1) `yum`/`apt` -- Install and remove packages:

         - name: Install multiple packages
           yum:
             name:
               - git
               - curl
               - wget
               - tree
             state: present

2) `service` -- Manage services:

         - name: Ensure Nginx is running
           service:
             name: nginx
             state: started
             enabled: true

3) `copy` -- Copy files from control node to managed nodes:

         - name: Copy config file
           copy:
             src: files/app.conf
             dest: /etc/app.conf
             owner: root
             group: root
             mode: '0644'

4) `file` -- Create directories and manage permissions:

         - name: Create application directory
           file:
             path: /opt/myapp
             state: directory
             owner: ec2-user
             mode: '0755'

5) `command` -- Run a command (no shell features):

         - name: Check disk space
           command: df -h
           register: disk_output
         
         - name: Print disk space
           debug:
             var: disk_output.stdout_lines

6) `shell` -- Run a command with shell features (pipes, redirects):

         - name: Count running processes
           shell: ps aux | wc -l
           register: process_count
         
         - name: Show process count
           debug:
             msg: "Total processes: {{ process_count.stdout }}"

7) `lineinfile` -- Add or modify a single line in a file:

         - name: Set timezone in environment
           lineinfile:
             path: /etc/environment
             line: 'TZ=Asia/Kolkata'
             create: true

Create a `files/` directory with a sample `app.conf` file for the copy task. Run the playbook against all servers.

`essential-modules.yml`

         ---
         - name: Practice essential Ansible modules
           hosts: worker-ubuntu
           become: true
         
           tasks:
             # 1. yum / apt: install and remove packages
             - name: Install multiple packages
               apt:                      # use "apt" on Ubuntu/Debian
                 name:
                   - git
                   - curl
                   - wget
                   - tree
                   - nginx
                 state: present
         
             - name: Remove a package
               yum:
                 name: telnet
                 state: absent
         
             # 2. service: manage services
             - name: Ensure Nginx is running
               service:
                 name: nginx
                 state: started
                 enabled: true
         
             # 3. copy: control node -> managed nodes
             - name: Copy config file
               copy:
                 src: files/app.conf
                 dest: /etc/app.conf
                 owner: root
                 group: root
                 mode: '0644'
         
             # 4. file: directories and permissions
             - name: Create application directory
               file:
                 path: /opt/myapp
                 state: directory
                 owner: ubuntu
                 mode: '0755'
         
             # 5. command: no shell features
             - name: Check disk space
               command: df -h
               register: disk_output
               changed_when: false
         
             - name: Print disk space
               debug:
                 var: disk_output.stdout_lines
         
             # 6. shell: pipes, redirects, etc.
             - name: Count running processes
               shell: ps aux | wc -l
               register: process_count
               changed_when: false
         
             - name: Show process count
               debug:
                 msg: "Total processes: {{ process_count.stdout }}"
         
             # 7. lineinfile: add or modify a single line
             - name: Set timezone in environment
               lineinfile:
                 path: /etc/environment
                 line: 'TZ=Asia/Kolkata'
                 create: true

`files/app.conf`

      # Sample application config
      [app]
      name = myapp
      environment = dev
      port = 8080
      log_level = info

*Document*: What is the difference between `command` and `shell`? When should you use each?

|                                  | command                                  | shell                                                   |
|----------------------------------|------------------------------------------|---------------------------------------------------------|
| Runs through a shell (/bin/sh)?  | No, executed directly                    | Yes                                                     |
| Pipes |, redirects >, &&, ;      | Not supported                            | Supported                                               |
| Environment variables like $HOME | Not expanded                             | Expanded                                                |
| Wildcards / globbing (*.log)     | Not expanded                             | Expanded                                                |
| Security                         | Safer, with less risk of shell injection | Riskier, especially with variables from untrusted input |

Example of the difference:

      
      # Works with command: a single program with arguments
      - command: df -h

      # Fails with command: the pipe is passed to ps as a literal argument
      - command: ps aux | wc -l

      # Works with shell: the pipe is interpreted
      - shell: ps aux | wc -l

---

Task 4: Handlers -- Restart Services Only When Needed

Handlers are tasks that run only when triggered by a `notify`. This avoids unnecessary service restarts.

Create `nginx-config.yml`:

      ---
      - name: Configure Nginx with a custom config
        hosts: worker-ubuntu
        become: true
      
        tasks:
          - name: Install Nginx
            apt:
              name: nginx
              state: present
      
          - name: Deploy Nginx config
            copy:
              src: files/nginx.conf
              dest: /etc/nginx/nginx.conf
              owner: root
              mode: '0644'
            notify: Restart Nginx
      
          - name: Deploy custom index page
            copy:
              content: "<h1>Managed by Ansible</h1><p>Server: {{ inventory_hostname }}</p>"
              dest: /usr/share/nginx/html/index.html
      
          - name: Ensure Nginx is running
            service:
              name: nginx
              state: started
              enabled: true
      
        handlers:
          - name: Restart Nginx
            service:
              name: nginx
              state: restarted

Create `files/nginx.conf` with a basic Nginx config.

`files/nginx.conf`

         user www-data;
         worker_processes auto;
         error_log /var/log/nginx/error.log;
         pid /run/nginx.pid;
         
         events {
             worker_connections 1024;
         }
         
         http {
             log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                             '$status $body_bytes_sent "$http_referer" '
                             '"$http_user_agent"';
         
             access_log /var/log/nginx/access.log main;
         
             sendfile            on;
             tcp_nopush          on;
             keepalive_timeout   65;
             types_hash_max_size 4096;
         
             include             /etc/nginx/mime.types;
             default_type        application/octet-stream;
         
             server {
                 listen       80;
                 server_name  _;
                 root         /usr/share/nginx/html;
                 index        index.html;
         
                 location / {
                     try_files $uri $uri/ =404;
                 }
             }
         }

Run the playbook:

* First run: handler triggers because the config file is new

- ansible-playbook nginx-config.yml

         PLAY [Configure Nginx with a custom config] 
         
         TASK [Gathering Facts] 
         ok: [worker-ubuntu]
         
         TASK [Install Nginx] 
         ok: [worker-ubuntu]
         
         TASK [Deploy Nginx config] 
         changed: [worker-ubuntu]
         
         TASK [Deploy custom index page] 
         ok: [worker-ubuntu]
         
         TASK [Ensure Nginx is running] 
         changed: [worker-ubuntu]
         
         RUNNING HANDLER [Restart Nginx] 
         changed: [worker-ubuntu]
         
         PLAY RECAP 
         worker-ubuntu              : ok=6    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


* Second run: handler does NOT trigger because nothing changed

- ansible-playbook nginx-config.yml
         
         PLAY [Configure Nginx with a custom config] 
         
         TASK [Gathering Facts] 
         ok: [worker-ubuntu]
         
         TASK [Install Nginx] 
         ok: [worker-ubuntu]
         
         TASK [Deploy Nginx config] 
         ok: [worker-ubuntu]
         
         TASK [Deploy custom index page] 
         ok: [worker-ubuntu]
         
         TASK [Ensure Nginx is running] 
         ok: [worker-ubuntu]
         
         PLAY RECAP 
         worker-ubuntu              : ok=5    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Verify: Run it twice and compare the output. Does the handler run both times?

No. It runs only on the first run.

* A handler runs only if a task that notifys it reports changed.
* On run 1, /etc/nginx/nginx.conf differs from the managed file, so the copy task reports changed and triggers the handler.
* On run 2, the file is already identical (same content, owner, mode), so copy reports ok and the handler is skipped.

- curl http://54.71.77.198

      <h1>Managed by Ansible</h1><p>Server: worker-ubuntu</p>

---

Task 5: Dry Run, Diff, and Verbosity

Before running playbooks on production, always preview changes first.

1) Dry run (check mode) -- shows what would change without changing anything:

- ansible-playbook install-nginx.yml --check

      PLAY [Install and start Nginx on servers] 
      TASK [Gathering Facts] 
      ok: [worker-amazon]
      ok: [worker-redhat]
      ok: [worker-ubuntu]
      
      TASK [Install Nginx on RedHat family (RHEL, CentOS, Rocky, Amazon Linux)] 
      skipping: [worker-ubuntu]
      ok: [worker-amazon]
      ok: [worker-redhat]
      
      TASK [Install Nginx on Debian family (Ubuntu, Debian)] 
      skipping: [worker-amazon]
      skipping: [worker-redhat]
      ok: [worker-ubuntu]
      
      TASK [Start and enable Nginx] 
      ok: [worker-ubuntu]
      ok: [worker-amazon]
      ok: [worker-redhat]
      
      TASK [Create a custom index page] 
      ok: [worker-ubuntu]
      ok: [worker-amazon]
      ok: [worker-redhat]
      
      PLAY RECAP
      worker-amazon              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
      worker-redhat              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
      worker-ubuntu              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

2) Diff mode -- shows the actual file differences:

- ansible-playbook nginx-config.yml --check --diff
      
      PLAY [Configure Nginx with a custom config] 
      TASK [Gathering Facts] 
      ok: [worker-ubuntu]
      
      TASK [Install Nginx] 
      ok: [worker-ubuntu]
      
      TASK [Deploy Nginx config] 
      ok: [worker-ubuntu]
      
      TASK [Deploy custom index page] 
      ok: [worker-ubuntu]
      
      TASK [Ensure Nginx is running] 
      ok: [worker-ubuntu]
      
      PLAY RECAP 
      worker-ubuntu              : ok=5    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

3) Verbosity -- increase output detail for debugging:

         ansible-playbook install-nginx.yml -v       # verbose
         ansible-playbook install-nginx.yml -vv      # more verbose
         ansible-playbook install-nginx.yml -vvv     # connection debugging

4) Limit to specific hosts:

- ansible-playbook install-nginx.yml --limit servers

      PLAY [Install and start Nginx on web servers] 
      TASK [Gathering Facts] 
      ok: [worker-amazon]
      ok: [worker-ubuntu]
      ok: [worker-redhat]
      
      TASK [Install Nginx on RedHat family (RHEL, CentOS, Rocky, Amazon Linux)] 
      skipping: [worker-ubuntu]
      ok: [worker-amazon]
      ok: [worker-redhat]
      
      TASK [Install Nginx on Debian family (Ubuntu, Debian)] 
      skipping: [worker-amazon]
      skipping: [worker-redhat]
      ok: [worker-ubuntu]
      
      TASK [Start and enable Nginx] 
      ok: [worker-ubuntu]
      ok: [worker-amazon]
      ok: [worker-redhat]
      
      TASK [Create a custom index page] 
      ok: [worker-ubuntu]
      ok: [worker-amazon]
      ok: [worker-redhat]
      
      PLAY RECAP
      worker-amazon              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
      worker-redhat              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
      worker-ubuntu              : ok=4    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

5) List what would be affected without running:

- ansible-playbook install-nginx.yml --list-hosts

      playbook: install-nginx.yml
      
        play #1 (servers): Install and start Nginx on web servers     TAGS: []
          pattern: ['servers']
          hosts (3):
            worker-redhat
            worker-amazon
            worker-ubuntu
      
- ansible-playbook install-nginx.yml --list-tasks

      playbook: install-nginx.yml
      
        play #1 (servers): Install and start Nginx on web servers     TAGS: []
          tasks:
            Install Nginx on RedHat family (RHEL, CentOS, Rocky, Amazon Linux)        TAGS: []
            Install Nginx on Debian family (Ubuntu, Debian)   TAGS: []
            Start and enable Nginx    TAGS: []
            Create a custom index page        TAGS: []


Document: Why is `--check --diff` the most important flag combination for production use?

      --check tells you which tasks would change something. --diff tells you exactly what would change. Together they let you review a change the way you'd review a pull request, before it reaches a live system.

---

Task 6: Multiple Plays in One Playbook

Write `multi-play.yml` with separate plays for each server group:

         ---
         - name: Configure web servers
           hosts: web
           become: true
           tasks:
             - name: Install Nginx
               apt:
                 name: nginx
                 state: present
                 update_cache: true
             - name: Start Nginx
               service:
                 name: nginx
                 state: started
                 enabled: true
         
         - name: Configure app servers
           hosts: app
           become: true
           tasks:
             - name: Install build dependencies
               yum:
                 name:
                   - gcc
                   - make
                 state: present
             - name: Create app directory
               file:
                 path: /opt/app
                 state: directory
                 mode: '0755'
         
         - name: Configure database servers
           hosts: db
           become: true
           tasks:
             - name: Install MySQL client
               yum:
                 name: mysql
                 state: present
             - name: Create data directory
               file:
                 path: /var/lib/appdata
                 state: directory
                 mode: '0700'

Run it:

- ansible-playbook multi-play.yml

         PLAY [Configure web servers] 
         
         TASK [Gathering Facts] 
         ok: [worker-ubuntu]
         
         TASK [Install Nginx] 
         ok: [worker-ubuntu]
         
         TASK [Start Nginx] 
         ok: [worker-ubuntu]
         
         PLAY [Configure app servers] 
         
         TASK [Gathering Facts] 
         ok: [worker-amazon]
         
         TASK [Install build dependencies] 
         changed: [worker-amazon]
         
         TASK [Create app directory] 
         changed: [worker-amazon]
         
         PLAY [Configure database servers] 
         
         TASK [Gathering Facts] 
         ok: [worker-redhat]
         
         TASK [Install MySQL client] 
         changed: [worker-redhat]
         
         TASK [Create data directory] 
         changed: [worker-redhat]
         
         PLAY RECAP 
         worker-amazon              : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
         worker-redhat              : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
         worker-ubuntu              : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
         
Watch the output -- each play targets a different group, and tasks run only on the relevant hosts.

Verify: Is Nginx only installed on web servers? Is MariaDB only on db servers?

| Group | nginx     | mariadb client | /opt/app | /var/lib/appdata |
|-------|-----------|----------------|----------|------------------|
| web   | installed | no             | no       | no               |
| app   | no        | no             | yes      | no               |
| db    | no        | installed      | no       | yes              |


`/etc/ansible/hosts`

         [servers]
         worker-amazon ansible_host=54.203.237.204
         worker-ubuntu ansible_host=54.71.77.198
         worker-redhat ansible_host=44.251.179.132
         worker-amazon ansible_user=ec2-user
         worker-ubuntu ansible_user=ubuntu
         worker-redhat ansible_user=ec2-user
         
         [web]
         worker-ubuntu
         
         [app]
         worker-amazon
         
         [db]
         worker-redhat
         
         [servers:vars]
         ansible_python_interpreter=/usr/bin/python3
         ansible_ssh_private_key_file=/home/ubuntu/keys/terra-automate-key
         ansible_host_key_checking=false
