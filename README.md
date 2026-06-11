# Relatório de Implementação - Projeto de Redes (Etapa 1)

Este documento descreve o passo-a-passo para implementar um ambiente de rede virtualizado com 4 máquinas virtuais Ubuntu Server para a disciplina de Fundamentos de Redes de Computadores. O projeto consiste em criar uma infraestrutura de rede com configuração estática de IPs, hostnames, usuários e testes de conectividade entre os servidores.

## Objetivos do Projeto
* Criar 4 máquinas virtuais Ubuntu Server - Estabelecer um ambiente completo e funcional.
* Configurar rede estática - Atribuir IPs fixos em uma sub-rede /28.
* Definir hostnames e domínios - Implementar nomenclatura padronizada (FQDN).
* Adicionar usuários - Criar contas para cada integrante do grupo.
* Configurar mapeamento de nomes - Adicionar entradas em /etc/hosts para resolução de nomes local.
* Testar conectividade - Validar ping e SSH entre todos os servidores.

---

## 1. Informações de Rede

Explicação: Esta seção define os parâmetros da sub-rede utilizada para o Grupo 1. A máscara /28 permite 16 endereços IP, sendo 14 utilizáveis (2 reservados para rede e broadcast).

* Domínio: grupo1.bsi-26-1.maceio.lab
* Estrutura: <grupoX>.<turma>.<campus>.lab
* Significado: Identifica unicamente a sub-rede do grupo 1 da turma bsi-26-1 no câmpus de Maceió.
* Propósito: Facilitar a identificação e resolução de nomes na rede local.
* Máscara de Rede: /28 (255.255.255.240)

Faixa de IPs: 192.168.26.0 - 192.168.26.15
* 192.168.26.0: Endereço da rede (network address) - não atribuir a máquinas.
* 192.168.26.1 a 192.168.26.14: Endereços de hosts (utilizáveis para servidores).
* 192.168.26.15: Endereço de broadcast - não atribuir a máquinas.

### Tabela de Servidores

| Hostname | FQDN | IP | Propósito |
| :--- | :--- | :--- | :--- |
| g1-pc1-vm1 | g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab | 192.168.26.1 | Servidor 1 do Grupo 1 |
| g1-pc1-vm2 | g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab | 192.168.26.2 | Servidor 2 do Grupo 1 |
| g1-pc2-vm1 | g1-pc2-vm1.grupo1.bsi-26-1.maceio.lab | 192.168.26.3 | Servidor 3 do Grupo 1 |
| g1-pc2-vm2 | g1-pc2-vm2.grupo1.bsi-26-1.maceio.lab | 192.168.26.4 | Servidor 4 do Grupo 1 |

---

## 2. Adição de Usuários

Explicação e Propósito:
Nesta etapa, criamos os usuários em cada máquina virtual. Eles são necessários para autenticação, isolamento de acesso e testes de SSH.

Usuários criados:
* administrador
* yury
* marlos
* victor
* nicolas

### Como Executar
Comandos executados para criar os usuários com diretório home (-m), shell padrão (-s /bin/bash) e definição de senha:

sudo useradd -m -s /bin/bash yury
sudo useradd -m -s /bin/bash marlos
sudo useradd -m -s /bin/bash victor
sudo useradd -m -s /bin/bash nicolas

echo "yury:senha123" | sudo chpasswd
echo "marlos:senha123" | sudo chpasswd
echo "victor:senha123" | sudo chpasswd
echo "nicolas:senha123" | sudo chpasswd

Verificação:
cat /etc/passwd | grep -E "yury|marlos|victor|nicolas|administrador"

---

## 3. Configuração de Hostname

Explicação e Propósito:
Configuramos o FQDN (Fully Qualified Domain Name) utilizando o hostnamectl. Isso facilita a administração e é usado em protocolos de rede.

### Comandos Executados

g1-pc1-vm1:
sudo hostnamectl set-hostname g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab

g1-pc1-vm2:
sudo hostnamectl set-hostname g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab

g1-pc2-vm1:
sudo hostnamectl set-hostname g1-pc2-vm1.grupo1.bsi-26-1.maceio.lab

g1-pc2-vm2:
sudo hostnamectl set-hostname g1-pc2-vm2.grupo1.bsi-26-1.maceio.lab

Verificação:
hostnamectl status

---

## 4. Configuração de Rede - Netplan

Explicação e Propósito:
Utilizamos o Netplan para gerenciar as interfaces de rede no Ubuntu. Fixamos os IPs, desativamos o DHCP e configuramos o DNS.

### Configuração de Cada Servidor
Arquivo editado: /etc/netplan/00-installer-config.yaml

g1-pc1-vm1:
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.1/28
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
        search: [grupo1.bsi-26-1.maceio.lab]

g1-pc1-vm2:
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.2/28
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
        search: [grupo1.bsi-26-1.maceio.lab]

g1-pc2-vm1:
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.3/28
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
        search: [grupo1.bsi-26-1.maceio.lab]

g1-pc2-vm2:
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.4/28
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
        search: [grupo1.bsi-26-1.maceio.lab]

Aplicação:
sudo netplan apply

---

## 5. Configuração de /etc/hosts

Explicação e Propósito:
O arquivo /etc/hosts é um mapeamento estático local de nomes para endereços IP.

Adicionado ao final do arquivo sudo nano /etc/hosts em TODOS os servidores:

# Mapeamento do Grupo 1
192.168.26.1  g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab        g1-pc1-vm1
192.168.26.2  g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab        g1-pc1-vm2
192.168.26.3  g1-pc2-vm1.grupo1.bsi-26-1.maceio.lab        g1-pc2-vm1
192.168.26.4  g1-pc2-vm2.grupo1.bsi-26-1.maceio.lab        g1-pc2-vm2

---

## 6. Testes de Conectividade

A fase de testes valida se a configuração foi executada corretamente. Os registros abaixo são as saídas reais do nosso laboratório.

### 6.1 Testes de Ping

De g1-pc1-vm1 para g1-pc1-vm2:
administrador@g1-pc1-vm1:~$ ping -c 4 g1-pc1-vm2
PING g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab (192.168.26.2) 56(84) bytes of data.
64 bytes from g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab (192.168.26.2): icmp_seq=1 ttl=64 time=2.65 ms
64 bytes from g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab (192.168.26.2): icmp_seq=2 ttl=64 time=0.548 ms
64 bytes from g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab (192.168.26.2): icmp_seq=3 ttl=64 time=0.470 ms
64 bytes from g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab (192.168.26.2): icmp_seq=4 ttl=64 time=0.822 ms

--- g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3083ms
rtt min/avg/max/mdev = 0.470/1.123/2.653/0.892 ms

De g1-pc2-vm1 para g1-pc1-vm1:
administrador@g1-pc2-vm1:~$ ping -c 4 g1-pc1-vm1
PING g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab (192.168.26.1) 56(84) bytes of data.
64 bytes from g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab (192.168.26.1): icmp_seq=1 ttl=64 time=0.535 ms
64 bytes from g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab (192.168.26.1): icmp_seq=2 ttl=64 time=0.858 ms
64 bytes from g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab (192.168.26.1): icmp_seq=3 ttl=64 time=0.962 ms
64 bytes from g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab (192.168.26.1): icmp_seq=4 ttl=64 time=0.594 ms

--- g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3018ms
rtt min/avg/max/mdev = 0.535/0.737/0.962/0.177 ms


### 6.2 Testes de SSH

De g1-pc1-vm1 acessando g1-pc1-vm2:
administrador@g1-pc1-vm1:~$ ssh administrador@g1-pc1-vm2
administrador@g1-pc1-vm2's password:
Welcome to Ubuntu 26.04 LTS (GNU/Linux 7.0.0-14-generic x86_64)

Last login: Mon Jun  8 23:17:19 2026 from 192.168.26.1
administrador@g1-pc1-vm2:~$ 

De g1-pc1-vm2 acessando g1-pc1-vm1:
administrador@g1-pc1-vm2:~$ ssh administrador@g1-pc1-vm1
administrador@g1-pc1-vm1's password:
Welcome to Ubuntu 26.04 LTS (GNU/Linux 7.0.0-14-generic x86_64)

Last login: Mon Jun  8 23:16:23 2026
administrador@g1-pc1-vm1:~$

---

## 7. Resumo de Conclusão

* Netplan: IPs estáticos configurados e aplicados com sucesso.
* Hostname: FQDNs devidamente alterados via hostnamectl.
* Usuários: Contas da equipa (yury, marlos, victor, nicolas) criadas.
* DNS Local: Arquivo /etc/hosts propagado com os 4 nós.
* Conectividade: Ping e SSH validados em rede local resolvendo nomes corretamente.
