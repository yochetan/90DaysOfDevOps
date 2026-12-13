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

Now, override a variable from the command line:

- ansible-playbook variables-demo.yml -e "app_name=my-custom-app app_port=9090"

Verify: Does the CLI variable override the playbook variable?
