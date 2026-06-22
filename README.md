# Relatório de Implementação — Projeto de Redes (Etapa 1)

Este documento descreve o passo a passo para implementar um ambiente de rede virtualizado para a disciplina de Fundamentos de Redes de Computadores. O projeto consiste em criar uma infraestrutura com **8 máquinas virtuais Ubuntu Server** (4 "PCs", cada um hospedando 2 VMs), com configuração estática de IPs, hostnames, usuários, mapeamento de nomes local e testes de conectividade entre todos os servidores.

> **Nota de revisão:** a versão anterior deste relatório descrevia apenas 4 VMs. O ambiente real (confirmado pelas capturas de tela do laboratório) usa 8 VMs, na sub-rede `192.168.26.0/28`. Esta versão foi corrigida para refletir exatamente o que precisa ser replicado.

---

## Objetivos do Projeto

1. Criar 8 máquinas virtuais Ubuntu Server (4 PCs × 2 VMs) — ambiente completo e funcional.
2. Configurar rede estática — atribuir IPs fixos em uma sub-rede `/28`.
3. Definir hostnames e domínios — implementar nomenclatura padronizada (FQDN).
4. Adicionar usuários — criar contas para cada integrante do grupo em todas as VMs.
5. Configurar mapeamento de nomes — adicionar entradas em `/etc/hosts` para resolução de nomes local.
6. Testar conectividade — validar ping e SSH entre os servidores.
7. Validar tudo de forma padronizada — usar um script (`validar.sh`) para conferir hostname, IP, usuários e `/etc/hosts` em cada VM com um único comando.

---

## 1. Informações de Rede

A máscara `/28` permite 16 endereços IP, sendo 14 utilizáveis (2 reservados para rede e broadcast).

- **Domínio:** `grupo1.bsi-26-1.maceio.lab`
- **Máscara de rede:** `/28` (255.255.255.240)
- **Faixa de IPs:** `192.168.26.0` – `192.168.26.15`
  - `192.168.26.0`: endereço de rede — não atribuir a máquinas.
  - `192.168.26.1` a `192.168.26.14`: endereços de host (utilizáveis).
  - `192.168.26.15`: endereço de broadcast — não atribuir a máquinas.

### Tabela de Servidores (8 VMs)

| Hostname      | FQDN                                              | IP            | Propósito              |
|---------------|----------------------------------------------------|---------------|-------------------------|
| g1-pc1-vm1    | g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab              | 192.168.26.1  | Servidor 1 — PC1        |
| g1-pc1-vm2    | g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab              | 192.168.26.2  | Servidor 2 — PC1        |
| g1-pc2-vm1    | g1-pc2-vm1.grupo1.bsi-26-1.maceio.lab              | 192.168.26.3  | Servidor 3 — PC2        |
| g1-pc2-vm2    | g1-pc2-vm2.grupo1.bsi-26-1.maceio.lab              | 192.168.26.4  | Servidor 4 — PC2        |
| g1-pc3-vm1    | g1-pc3-vm1.grupo1.bsi-26-1.maceio.lab              | 192.168.26.5  | Servidor 5 — PC3        |
| g1-pc3-vm2    | g1-pc3-vm2.grupo1.bsi-26-1.maceio.lab              | 192.168.26.6  | Servidor 6 — PC3        |
| g1-pc4-vm1    | g1-pc4-vm1.grupo1.bsi-26-1.maceio.lab              | 192.168.26.7  | Servidor 7 — PC4        |
| g1-pc4-vm2    | g1-pc4-vm2.grupo1.bsi-26-1.maceio.lab              | 192.168.26.8  | Servidor 8 — PC4        |

> ⚠️ **Ponto de atenção para a replicação:** nas capturas de tela, a VM `g1-pc1-vm2` aparece configurada com IP `192.168.26.3` (em vez de `.2`), o que colide com o IP planejado para `g1-pc2-vm1`. Ao replicar, confirme o IP de cada VM com `ip addr` **antes** de seguir para os testes de ping/SSH, para não repetir esse conflito. Em uma das VMs (`g1-pc3-vm2`) o `hostnamectl` também mostrou o domínio com um typo (`bsi-26-01` em vez de `bsi-26-1`) — revise o comando de hostname antes de aplicá-lo.

---

## 2. Adição de Usuários

Usuários criados em **todas as 8 VMs**: `administrador` (já existente, usuário de instalação), `yury`, `marlos`, `victor`, `nicolas`.

```bash
sudo useradd -m -s /bin/bash yury
sudo useradd -m -s /bin/bash marlos
sudo useradd -m -s /bin/bash victor
sudo useradd -m -s /bin/bash nicolas

echo "yury:senha123" | sudo chpasswd
echo "marlos:senha123" | sudo chpasswd
echo "victor:senha123" | sudo chpasswd
echo "nicolas:senha123" | sudo chpasswd
```

**Verificação:**
```bash
cat /etc/passwd | tail -n 5
```

---

## 3. Configuração de Hostname

FQDN configurado via `hostnamectl` em cada VM (substitua pelo nome correspondente em cada uma das 8 máquinas):

```bash
sudo hostnamectl set-hostname g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab
sudo hostnamectl set-hostname g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab
sudo hostnamectl set-hostname g1-pc2-vm1.grupo1.bsi-26-1.maceio.lab
sudo hostnamectl set-hostname g1-pc2-vm2.grupo1.bsi-26-1.maceio.lab
sudo hostnamectl set-hostname g1-pc3-vm1.grupo1.bsi-26-1.maceio.lab
sudo hostnamectl set-hostname g1-pc3-vm2.grupo1.bsi-26-1.maceio.lab
sudo hostnamectl set-hostname g1-pc4-vm1.grupo1.bsi-26-1.maceio.lab
sudo hostnamectl set-hostname g1-pc4-vm2.grupo1.bsi-26-1.maceio.lab
```

**Verificação:** `hostnamectl status` (atenção à grafia exata de `bsi-26-1`).

---

## 4. Configuração de Rede — Netplan

Arquivo editado em cada VM: `/etc/netplan/00-installer-config.yaml`. Estrutura (trocar o IP final conforme a VM, usando a tabela da Seção 1):

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.26.X/28
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
        search: [grupo1.bsi-26-1.maceio.lab]
```

Aplicar com:
```bash
sudo netplan apply
```

**Verificação:** `ip addr` — confira a interface `enp0s3` e o IP atribuído antes de seguir para os testes.

---

## 5. Configuração de `/etc/hosts`

Mapeamento adicionado ao final do `/etc/hosts` em **todas as 8 VMs** (idêntico em todas, para resolução local consistente):

```
192.168.26.1 g1-pc1-vm1.grupo1.bsi-26-1.maceio.lab g1-pc1-vm1
192.168.26.2 g1-pc1-vm2.grupo1.bsi-26-1.maceio.lab g1-pc1-vm2
192.168.26.3 g1-pc2-vm1.grupo1.bsi-26-1.maceio.lab g1-pc2-vm1
192.168.26.4 g1-pc2-vm2.grupo1.bsi-26-1.maceio.lab g1-pc2-vm2
192.168.26.5 g1-pc3-vm1.grupo1.bsi-26-1.maceio.lab g1-pc3-vm1
192.168.26.6 g1-pc3-vm2.grupo1.bsi-26-1.maceio.lab g1-pc3-vm2
192.168.26.7 g1-pc4-vm1.grupo1.bsi-26-1.maceio.lab g1-pc4-vm1
192.168.26.8 g1-pc4-vm2.grupo1.bsi-26-1.maceio.lab g1-pc4-vm2
```

---

## 6. Script de Validação (`validar.sh`)

Para conferir rapidamente hostname, IP, usuários e `/etc/hosts` em uma única execução, foi criado o script abaixo (também disponível como arquivo separado `validar.sh`). Ele equivale ao comando único usado em uma das VMs:

```bash
echo "=== HOSTNAME ===" && hostname && hostnamectl status \
&& echo "=== REDE ===" && ip addr \
&& echo "=== USUARIOS ===" && cat /etc/passwd | tail -n 5 \
&& echo "=== /etc/hosts ===" && grep "grupo1" /etc/hosts
```

Conteúdo do `validar.sh`:
```bash
#!/bin/bash
echo "=== HOSTNAME ==="
hostname
hostnamectl status

echo "=== REDE ==="
ip addr

echo "=== USUARIOS ==="
cat /etc/passwd | tail -n 5

echo "=== /etc/hosts ==="
grep "grupo1" /etc/hosts
```

Executar em cada VM com:
```bash
bash validar.sh
```

---

## 7. Testes de Conectividade — Capturas de Tela Comentadas

Todas as capturas abaixo foram recortadas para mostrar apenas a parte relevante do terminal (sem a moldura da janela do VirtualBox). Os testes têm `g1-pc1-vm1` (192.168.26.1) como destino fixo, pois é o servidor de referência do grupo.

### 7.1 PC3-VM2 (192.168.26.6)

**Ping de g1-pc3-vm2 para g1-pc1-vm1:** 4 pacotes enviados, 0% de perda, RTT entre 0,396 ms e 1,55 ms — conectividade IP confirmada.

<img width="848" height="616" alt="01_ping_pc3vm2-para-pc1vm1" src="https://github.com/user-attachments/assets/1c9c69c1-0aac-4a73-881a-87ed6360ffa0" />


**Saída do `validar.sh` em g1-pc3-vm2:** confirma IP `192.168.26.6/28`, os 5 usuários esperados (yury, marlos, victor, nicolas, administrador) e os 8 registros do `/etc/hosts`. Único ponto de atenção: o campo "Static hostname" aparece como `bsi-26-01` (com um zero extra) em vez de `bsi-26-1` — corrigir ao replicar.

<img width="872" height="650" alt="02_validar_pc3vm2" src="https://github.com/user-attachments/assets/cc125dd1-68ca-4beb-a085-5344431d2ccb" />


### 7.2 PC3-VM1 (192.168.26.5)

**SSH de g1-pc3-vm1 para g1-pc1-vm1:** login bem-sucedido como `administrador`, confirmando autenticação por senha e acesso remoto funcional entre as duas VMs.

<img width="842" height="526" alt="03_ssh_pc3vm1-para-pc1vm1" src="https://github.com/user-attachments/assets/989fdff9-609c-4853-ac62-1420bc44fced" />


**Ping de g1-pc3-vm1 para g1-pc1-vm1:** 4/4 pacotes recebidos, 0% de perda, RTT médio ~0,6 ms.

<img width="832" height="582" alt="04_ping_pc3vm1-para-pc1vm1" src="https://github.com/user-attachments/assets/89e92364-ae49-4bd5-bb88-aeae6246b0fd" />

**Saída do `validar.sh` em g1-pc3-vm1:** confirma IP `192.168.26.5/28`, usuários e `/etc/hosts` completos com os 8 nós.

<img width="833" height="664" alt="05_validar_pc3vm1" src="https://github.com/user-attachments/assets/f1e8fa6c-7d55-47c1-936a-e8ca079cb740" />


### 7.3 PC2-VM2 (192.168.26.4)

**SSH de g1-pc2-vm2 para g1-pc1-vm1:** login bem-sucedido, confirmando resolução de nome via `/etc/hosts` e autenticação SSH.

<img width="840" height="646" alt="06_ssh_pc2vm2-para-pc1vm1" src="https://github.com/user-attachments/assets/e20bc75d-bcc3-41dd-904e-a5d564621905" />


**Ping de g1-pc2-vm2 para g1-pc1-vm1:** 4/4 pacotes recebidos, 0% de perda.

<img width="778" height="538" alt="07_ping_pc2vm2-para-pc1vm1" src="https://github.com/user-attachments/assets/8c2fa903-e3b0-4445-ac87-311074e2349e" />


**Saída do `validar.sh` em g1-pc2-vm2:** confirma IP `192.168.26.4/28`, usuários e `/etc/hosts`.

<img width="888" height="649" alt="08_validar_pc2vm2" src="https://github.com/user-attachments/assets/5e06afcb-c6c7-49b3-94c6-97aba0f89ec9" />


### 7.4 PC2-VM1 (192.168.26.3)

**Ping de g1-pc2-vm1 para g1-pc1-vm1:** 4/4 pacotes recebidos, 0% de perda, RTT entre 0,535 ms e 0,962 ms.

<img width="857" height="556" alt="09_ping_pc2vm1-para-pc1vm1" src="https://github.com/user-attachments/assets/a48e1738-bb65-4b4c-9792-1a4d1f300ce6" />


**Saída do `validar.sh` em g1-pc2-vm1:** confirma IP `192.168.26.3/28` e a lista de usuários/`/etc/hosts`.

<img width="877" height="616" alt="10_validar_pc2vm1" src="https://github.com/user-attachments/assets/2a096403-705a-4778-8cbd-135634ac8253" />


### 7.5 PC1-VM2

**Primeira conexão SSH de g1-pc1-vm2 para g1-pc1-vm1:** mostra a aceitação da chave ED25519 (`yes` na pergunta de autenticidade) — etapa normal apenas na primeira conexão entre duas máquinas — seguida de login bem-sucedido.

<img width="824" height="619" alt="11_ssh_pc1vm2-para-pc1vm1" src="https://github.com/user-attachments/assets/35cb97be-e7b1-4ac9-b3c9-2faaeb0f5886" />

**Saída do `validar.sh` em g1-pc1-vm2:** aqui aparece a inconsistência mencionada na Seção 1 — o IP mostrado é `192.168.26.3/28`, igual ao planejado para `g1-pc2-vm1`, em vez de `192.168.26.2`. Ao replicar, ajuste o netplan dessa VM para `192.168.26.2/28`.

<img width="813" height="648" alt="12_validar_pc1vm2" src="https://github.com/user-attachments/assets/abd2bb61-3dfd-4a8c-b9e3-3919248f59f1" />


### 7.6 PC1-VM1 — verificação local (192.168.26.1)

**Comando único de validação executado localmente em g1-pc1-vm1** (equivalente ao `validar.sh`, rodado em linha): confirma IP `192.168.26.1/28`, hostname correto (`bsi-26-1`, sem o typo visto em outra VM), os 5 usuários e os 8 registros completos do `/etc/hosts` — esta é a VM de referência usada como destino em todos os testes de ping e SSH anteriores.

<img width="826" height="605" alt="13_validar_pc1vm1_local" src="https://github.com/user-attachments/assets/b2fea765-1166-4741-9001-578defeeb08b" />


---

## 8. Resumo de Conclusão

- **Netplan:** IPs estáticos configurados nas 8 VMs (com 1 ajuste pendente em `g1-pc1-vm2`, ver Seção 1).
- **Hostname:** FQDNs aplicados via `hostnamectl` (com 1 typo pendente em `g1-pc3-vm2`, ver Seção 1).
- **Usuários:** contas da equipe (`yury`, `marlos`, `victor`, `nicolas`) criadas e confirmadas em todas as VMs testadas.
- **DNS local:** `/etc/hosts` propagado de forma idêntica nas 8 VMs, com os 8 nós.
- **Conectividade:** ping e SSH validados entre `g1-pc1-vm1` e as demais VMs (`pc1-vm2`, `pc2-vm1`, `pc2-vm2`, `pc3-vm1`, `pc3-vm2`), resolvendo nomes corretamente via `/etc/hosts`.
- **Validação padronizada:** script `validar.sh` permite confirmar hostname, rede, usuários e `/etc/hosts` em qualquer VM com um único comando, facilitando a replicação e auditoria do ambiente.

### Checklist para replicação no ambiente do professor

1. Criar as 8 VMs (ou ajustar a quantidade, mantendo a lógica de nomes `g1-pcN-vmM`).
2. Aplicar o netplan de cada VM com o IP **correto** da tabela da Seção 1.
3. Definir o hostname de cada VM com `hostnamectl`, atento à grafia `bsi-26-1`.
4. Criar os usuários (Seção 2) em todas as VMs.
5. Copiar o mesmo bloco de `/etc/hosts` (Seção 5) para todas as VMs.
6. Rodar `bash validar.sh` em cada VM e comparar a saída com as capturas da Seção 7.
7. Testar `ping` e `ssh` entre pares de VMs para confirmar a malha de conectividade.
