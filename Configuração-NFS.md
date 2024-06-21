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

<br>

![Captura de tela 2024-06-20 234033](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/81683f4c-607b-408c-a218-e3ba9a584c0e)

<br>

3. **Configurar Hostname**

   Configure o hostname para identificar facilmente a VM:

   ```bash
   sudo hostnamectl set-hostname nfs-server
   ```

<br> 

![Captura de tela 2024-06-20 235058](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/cd810797-fdf5-471b-a6b5-a6690b6cd8bb)

<br>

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

<br>

![Captura de tela 2024-06-20 234358](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/26b61a11-e37a-47da-a875-7822b81c49c0)

<br>

2. **Criar o Diretório para Compartilhamento**

   Crie o diretório que será compartilhado via NFS:

   ```bash
   sudo mkdir -p /mnt/nfs_share
   ```

<br>

![Captura de tela 2024-06-20 235303](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/5a8a20ad-ef89-4046-85d4-2ac50b881389)

<br>

3. **Configurar Permissões**

   Defina as permissões apropriadas para o diretório:

   ```bash
   sudo chown nobody:nogroup /mnt/nfs_share
   sudo chmod 777 /mnt/nfs_share
   ```

<br>

![Captura de tela 2024-06-20 235704](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/33825e51-9079-4d2c-beb2-d68419bd6442)

<br>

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

<br> 

![Captura de tela 2024-06-21 000056](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/7bd1b3e4-fa02-4bf9-98da-691206d8f77f)

<br>

![Captura de tela 2024-06-21 000123](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/07d1ac0d-c644-4518-a53a-c2beede48eba)

<br>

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

<br>

![Uploading Captura de tela 2024-06-21 000422.png…]()

<br>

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
<br> 

![Captura de tela 2024-06-21 000654](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/c83b6378-15e4-41c5-9824-a0f51fc8c578)
<br> 

´´´´

<br> 

![Captura de tela 2024-06-21 000700](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/9fb2507e-653b-4011-9235-f1f4759c795d)

<br>

5. **Configurar Montagem Automática (Opcional)**

   Para montar o diretório NFS automaticamente ao iniciar, adicione a seguinte linha ao arquivo `/etc/fstab`:

   ```bash
   <IP_do_Servidor>:/mnt/nfs_share /mnt/nfs_clientshare nfs defaults 0 0
   ```

<br>

![Captura de tela 2024-06-21 001024](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/592cbbb9-03fe-49ce-87b1-614ffd0475c3)

<br>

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

<br> 

![Captura de tela 2024-06-21 001449](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/51781894-dcc3-42c7-9d49-96b310c5f7d3)

![Captura de tela 2024-06-21 001455](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/acc3da6d-b626-4e27-b23b-2c3279b6b24f)

![Captura de tela 2024-06-21 001500](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/bab9a0e8-af08-4505-b29b-ac829651e073)

![Captura de tela 2024-06-21 001504](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/234f9915-56c3-4e2c-bd1e-4b8695a3110a)

![Captura de tela 2024-06-21 001508](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/9d2dd9d2-7bc2-4b7f-91be-51d4cc1e09b8)

![Captura de tela 2024-06-21 001515](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/848e3a0b-9303-423b-9a36-7a1be866a4b1)

![Captura de tela 2024-06-21 001519](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/3f54d325-f06d-4bba-8575-4866bec07071)

<br>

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

<br>

![Captura de tela 2024-06-21 002113](https://github.com/joanacristinacs/NFS-Setup/assets/114433945/6192d3e3-c077-4f0b-be7f-9232d76a036f)

<br> 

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
