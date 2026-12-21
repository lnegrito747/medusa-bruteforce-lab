# 🛡️ Simulação de Ataque de Força Bruta com Medusa e Kali Linux

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)

## 📌 Sobre o Projeto
Este repositório documenta a implementação de um laboratório prático de **auditoria de senhas e simulação de ataques de força bruta** utilizando **Kali Linux** e a ferramenta **Medusa**, em conjunto com ambientes intencionalmente vulneráveis (**Metasploitable 2** e **DVWA – Damn Vulnerable Web Application**), executados em máquinas virtuais no **VirtualBox** com rede isolada.

> ⚠️ **Aviso Ético e Legal:** Todos os testes foram executados em ambiente controlado, isolado em rede Host-Only no VirtualBox, exclusivamente para fins educacionais. Nenhum sistema externo, público ou de terceiros foi alvo deste projeto.

---

## 🖥️ 1. Configuração do Ambiente

O laboratório foi montado com duas máquinas virtuais no VirtualBox conectadas por uma rede **Host-Only** (isolada da internet):

| Máquina Virtual | Sistema Operacional | Função | Endereço IP |
|---|---|---|---|
| **VM 1** | Kali Linux (Rolling) | Máquina atacante / auditoria | `192.168.56.101` |
| **VM 2** | Metasploitable 2 (Linux) | Alvo vulnerável (FTP, SMB, Web/DVWA) | `192.168.56.102` |

### Ajustes realizados no VirtualBox
- Adaptador de rede configurado como **Host-Only** (vboxnet0) em ambas as VMs.
- Validação de conectividade entre as máquinas:

```bash
ping -c 4 192.168.56.102
