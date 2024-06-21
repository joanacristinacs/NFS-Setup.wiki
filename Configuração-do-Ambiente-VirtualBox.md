# Configuração do Ambiente VirtualBox

## Passos para Configuração das Máquinas Virtuais

### 1. Criar Máquina Virtual do Servidor NFS

#### Nome da Máquina Virtual:
- Servidor NFS

#### Sistema Operacional:
- Ubuntu (ou outra distribuição Linux compatível com NFS)

#### Configuração de Hardware:
- **Memória RAM:** 2 GB
- **Armazenamento:** 20 GB (Disco rígido virtual)

#### Passos para criar a máquina virtual:
1. Abra o VirtualBox e clique em `Novo` para iniciar o assistente de criação de nova máquina virtual.

2. Na tela de boas-vindas, clique em `Avançar`.

3. **Nomeie a máquina virtual como `Servidor NFS`** e selecione o tipo de sistema operacional como `Linux`. Clique em `Avançar`.

4. Defina a quantidade de memória RAM para `2048 MB (2 GB)`. Clique em `Avançar`.

5. Selecione `Criar um disco rígido virtual agora` e clique em `Criar`.

6. Escolha o tipo de arquivo do disco rígido virtual como `VDI (VirtualBox Disk Image)` e clique em `Avançar`.

7. Selecione `Dinamicamente alocado` para o armazenamento do disco rígido e clique em `Avançar`.

8. Defina o tamanho do disco rígido virtual como `20 GB`. Clique em `Criar`.

### 2. Criar Máquina Virtual do Cliente NFS

#### Nome da Máquina Virtual:
- Cliente NFS

#### Sistema Operacional:
- Ubuntu (ou outra distribuição Linux compatível com NFS)

#### Configuração de Hardware:
- **Memória RAM:** 2 GB
- **Armazenamento:** 20 GB (Disco rígido virtual)

#### Passos para criar a máquina virtual:
1. Repita os passos 1 a 8 acima, mas nomeie a máquina virtual como `Cliente NFS`.

### Configuração de Rede

Ambas as máquinas virtuais devem ser configuradas para usar o adaptador de rede em modo `Host-Only Adapter` para permitir a comunicação direta entre elas e com o host.

#### Passos para configurar o adaptador de rede:

<br>

https://github.com/joanacristinacs/NFS-Setup/assets/114433945/f8be7b03-472c-494f-bd7a-e28e5017f5fc

<br>

1. Com as máquinas virtuais criadas, selecione uma delas no VirtualBox e clique em `Configurações`.

2. Na janela de configurações da VM, vá para a seção `Rede`.

3. Para o `Adaptador 1`, selecione `Adaptador de Rede` e escolha `Modo Host-Only Adapter`.

4. Clique em `OK` para salvar as configurações.

5. Repita os passos 1 a 4 para a outra máquina virtual (`Cliente NFS`).


#### Exemplo de Configuração de Rede no VirtualBox:

<br>

https://github.com/joanacristinacs/NFS-Setup/assets/114433945/820e372a-ee1e-49b9-af38-058ba5d5b474

<br>

---

Estes passos detalhados fornecem a base para configurar as máquinas virtuais no VirtualBox para o ambiente NFS, garantindo que as configurações de hardware e rede estejam corretamente estabelecidas para a funcionalidade adequada do servidor e cliente NFS.