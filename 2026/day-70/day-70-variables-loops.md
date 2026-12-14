Task 1: Variables in Playbooks

1) Create `variables-demo.yml`:

        ---
        - name: Variable demo
          hosts: all
          become: true
        
          vars:
            app_name: terraweek-app
            app_port: 8080
            app_dir: "/opt/{{ app_name }}"
            packages:
              - git
              - curl
              - wget
        
          tasks:
            - name: Print app details
              debug:
                msg: "Deploying {{ app_name }} on port {{ app_port }} to {{ app_dir }}"
        
            - name: Create application directory
              file:
                path: "{{ app_dir }}"
                state: directory
                mode: '0755'
        
            - name: Install required packages
              yum:
                name: "{{ packages }}"
                state: present

Run it and verify the variables resolve correctly.

- ansible-playbook variables-demo.yml

        PLAY [Variable demo] 
        
        TASK [Gathering Facts] 
        ok: [worker-redhat]
        
        TASK [Print app details] 
        ok: [worker-redhat] => {
            "msg": "Deploying terraweek-app on port 8080 to /opt/terraweek-app"
        }
        
        TASK [Create application directory] 
        changed: [worker-redhat]
        
        TASK [Install required packages] 
        changed: [worker-redhat]
        
        PLAY RECAP 
        worker-redhat              : ok=4    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Now, override a variable from the command line:

- ansible-playbook variables-demo.yml -e "app_name=my-custom-app app_port=9090"

        PLAY [Variable demo] 
        
        TASK [Gathering Facts] 
        
        TASK [Print app details] 
        ok: [worker-redhat] => {
            "msg": "Deploying my-custom-app on port 9090 to /opt/my-custom-app"
        }
        
        TASK [Create application directory] 
        changed: [worker-redhat]
        
        TASK [Install required packages] 
        
        PLAY RECAP 
        worker-redhat              : ok=4    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


Verify: Does the CLI variable override the playbook variable?

        Yes, the CLI variable overrides the playbook variable. -e (extra vars) sits at the very top of Ansible's variable precedence, so it beats anything defined in vars:, inventory, group_vars, or host_vars.

---

Task 2: group_vars and host_vars

Variables should not live inside playbooks. Move them to dedicated files.

Create this structure:

        ansible-practice/
          inventory.ini
          ansible.cfg
          group_vars/
            all.yml
            web.yml
            db.yml
          host_vars/
            web-server.yml
          playbooks/
            site.yml

`group_vars/all.yml` -- applies to every host:

        ---
        ntp_server: pool.ntp.org
        app_env: development
        common_packages:
          - vim
          - htop
          - tree

`group_vars/web.yml` -- applies only to the web group:

        ---
        http_port: 80
        max_connections: 1000
        web_packages:
          - nginx

`group_vars/db.yml` -- applies only to the db group:

        ---
        db_port: 3306
        db_packages:
          - mysql-server

`host_vars/worker-amazon.yml` -- applies only to this specific host:

        ---
        max_connections: 2000
        custom_message: "This is the primary web server"

Write a playbook `site.yml` that uses these variables:

        ---
        - name: Apply common config
          hosts: all
          become: true
          tasks:
            - name: Install common packages
              yum:
                name: "{{ common_packages }}"
                state: present
            - name: Show environment
              debug:
                msg: "Environment: {{ app_env }}"
        
        - name: Configure web servers
          hosts: web
          become: true
          tasks:
            - name: Show web config
              debug:
                msg: "HTTP port: {{ http_port }}, Max connections: {{ max_connections }}"
            - name: Show host-specific message
              debug:
                msg: "{{ custom_message }}"

`ansible.cfg`
        
        [defaults]
        inventory = inventory.ini
        host_key_checking = False
        remote_user = ec2-user
        private_key_file = /home/ubuntu/keys/terra-automate-key

`inventory.ini`

        [web]
        worker-amazon  ansible_host=34.220.114.177 ansible_python_interpreter=/usr/bin/python3.9
        
        [db]
        worker-redhat  ansible_host=44.244.60.84 ansible_python_interpreter=/usr/bin/python3.12

Run it and observe which variables apply to which hosts.

- ansible-playbook playbooks/site.yml

        PLAY [Apply common config] 
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        TASK [Install common packages]
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        TASK [Show environment] 
        ok: [worker-amazon] => {
            "msg": "Environment: development"
        }
        ok: [worker-redhat] => {
            "msg": "Environment: development"
        }
        
        PLAY [Configure web servers]
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        
        TASK [Show web config] 
        ok: [worker-amazon] => {
            "msg": "HTTP port: 80, Max connections: 2000"
        }
        
        TASK [Show host-specific message]
        ok: [worker-amazon] => {
            "msg": "This is the primary web server"
        }
        
        PLAY RECAP 
        worker-amazon              : ok=6    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
        worker-redhat              : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

*Document*: What is the variable precedence? (hint: host_vars > group_vars > playbook vars, and `-e` overrides everything)

        Precedence: correcting the hint
        
        The hint says host_vars > group_vars > playbook vars. The first half is right, but playbook vars: beat both host_vars and group_vars. Inventory variables are low priority by design, so they act as defaults.
        
        Simplified, from lowest to highest:
        
        Role defaults
        group_vars/all
        group_vars/<group>
        host_vars/<host>
        Play vars: / vars_files
        Role vars, block vars, task vars
        set_fact / registered vars
        -e extra vars (always wins)
