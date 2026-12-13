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

*Document*: What is the difference between `command` and `shell`? When should you use each?

|                                  | command                                  | shell                                                   |
|----------------------------------|------------------------------------------|---------------------------------------------------------|
| Runs through a shell (/bin/sh)?  | No, executed directly                    | Yes                                                     |
| Pipes |, redirects >, &&, ;      | Not supported                            | Supported                                               |
| Environment variables like $HOME | Not expanded                             | Expanded                                                |
| Wildcards / globbing (*.log)     | Not expanded                             | Expanded                                                |
| Security                         | Safer, with less risk of shell injection | Riskier, especially with variables from untrusted input |
