ANSIBLE - COMMANDS - Cheat Sheet - ETC

ad-hoc command
ansible test-env -a "free -m"
ansible [group name | single host name] -a "adhoc command"


ansible playbook command
ansible-playbook -l test-env yum.yml
ansible-playbook -l [group name | single host name] playbook.yml
