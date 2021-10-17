Here is a sample file on how to **copy the website** and **install ngnix** on a server using Ansible. Replace at `repo` the link to your fork.

Continue to a [tutorial for Ansible](https://der-mow.de/ansible/2021/09/22/ansible-guide-overview.html).

**playbook.yml**
```
- name: Installation nginx with overview-page
  hosts: servers
  tasks:
    - name: Install nginx application
      apt:
        name: nginx
      become: true

    - name: Distribute settings for nginx
      copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
      become: true

    - name: Copy website for nginx
      git:
        repo: 'https://github.com/patbec/homeserver-startpage.git'
        dest: /var/www/html
        clone: yes
      become: true

    - name: Activate autostart and start service
      systemd:
        name: nginx
        enabled: true
        state: restarted
        daemon_reload: yes
      become: true
```

**files/nginx.conf**
```
events {}

http {
    server {
        location / {
            include /etc/nginx/mime.types;
            root /var/www/html;
        }
    }
}
```