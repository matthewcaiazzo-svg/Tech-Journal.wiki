I secured ssh from root logon by setting "PermitRootLogin" to no in /etc/ssh/sshd_config.d

/var/log/btmp is a binary file that only records failed login attempts from everywhere (SSH, local console, etc.).
journalctl -u sshd is a text log that records every event (successes, failures, and errors) specifically for the SSH service.