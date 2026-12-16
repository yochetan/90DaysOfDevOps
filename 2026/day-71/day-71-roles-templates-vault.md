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
