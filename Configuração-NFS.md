## Instalação dos Pacotes

### Configuração do Servidor NFS

#### Passo 1: Configuração Inicial do Servidor

1. **Login na VM do Servidor**

   Faça login na VM do servidor.

2. **Atualizar Pacotes**

   Atualize os pacotes do sistema:

   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```

3. **Configurar Hostname**

   Configure o hostname para identificar facilmente a VM:

   ```bash
   sudo hostnamectl set-hostname nfs-server
   ```

4. **Reiniciar a Máquina**

   Reinicie a VM para aplicar a mudança de hostname:

   ```bash
   sudo reboot
   ```

#### Passo 2: Instalar e Configurar o Servidor NFS

1. **Instalar o NFS Server**

   Após a reinicialização, faça login novamente e instale o NFS Server:

   ```bash
   sudo apt install nfs-kernel-server -y
   ```

2. **Criar o Diretório para Compartilhamento**

   Crie o diretório que será compartilhado via NFS:

   ```bash
   sudo mkdir -p /mnt/nfs_share
   ```

3. **Configurar Permissões**

   Defina as permissões apropriadas para o diretório:

   ```bash
   sudo chown nobody:nogroup /mnt/nfs_share
   sudo chmod 777 /mnt/nfs_share
   ```

4. **Configurar o Exports**

   Edite o arquivo `/etc/exports` para definir as permissões de compartilhamento:

   ```bash
   sudo nano /etc/exports
   ```

   Adicione a seguinte linha ao arquivo:

   ```bash
   /mnt/nfs_share *(rw,sync,no_subtree_check)
   ```

   Salve e feche o arquivo (Ctrl+O, Enter, Ctrl+X).

5. **Exportar Configurações e Reiniciar Serviço**

   Exporte as configurações e reinicie o serviço NFS:

   ```bash
   sudo exportfs -a
   sudo systemctl restart nfs-kernel-server
   sudo systemctl enable nfs-kernel-server
   ```

6. **Verificar Status do Servidor NFS**

   Verifique se o serviço está ativo:

   ```bash
   sudo systemctl status nfs-kernel-server
   ```

### Configuração do Cliente NFS

#### Passo 1: Configuração Inicial do Cliente

1. **Login na VM do Cliente**

   Faça login na VM do cliente.

2. **Atualizar Pacotes**

   Atualize os pacotes do sistema:

   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```

3. **Configurar Hostname**

   Configure o hostname para identificar facilmente a VM:

   ```bash
   sudo hostnamectl set-hostname nfs-client
   ```

4. **Reiniciar a Máquina**

   Reinicie a VM para aplicar a mudança de hostname:

   ```bash
   sudo reboot
   ```

#### Passo 2: Instalar e Configurar o Cliente NFS

1. **Instalar o Cliente NFS**

   Após a reinicialização, faça login novamente e instale o NFS Client:

   ```bash
   sudo apt install nfs-common -y
   ```

2. **Criar Diretório de Montagem**

   Crie o diretório onde será montado o compartilhamento NFS:

   ```bash
   sudo mkdir -p /mnt/nfs_clientshare
   ```

3. **Montar o Diretório NFS**

   Monte o diretório NFS utilizando o IP do servidor NFS:

   ```bash
   sudo mount -t nfs <IP_do_Servidor>:/mnt/nfs_share /mnt/nfs_clientshare
   ```

   Substitua `<IP_do_Servidor>` pelo IP da VM do servidor NFS.

4. **Verificar Montagem**

   Verifique se o diretório foi montado corretamente:

   ```bash
   df -h /mnt/nfs_clientshare
   ```

5. **Configurar Montagem Automática (Opcional)**

   Para montar o diretório NFS automaticamente ao iniciar, adicione a seguinte linha ao arquivo `/etc/fstab`:

   ```bash
   <IP_do_Servidor>:/mnt/nfs_share /mnt/nfs_clientshare nfs defaults 0 0
   ```

### Testar Cópias de Arquivos

#### No Cliente NFS

1. **Criar Arquivos de Teste no Cliente**

   Crie arquivos de diferentes tamanhos no diretório montado:

   ```bash
   dd if=/dev/zero of=/mnt/nfs_clientshare/testfile_1MB bs=1M count=1
   dd if=/dev/zero of=/mnt/nfs_clientshare/testfile_10MB bs=10M count=1
   dd if=/dev/zero of=/mnt/nfs_clientshare/testfile_50MB bs=50M count=1
   dd if=/dev/zero of=/mnt/nfs_clientshare/testfile_100MB bs=100M count=1
   dd if=/dev/zero of=/mnt/nfs_clientshare/testfile_1GB bs=1G count=1
   dd if=/dev/zero of=/mnt/nfs_clientshare/testfile_5GB bs=1G count=5
   dd if=/dev/zero of=/mnt/nfs_clientshare/testfile_10GB bs=1G count=10
   ```

2. **Copiar Arquivos Usando `rsync`**

   Copie os arquivos e registre o tempo usando `rsync`:

   ```bash
   time rsync -avh --info=progress2 --stats /mnt/nfs_clientshare/testfile_1MB /mnt/nfs_clientshare/copy_1MB
   time rsync -avh --info=progress2 --stats /mnt/nfs_clientshare/testfile_10MB /mnt/nfs_clientshare/copy_10MB
   time rsync -avh --info=progress2 --stats /mnt/nfs_clientshare/testfile_50MB /mnt/nfs_clientshare/copy_50MB
   time rsync -avh --info=progress2 --stats /mnt/nfs_clientshare/testfile_100MB /mnt/nfs_clientshare/copy_100MB
   time rsync -avh --info=progress2 --stats /mnt/nfs_clientshare/testfile_1GB /mnt/nfs_clientshare/copy_1GB
   time rsync -avh --info=progress2 --stats /mnt/nfs_clientshare/testfile_5GB /mnt/nfs_clientshare/copy_5GB
   time rsync -avh --info=progress2 --stats /mnt/nfs_clientshare/testfile_10GB /mnt/nfs_clientshare/copy_10GB
   ```

### Considerações sobre Conexão

- **Conexão Utilizada**: Cabo LAN Cat6
  - **Velocidade**: Até 10 Gbps
  - **Testes de Velocidade**:

    ```bash
    iperf3 -s # No servidor
    iperf3 -c <IP_do_Servidor> # No cliente
    ```
- **Conexão WiFi**:
 - **Especificação**: IEEE 802.11ac
 - **Velocidade**: Até 866.7 Mbps

### Observações Finais

- Certifique-se de que ambas as VMs estejam na mesma rede.
- Verifique a conectividade usando ping antes de tentar montar o diretório NFS.
- Utilize `dmesg` para verificar logs em caso de problemas de montagem.

### Referências
- [NFS Documentation](https://help.ubuntu.com/community/SettingUpNFSHowTo)
- [GitHub Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
