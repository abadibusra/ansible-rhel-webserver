# ansible-rhel-webserver

A simple, single-playbook Ansible project that installs and hardens an Apache (`httpd`) web server on RHEL/CentOS/Rocky/Alma — written as a practical example of core RHCE-level automation tasks.

## What it does

Running the playbook against a host will:

1. Install `httpd` and `mod_ssl`
2. Enable and start the `httpd` service
3. Install and enable `firewalld`, then open the `http` and `https` services
4. Confirm SELinux is in `enforcing` mode
5. Set the correct SELinux file context (`httpd_sys_content_t`) on the document root
6. Deploy a templated `index.html` showing the hostname, OS version, and deploy date
7. Verify the server responds locally and print a snippet of the response

It's intentionally a single flat playbook rather than a roles/ layout — easy to read top to bottom, good for demonstrating core module usage (package, service, firewalld, selinux, template, handlers) without extra structure to navigate.

## Requirements

- Target hosts: RHEL 8/9, CentOS Stream, Rocky Linux, or AlmaLinux
- Control node: Ansible 2.14+ (`pip install ansible`)
- Collections:
  ```bash
  ansible-galaxy collection install ansible.posix community.general
  ```
- SSH access to target hosts with a sudo-capable user

## Usage

1. Edit `inventory.ini` with your actual host(s).
2. Confirm connectivity:
   ```bash
   ansible -i inventory.ini webservers -m ping
   ```
3. Dry run first (always a good habit):
   ```bash
   ansible-playbook -i inventory.ini playbook.yml --check --diff
   ```
4. Apply for real:
   ```bash
   ansible-playbook -i inventory.ini playbook.yml
   ```
5. Confirm in a browser or with curl:
   ```bash
   curl http://<your-host>
   ```

## Project layout

```
.
├── ansible.cfg          # sane defaults (inventory path, become, etc.)
├── inventory.ini        # example inventory — replace with real hosts
├── playbook.yml          # the one playbook that does everything
└── templates/
    └── index.html.j2     # templated landing page
```

## Notes

- `httpd_can_network_connect` is set to `false` since this server only serves local static content and doesn't need to make outbound network calls. Flip it to `true` if you add a reverse-proxy or backend call later.
- The playbook is idempotent — running it twice produces no changes the second time (verify this yourself with `--check` after a successful run, a good thing to be able to demonstrate for RHCE-style tasks).

## License

MIT
