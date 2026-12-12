Task 1: Your First Playbook

1) Create `install-nginx.yml`:

        ---
        - name: Install and start Nginx on web servers
          hosts: web
          become: true
        
          tasks:
            - name: Install Nginx
              yum:
                name: nginx
                state: present
        
            - name: Start and enable Nginx
              service:
                name: nginx
                state: started
                enabled: true
        
            - name: Create a custom index page
              copy:
                content: "<h1>Deployed by Ansible - TerraWeek Server</h1>"
                dest: /usr/share/nginx/html/index.html

(Use `apt` instead of `yum` if your instances run Ubuntu)

Run it:

ansible-playbook install-nginx.yml

Read the output carefully -- every task shows `changed`, `ok`, or `failed`.

Now run it again. Notice that tasks show `ok` instead of `changed`. This is idempotency -- Ansible only makes changes when needed.

Verify: Curl the web server's public IP. Do you see your custom page?
