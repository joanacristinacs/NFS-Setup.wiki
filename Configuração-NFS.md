# Servidor NFS

## Instalação dos Pacotes

```bash
sudo apt update
sudo apt install nfs-kernel-server

# Configuração do Diretório Compartilhado
Configuração do Diretório Compartilhado
bash
Copiar código
sudo mkdir -p /srv/nfs/sharedfolder
sudo chown nobody:nogroup /srv/nfs/sharedfolder

Configuração do Arquivo /etc/exports
Edite o arquivo /etc/exports:

bash
Copiar código
sudo nano /etc/exports
Adicione a linha:

plaintext
Copiar código
/srv/nfs/sharedfolder 192.168.56.0/24(rw,sync,no_subtree_check)

Reinicie o Serviço NFS
bash
Copiar código
sudo systemctl restart nfs-kernel-server

shell
Copiar código

##### 3.2. Cliente NFS

```markdown
# Cliente NFS

## Instalação dos Pacotes

```bash
sudo apt update
sudo apt install nfs-common
Criação do Diretório de Montagem
bash
Copiar código
sudo mkdir -p /mnt/nfs/sharedfolder

Montagem do Compartilhamento NFS
bash
Copiar código
sudo mount 192.168.56.101:/srv/nfs/sharedfolder /mnt/nfs/sharedfolder

Para montagem automática na inicialização, adicione ao /etc/fstab:

plaintext
Copiar código
192.168.56.101:/srv/nfs/sharedfolder /mnt/nfs/sharedfolder nfs defaults 0 0

bash
Copiar código

#### 4. Interligação de Partição

```markdown
# Interligação de Partição

Detalhes sobre como interligar a partição entre o servidor e o cliente usando NFS.

## Configuração do `/etc/exports`

Conteúdo do arquivo `/etc/exports` no servidor NFS:

```plaintext
/srv/nfs/sharedfolder 192.168.56.0/24(rw,sync,no_subtree_check)

Montagem no Cliente
bash
Copiar código
sudo mount 192.168.56.101:/srv/nfs/sharedfolder /mnt/nfs/sharedfolder

bash
Copiar código

#### 5. Transferência de Arquivos

```markdown
# Transferência de Arquivos

## Criação de Arquivos de Diferentes Tamanhos

```bash
fallocate -l 1M /pastaorigem/arquivo1MB
fallocate -l 10M /pastaorigem/arquivo10MB
fallocate -l 50M /pastaorigem/arquivo50MB
fallocate -l 100M /pastaorigem/arquivo100MB
fallocate -l 1G /pastaorigem/arquivo1GB
fallocate -l 5G /pastaorigem/arquivo5GB
fallocate -l 10G /pastaorigem/arquivo10GB

Comando de Cópia com Status
bash
Copiar código
time rsync -avh --info=progress2 --stats /pastaorigem/arquivo1MB /mnt/nfs/sharedfolder/
time rsync -avh --info=progress2 --stats /pastaorigem/arquivo10MB /mnt/nfs/sharedfolder/
time rsync -avh --info=progress2 --stats /pastaorigem/arquivo50MB /mnt/nfs/sharedfolder/
time rsync -avh --info=progress2 --stats /pastaorigem/arquivo100MB /mnt/nfs/sharedfolder/
time rsync -avh --info=progress2 --stats /pastaorigem/arquivo1GB /mnt/nfs/sharedfolder/
time rsync -avh --info=progress2 --stats /pastaorigem/arquivo5GB /mnt/nfs/sharedfolder/
time rsync -avh --info=progress2 --stats /pastaorigem/arquivo10GB /mnt/nfs/sharedfolder/

Resultados e Saídas
Adicione aqui os resultados das transferências, incluindo capturas de tela e informações de saída dos comandos.


#### 6. Especificações da Rede

```markdown
# Especificações da Rede

## Cabo LAN

- Tipo: Cat6
- Velocidade: Até 1 Gbps

## WiFi

- Velocidade: Dependente do roteador e adaptadores WiFi, geralmente entre 300 Mbps e 1 Gbps para WiFi 5 (802.11ac) ou superior.

![Especificações da Rede](caminho/para/print-rede.png)
