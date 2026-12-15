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

---

Task 3: Ansible Facts -- Gathering System Information

Ansible automatically collects "facts" about each managed node -- OS, IP, memory, CPU, disks, and hundreds more.

1) See all facts for a host:

        ansible servers -m setup

2) Filter specific facts:

- ansible servers -m setup -a "filter=ansible_os_family"
        
        worker-amazon | SUCCESS => {
            "ansible_facts": {
                "ansible_os_family": "RedHat"
            },
            "changed": false
        }
        worker-redhat | SUCCESS => {
            "ansible_facts": {
                "ansible_os_family": "RedHat"
            },
            "changed": false
        }
        worker-ubuntu | SUCCESS => {
            "ansible_facts": {
                "ansible_os_family": "Debian"
            },
            "changed": false
        }

- ansible servers -m setup -a "filter=ansible_distribution*"

        worker-amazon | SUCCESS => {
            "ansible_facts": {
                "ansible_distribution": "Amazon",
                "ansible_distribution_file_parsed": true,
                "ansible_distribution_file_path": "/etc/os-release",
                "ansible_distribution_file_variety": "Amazon",
                "ansible_distribution_major_version": "2023",
                "ansible_distribution_minor_version": "NA",
                "ansible_distribution_release": "NA",
                "ansible_distribution_version": "2023"
            },
            "changed": false
        }
        worker-redhat | SUCCESS => {
            "ansible_facts": {
                "ansible_distribution": "RedHat",
                "ansible_distribution_file_parsed": true,
                "ansible_distribution_file_path": "/etc/redhat-release",
                "ansible_distribution_file_search_string": "Red Hat",
                "ansible_distribution_file_variety": "RedHat",
                "ansible_distribution_major_version": "10",
                "ansible_distribution_release": "Coughlan",
                "ansible_distribution_version": "10.2"
            },
            "changed": false
        }
        worker-ubuntu | SUCCESS => {
            "ansible_facts": {
                "ansible_distribution": "Ubuntu",
                "ansible_distribution_file_parsed": true,
                "ansible_distribution_file_path": "/etc/os-release",
                "ansible_distribution_file_variety": "Debian",
                "ansible_distribution_major_version": "26",
                "ansible_distribution_release": "resolute",
                "ansible_distribution_version": "26.04"
            },
            "changed": false
        }

- ansible servers -m setup -a "filter=ansible_memtotal_mb"

        worker-amazon | SUCCESS => {
            "ansible_facts": {
                "ansible_memtotal_mb": 913
            },
            "changed": false
        }
        worker-ubuntu | SUCCESS => {
            "ansible_facts": {
                "ansible_memtotal_mb": 908
            },
            "changed": false
        }
        worker-redhat | SUCCESS => {
            "ansible_facts": {
                "ansible_memtotal_mb": 906
            },
            "changed": false
        }

- ansible servers -m setup -a "filter=ansible_default_ipv4"

        worker-amazon | SUCCESS => {
            "ansible_facts": {
                "ansible_default_ipv4": {
                    "address": "172.31.32.99",
                    "alias": "ens5",
                    "broadcast": "",
                    "gateway": "172.31.32.1",
                    "interface": "ens5",
                    "macaddress": "06:ff:ca:1e:e4:45",
                    "mtu": 9001,
                    "netmask": "255.255.240.0",
                    "network": "172.31.32.0",
                    "prefix": "20",
                    "type": "ether"
                }
            },
            "changed": false
        }
        worker-redhat | SUCCESS => {
            "ansible_facts": {
                "ansible_default_ipv4": {
                    "address": "172.31.41.133",
                    "alias": "ens5",
                    "broadcast": "172.31.47.255",
                    "gateway": "172.31.32.1",
                    "interface": "ens5",
                    "macaddress": "06:ff:f7:dc:b4:63",
                    "mtu": 9001,
                    "netmask": "255.255.240.0",
                    "network": "172.31.32.0",
                    "prefix": "20",
                    "type": "ether"
                }
            },
            "changed": false
        }
        worker-ubuntu | SUCCESS => {
            "ansible_facts": {
                "ansible_default_ipv4": {
                    "address": "172.31.45.98",
                    "alias": "ens5",
                    "broadcast": "",
                    "gateway": "172.31.32.1",
                    "interface": "ens5",
                    "macaddress": "06:ff:df:10:2e:e3",
                    "mtu": 9001,
                    "netmask": "255.255.240.0",
                    "network": "172.31.32.0",
                    "prefix": "20",
                    "type": "ether"
                }
            },
            "changed": false
        }

3) Use facts in a playbook -- create `facts-demo.yml`:

        ---
        - name: Facts demo
          hosts: all
          tasks:
            - name: Show OS info
              debug:
                msg: >-
                  Hostname: {{ ansible_facts['hostname'] }},
                  OS: {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }},
                  RAM: {{ ansible_facts['memtotal_mb'] }}MB,
                  IP: {{ ansible_facts['default_ipv4']['address'] }}
        
            - name: Show all network interfaces
              debug:
                var: ansible_facts['interfaces']

Run it and observe the facts printed for each host.

- ansible-playbook facts-demo.yml
        
        PLAY [Facts demo] 
        
        TASK [Gathering Facts]
        ok: [worker-amazon]
        ok: [worker-redhat]
        ok: [worker-ubuntu]
        
        TASK [Show OS info] 
        ok: [worker-amazon] => {
            "msg": "Hostname: ip-172-31-32-99, OS: Amazon 2023, RAM: 913MB, IP: 172.31.32.99"
        }
        ok: [worker-ubuntu] => {
            "msg": "Hostname: ip-172-31-45-98, OS: Ubuntu 26.04, RAM: 908MB, IP: 172.31.45.98"
        }
        ok: [worker-redhat] => {
            "msg": "Hostname: ip-172-31-41-133, OS: RedHat 10.2, RAM: 906MB, IP: 172.31.41.133"
        }
        
        TASK [Show all network interfaces] 
        ok: [worker-amazon] => {
            "ansible_facts['interfaces']": [
                "lo",
                "ens5"
            ]
        }
        ok: [worker-ubuntu] => {
            "ansible_facts['interfaces']": [
                "ens5",
                "lo"
            ]
        }
        ok: [worker-redhat] => {
            "ansible_facts['interfaces']": [
                "ens5",
                "lo"
            ]
        }
        
        PLAY RECAP 
        worker-amazon              : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
        worker-redhat              : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
        worker-ubuntu              : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

*Document*: Name five facts you would use in real playbooks and why.

| Fact                                                                                                                                                                                                                | Why youd use it                                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ansible_os_family	|Pick the right package manager or config path in one playbook. Example: when: ansible_os_family == "Debian" for apt, "RedHat" for dnf. This would have helped with your yum vs apt issue earlier. |                                                                                                                                                                                   
| ansible_distribution / ansible_distribution_version	|Handle differences between distros in the same family, such as Amazon Linux vs RHEL. This is also how youd have skipped htop on worker-redhat.                  |                                                                                                                                                                                   
| ansible_memtotal_mb                                                                                                                                                                                                 | Size memory-dependent settings, like a JVM heap, MySQL innodb_buffer_pool_size, or nginx worker limits. Also lets you guard against installing heavy software on a tiny instance. |
| ansible_default_ipv4.address                                                                                                                                                                                        | Bind services to the right interface, or build config files that reference the nodes own IP (cluster membership, monitoring targets, load balancer backends).                     |
| ansible_processor_vcpus	|Set worker counts, such as worker_processes in nginx or gunicorn workers, scaled to the actual CPU count.                                                                                   |                                                                                                                                                                                   |


---

Task 4: Conditionals with when

Tasks should not always run on every host. Use when to control execution.

Create `conditional-demo.yml`:
        
        ---
        - name: Conditional tasks demo
          hosts: all
          become: true
        
          tasks:
            - name: Install Nginx (only on web servers)
              package:
                name: nginx
                state: present
              when: "'web' in group_names"
        
            - name: Install database (only on db servers)
              package:
                name: mariadb-server
                state: present
              when: "'db' in group_names"
        
            - name: Show warning on low memory hosts
              debug:
                msg: "WARNING: This host has less than 1GB RAM"
              when: ansible_facts['memtotal_mb'] < 1024
        
            - name: Run only on Amazon Linux
              debug:
                msg: "This is an Amazon Linux machine"
              when: ansible_facts['distribution'] == "Amazon"
        
            - name: Run only on Ubuntu
              debug:
                msg: "This is an Ubuntu machine"
              when: ansible_facts['distribution'] == "Ubuntu"
        
            - name: Run only in production
              debug:
                msg: "Production settings applied"
              when: app_env | default('development') == "production"
        
            - name: Multiple conditions (AND)
              debug:
                msg: "Web server with enough memory"
              when:
                - "'web' in group_names"
                - ansible_facts['memtotal_mb'] >= 512
        
            - name: OR condition
              debug:
                msg: "Either web or app server"
              when: "'web' in group_names or 'app' in group_names"

Run it and observe which tasks are skipped on which hosts.

- ansible-playbook conditional-demo.yml
        
        PLAY [Conditional tasks demo] 
        
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        ok: [worker-redhat]
        ok: [worker-ubuntu]
        
        TASK [Install Nginx (only on web servers)] 
        skipping: [worker-amazon]
        skipping: [worker-redhat]
        ok: [worker-ubuntu]
        
        TASK [Install database (only on db servers)] 
        skipping: [worker-amazon]
        skipping: [worker-ubuntu]
        changed: [worker-redhat]
        
        TASK [Show warning on low memory hosts] 
        ok: [worker-amazon] => {
            "msg": "WARNING: This host has less than 1GB RAM"
        }
        ok: [worker-ubuntu] => {
            "msg": "WARNING: This host has less than 1GB RAM"
        }
        ok: [worker-redhat] => {
            "msg": "WARNING: This host has less than 1GB RAM"
        }
        
        TASK [Run only on Amazon Linux] 
        ok: [worker-amazon] => {
            "msg": "This is an Amazon Linux machine"
        }
        skipping: [worker-ubuntu]
        skipping: [worker-redhat]
        
        TASK [Run only on Ubuntu] 
        skipping: [worker-amazon]
        ok: [worker-ubuntu] => {
            "msg": "This is an Ubuntu machine"
        }
        skipping: [worker-redhat]
        
        TASK [Run only in production] 
        skipping: [worker-ubuntu]
        skipping: [worker-redhat]
        skipping: [worker-amazon]
        
        TASK [Multiple conditions (AND)] 
        skipping: [worker-amazon]
        skipping: [worker-redhat]
        ok: [worker-ubuntu] => {
            "msg": "Web server with enough memory"
        }
        
        TASK [OR condition] 
        ok: [worker-amazon] => {
            "msg": "Either web or app server"
        }
        ok: [worker-ubuntu] => {
            "msg": "Either web or app server"
        }
        skipping: [worker-redhat]
        
        PLAY RECAP 
        worker-amazon              : ok=4    changed=0    unreachable=0    failed=0    skipped=5    rescued=0    ignored=0
        worker-redhat              : ok=3    changed=1    unreachable=0    failed=0    skipped=6    rescued=0    ignored=0
        worker-ubuntu              : ok=6    changed=0    unreachable=0    failed=0    skipped=3    rescued=0    ignored=0

*Verify* : Are tasks correctly skipping on hosts that don't match the condition?

        Yes, every skip in that run was correct. Checking each task against the group and OS mapping (web = Ubuntu, db = RedHat, app = Amazon)

---

Task 5: Loops

Create `loops-demo.yml`:

        ---
        - name: Loops demo
          hosts: db
          become: true
        
          vars:
            users:
              - name: deploy
                groups: wheel
              - name: monitor
                groups: wheel
              - name: appuser
                groups: users
        
            directories:
              - /opt/app/logs
              - /opt/app/config
              - /opt/app/data
              - /opt/app/tmp
        
          tasks:
            - name: Create multiple users
              user:
                name: "{{ item.name }}"
                groups: "{{ item.groups }}"
                state: present
              loop: "{{ users }}"
        
            - name: Create multiple directories
              file:
                path: "{{ item }}"
                state: directory
                mode: '0755'
              loop: "{{ directories }}"
        
            - name: Install multiple packages
              yum:
                name: "{{ item }}"
                state: present
              loop:
                - git
                - curl
                - unzip
                - jq
        
            - name: Print each user created
              debug:
                msg: "Created user {{ item.name }} in group {{ item.groups }}"
              loop: "{{ users }}"

Run it and observe the loop output -- each iteration is shown separately.

- ansible-playbook loops-demo.yml

        PLAY [Loops demo] 
        
        TASK [Gathering Facts] 
        ok: [worker-redhat]
        
        TASK [Create multiple users] 
        changed: [worker-redhat] => (item={'name': 'deploy', 'groups': 'wheel'})
        changed: [worker-redhat] => (item={'name': 'monitor', 'groups': 'wheel'})
        changed: [worker-redhat] => (item={'name': 'appuser', 'groups': 'users'})
        
        TASK [Create multiple directories] 
        changed: [worker-redhat] => (item=/opt/app/logs)
        changed: [worker-redhat] => (item=/opt/app/config)
        changed: [worker-redhat] => (item=/opt/app/data)
        changed: [worker-redhat] => (item=/opt/app/tmp)
        
        TASK [Install multiple packages] 
        ok: [worker-redhat] => (item=git)
        ok: [worker-redhat] => (item=curl)
        changed: [worker-redhat] => (item=unzip)
        ok: [worker-redhat] => (item=jq)
        
        TASK [Print each user created] 
        ok: [worker-redhat] => (item={'name': 'deploy', 'groups': 'wheel'}) => {
            "msg": "Created user deploy in group wheel"
        }
        ok: [worker-redhat] => (item={'name': 'monitor', 'groups': 'wheel'}) => {
            "msg": "Created user monitor in group wheel"
        }
        ok: [worker-redhat] => (item={'name': 'appuser', 'groups': 'users'}) => {
            "msg": "Created user appuser in group users"
        }
        
        PLAY RECAP 
        worker-redhat              : ok=5    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

*Document*: What is the difference between `loop` and the older `with_items`? (hint: `loop` is the modern recommended syntax)

|                       | with_items                                                     | loop                                                |
|-----------------------|----------------------------------------------------------------|-----------------------------------------------------|
| Introduced            | Original syntax (Ansible 1.x)                                  | Ansible 2.5                                         |
| Mechanism             | Shorthand for a lookup plugin (with_<lookup>)                  | A single, general keyword                           |
| Lists                 | Automatically flattens nested lists one level                  | Does not flatten; iterates exactly what you give it |
| Other iteration types | Separate keywords: with_dict, with_fileglob, with_nested, etc. | One keyword, combined with filters or query()       |
| Status                | Still works, but discouraged                                   | Recommended for new playbooks                       |


---

Task 6: Register, Debug, and Combine Everything

Build a real-world playbook `server-report.yml` that combines variables, facts, conditionals, and register:

        ---
        - name: Server Health Report
          hosts: all
          vars:
            disk_threshold: 90
        
          tasks:
            - name: Check disk space
              command: df -hP /
              register: disk_result
              changed_when: false
        
            - name: Check memory
              command: free -m
              register: memory_result
              changed_when: false
        
            - name: Count running services
              shell: systemctl list-units --type=service --state=running --no-legend | wc -l
              register: services_result
              changed_when: false
        
            - name: Work out disk usage percentage
              set_fact:
                disk_used_pct: "{{ disk_result.stdout_lines[1].split()[4] | replace('%', '') | int }}"
        
            - name: Generate report
              debug:
                msg:
                  - "========== {{ inventory_hostname }} =========="
                  - "OS: {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}"
                  - "IP: {{ ansible_facts['default_ipv4']['address'] }}"
                  - "RAM: {{ ansible_facts['memtotal_mb'] }}MB"
                  - "Disk: {{ disk_result.stdout_lines[1] }}"
                  - "Running services: {{ services_result.stdout }}"
        
            - name: Flag if disk is critically low
              debug:
                msg: "ALERT: Disk at {{ disk_used_pct }}% on {{ inventory_hostname }}"
              when: disk_used_pct | int >= disk_threshold | int
        
            - name: Save report to file
              copy:
                content: |
                  Server: {{ inventory_hostname }}
                  OS: {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}
                  IP: {{ ansible_facts['default_ipv4']['address'] }}
                  RAM: {{ ansible_facts['memtotal_mb'] }}MB
                  Disk: {{ disk_result.stdout }}
                  Memory: {{ memory_result.stdout }}
                  Running services: {{ services_result.stdout }}
                  Checked at: {{ ansible_facts['date_time']['iso8601'] }}
                dest: "/tmp/server-report-{{ inventory_hostname }}.txt"
                mode: '0644'
              become: true

Run it and verify the report file is created on each server.

- ansible-playbook server-report.yml

        PLAY [Server Health Report] 
        
        TASK [Gathering Facts] 
        ok: [worker-amazon]
        ok: [worker-redhat]
        ok: [worker-ubuntu]
        
        TASK [Check disk space] ok: [worker-ubuntu]
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        TASK [Check memory] 
        ok: [worker-ubuntu]
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        TASK [Count running services] 
        ok: [worker-ubuntu]
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        TASK [Work out disk usage percentage] 
        ok: [worker-ubuntu]
        ok: [worker-amazon]
        ok: [worker-redhat]
        
        TASK [Generate report] 
        ok: [worker-amazon] => {
            "msg": [
                "========== worker-amazon ==========",
                "OS: Amazon 2023",
                "IP: 172.31.32.99",
                "RAM: 913MB",
                "Disk: /dev/nvme0n1p1   10G  1.9G  8.1G  19% /",
                "Running services: 21"
            ]
        }
        ok: [worker-ubuntu] => {
            "msg": [
                "========== worker-ubuntu ==========",
                "OS: Ubuntu 26.04",
                "IP: 172.31.45.98",
                "RAM: 908MB",
                "Disk: /dev/root       8.6G  2.7G  5.9G  32% /",
                "Running services: 25"
            ]
        }
        ok: [worker-redhat] => {
            "msg": [
                "========== worker-redhat ==========",
                "OS: RedHat 10.2",
                "IP: 172.31.41.133",
                "RAM: 906MB",
                "Disk: /dev/nvme0n1p3  9.8G  2.4G  7.5G  24% /",
                "Running services: 21"
            ]
        }
        
        TASK [Flag if disk is critically low] 
        skipping: [worker-ubuntu]
        skipping: [worker-amazon]
        skipping: [worker-redhat]
        
        TASK [Save report to file] 
        changed: [worker-ubuntu]
        changed: [worker-amazon]
        changed: [worker-redhat]
        
        PLAY RECAP 
        worker-amazon              : ok=7    changed=1    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
        worker-redhat              : ok=7    changed=1    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
        worker-ubuntu              : ok=7    changed=1    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

*Verify*: SSH into a server and read `/tmp/server-report-*.txt`. Does it contain accurate information?

- ssh -i "terra-automate-key" ubuntu@ec2-35-88-232-96.us-west-2.compute.amazonaws.com

- cat /tmp/server-report-*.txt

        Server: worker-ubuntu
        OS: Ubuntu 26.04
        IP: 172.31.45.98
        RAM: 908MB
        Disk: Filesystem      Size  Used Avail Use% Mounted on
        /dev/root       8.6G  2.7G  5.9G  32% /
        Memory:                total        used        free      shared  buff/cache   available
        Mem:             908         320         312           2         384         587
        Swap:              0           0           0
        Running services: 25
        Checked at: 2026-12-15T22:24:04Z
