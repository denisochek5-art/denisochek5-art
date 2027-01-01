# Привет, я Денис

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Automation-EE0000?logo=ansible&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-SSH-FCC624?logo=linux&logoColor=black)
![NetOps](https://img.shields.io/badge/NetOps-Cisco%20%7C%20Huawei%20%7C%20Extreme-0A66C2)

Занимаюсь сетевой автоматизацией (**NetOps / Network Automation**) и эксплуатацией мультивендорных корпоративных сетей. Перевожу рутинные CLI-операции в воспроизводимые сценарии на Python и Ansible.

---

## Главный проект

### [portsec-lab](https://github.com/denisochek5-art/portsec-lab)
Платформа автоматизации **Port Security**, трассировки конечных устройств и визуализации топологии сети:
- Единое управление портами доступа и sticky MAC на **Cisco**, **Huawei** и **Extreme Networks**.
- **Trace Radar:** трассировка пути устройства от ядра сети до порта доступа.
- **Switch Map / Nexus Control:** автоматический сбор топологии по **LLDP + SNMPv3** и интерактивная карта коммутаторов.
- Строгая гигиена секретов: изоляция учётных данных через **Ansible Vault**, `.gitignore`, GitHub Secret Scanning и Push Protection.

## Другие репозитории

- **[sysadmin-labs](https://github.com/denisochek5-art/sysadmin-labs)** — сетевые шпаргалки и базовые заметки по администрированию.

## Стек и инструменты

- **Автоматизация и код:** Python 3, Ansible, Ansible Vault, PowerShell, Bash
- **Сети и протоколы:** Cisco IOS/NX-OS, Huawei VRP, Extreme EXOS, LLDP, SNMPv3, VLAN, Port Security / Sticky MAC, SSH
- **Инфраструктура и DevOps:** Linux, Git, GitHub, GitLab CI/CD