Welcome to the ansible_note wiki!

**ansible.cfg**

```
[defaults]
inventory=inventory
callback_whitelist=timer
show_custom_stats=yes
stdout_callback = debug
retry_files_enabled = False
validate_certs=False
```