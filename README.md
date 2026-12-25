
# Ansible Update

Ansible para update do SO (Rocky Linux) das máquinas do ambiente virtual via Hyper-V.

## Dependências

```
ansible
ssh-pass
python 3.8 ou superior
```
## Execução do Ansible

Update das máquinas, usando como exemplo os hosts com env nginx-hosts
```bash
  ansible-playbook -i inventory/hosts update.yml -u ${USER} -k -K -e "env=nginx"
```

Limpeza do cache do yum/dnf usando como exemplo os hosts com env nginx-hosts
```bash
  ansible-playbook -i inventory/hosts clean.yml -u ${USER} -k -K -e "env=nginx"
```

Reboot das máquinas, usando como exemplo os hosts com env nginx-hosts
```bash
  ansible-playbook -i inventory/hosts reboot-shutdown.yml -u ${USER} -k -K -e "env=nginx action=reboot"
```

Shutdown das máquinas, usando como exemplo os hosts com env nginx-hosts
```bash
  ansible-playbook -i inventory/hosts reboot-shutdown.yml -u ${USER} -k -K -e "env=nginx action=shutdown"
```

## Etiquetas


[![GPLv3 License](https://img.shields.io/badge/License-GPL%20v3-yellow.svg)](https://opensource.org/licenses/)

