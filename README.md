# Laboratório de Ataques de Força Bruta da DIO

Projeto desenvolvido para o desafio de cybersecurity da DIO. O objetivo é demonstrar ataques de força bruta, password spraying e pós-exploração em um ambiente controlado, e registrar as medidas de mitigação correspondentes.

> **Aviso:** todos os testes foram realizados em um laboratório isolado, com máquinas virtuais criadas para fins educacionais. Não execute essas técnicas contra sistemas sem autorização por escrito.

## Ambiente

| Item | Descrição |
|---|---|
| Virtualizador | Oracle VirtualBox |
| Atacante | Kali Linux |
| Alvo | Metasploitable 2 |
| Rede | Host-only (rede interna entre as duas máquinas virtuais) |
| Ip do atacante | 192.168.100.10 |
| IP do alvo | 192.168.100.20 |
| Serviços explorados| FTP (21), SSH (22), Web/DVWA (80), SMB (139 e 445) |

## Ferramentas

| Ferramenta | Uso neste laboratório |
|---|---|
| nmap | Identificação de portas e serviços |
| Medusa | Força bruta no FTP e verificação do módulo HTTP |
| Hydra | Força bruta no formulário de login do DVWA |
| enum4linux | Enumeração de usuários e compartilhamentos SMB |
| Medusa (módulo smbnt) | Password spraying no SMB |
| FTP| Acesso ao servidor e envio do arquivo de validação |

## Pré-requisitos

- VirtualBox instalado no computador hospedeiro.
- Máquina virtual Kali Linux atualizada.
- Máquina virtual Metasploitable 2.
- Ferramentas nmap, medusa, hydra, enum4linux e ftp instaladas no Kali (todas as ferramentas mencionadas já vem no Kali Linux referência 2026.4).

## Preparação do ambiente

### 1. Configurar a rede Host-only

1. No VirtualBox, acesse **Arquivo > Ferramentas > Gerenciador de Rede de Host** (ou **Preferências > Rede**) e crie uma rede **Host-only** com o DHCP desativado, se for usar IP fixo.
2. Em **Configurações** de cada máquina virtual, na aba **Rede**, defina o **Adaptador 1** como **Somente Host (Host-only Adapter)** e selecione a rede criada.
3. Inicie as duas máquinas virtuais.

### 2. Descobrir e confirmar o IP do alvo

No Metasploitable 2, o IP usado neste laboratório é **192.168.100.20**. No Kali, confirme que as máquinas se enxergam:

```bash
ping -c 4 192.168.100.20
```

Se o ping não responder, verifique se as duas máquinas estão na mesma rede Host-only e se o IP do Kali está na mesma faixa (por exemplo, 192.168.100.x).

### 3. Criar os arquivos de apoio

Crie o arquivo `usuarios.txt` com uma palavra por linha:

```text
admin
administrator
root
user
test
guest
msfadmin
```

Crie o arquivo `senhas.txt` com uma senha por linha:

```text
cat > senhas.txt << 'EOF'
123456
password
12345678
qwerty
msfadmin
```

Crie o arquivo `arquivo_servidor.txt`, que será usado na etapa de pós-exploração:

```text
================================
ATIVIDADE DE LABORATÓRIO
================================

Este arquivo foi colocado no servidor para comprovar
o acesso obtido durante o teste de exploração de vulnerabilidades.

================================
```

## Execução do laboratório

Execute os comandos sempre a partir da pasta que foram criados os arquivos.

### Etapa 1: Reconhecimento

A primeira etapa consistiu em identificar quais serviços estavam expostos no alvo, pois cada porta aberta representa uma possível superfície de ataque.

Para a primeira etapa utilizou-se o nmap com o comando:

```bash
nmap -sV -n -p 21,22,80,139,445 192.168.100.20
```
Onde,

`-sV` faz a detecção de versão dos serviços.

`-n` impede a resolução de nomes DNS.

`-p` limita a varredura às portas de interesse: 21 (FTP), 22 (SSH), 80 (HTTP), 139 e 445 (SMB).

O resultado permitiu definir quais serviços seriam testados nas etapas seguintes.

![Resultado do nmap](./images/1.png)

### Etapa 2: Força bruta no FTP

Com as portas identificadas, observamos a possibilidade de um ataque de força bruta na conexão FTP. Essa técnica consiste em testar combinações de usuários e senhas até encontrar uma credencial válida.

Aqui é onde fazemos o primeiro uso das listas `usuarios.txt` e `senhas.txt`. Essas listas simulam wordlists comumente encontradas na internet com senhas e usuários de segurança fraca por serem utilizados frequentemente por muitos usuários diferentes.

Para a realização do ataque de força bruta foi utilizado o Medusa com o comando:
```bash
medusa -h 192.168.100.20 -U usuarios.txt -P senhas.txt -M ftp -t 6
```
Ondem

`-h` define o alvo.

`-U` e `-P` indicam as listas de usuários e senhas.

`-M ftp` seleciona o módulo do protocolo.

`-t 6` define seis conexões simultâneas, o que acelera o teste.

![Medusa FTP](images/2.png)
![Medusa FTP - resultado](images/3.png)

### Etapa 3: Força bruta no DVWA

A terceira etapa consistiu em explorar o formulário web DVWA. Antes de executar o ataque, verificamos com o comando medusa -M http -q se o Medusa suportava o método FORM, usado em formulários de login. A verificação mostrou que o módulo não oferece esse suporte, o que nos levou a optar pelo Hydra.

![Medusa HTTP](images/4.png)

O ataque com o Hydra foi realizado utilizando o comando:
```bash
hydra -L usuarios.txt -P senhas.txt 192.168.100.20 http-post-form '/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed' -V
```
Onde,

`-L` e `-P` indicam as listas.

`http-post-form` informa que o login é feito por um formulário enviado via POST.

`^USER^` e `^PASS^` são substituídos pelos valores das listas a cada tentativa.

`F=Login failed` é a mensagem que o sistema exibe quando o login falha, permitindo que a ferramenta identifique tentativas incorretas.

`-V` mostra cada tentativa no terminal.

![Hydra DVWA](images/5.png)



### Etapa 4: Enumeração SMB

Concluída a etapa de força bruta, seguimos para a enumeração. A enumeração é a fase de reconhecimento em que se coletam informações detalhadas sobre um sistema ou serviço alvo, como nomes de usuários, grupos, compartilhamentos de arquivos, versões de software e configurações.

Para esse desafio optou-se por utilizar o enum4linux, utilizando o comando a seguir permitirá coletar muitas das informações anteriomente mencionadas:

```bash
enum4linux -a 192.168.100.20 | tee usuarios_enumerados.txt
```
Onde,
`-a` executa todas as consultas disponíveis

`tee` exibe o resultado na tela e, ao mesmo tempo, grava o conteúdo no arquivo usuarios_enumerados.txt.

![enum4linux](images/6.png)


### Etapa 5: Password spraying no SMB

A quinta etapa foi onde realizou-se a exploração do SMB com a técnica de password spraying. Diferente da força bruta tradicional, que testa muitas senhas em um mesmo usuário, essa técnica testa uma mesma senha em vários usuários diferentes. Assim, evitamos bloquear uma conta com várias tentativas seguidas. 

Usando as listas que já possuíamos, executamos o comando:
```bash
medusa -h 192.168.100.20 -U usuarios.txt -P senhas.txt -M smbnt -t 2 -f 50
```
Onde,

`-M smbnt` seleciona o módulo de autenticação SMB.

`-t 2` define duas conexões simultâneas.

![Medusa SMB](images/7.png)


### Etapa 6: Pós-exploração (acesso via FTP e envio de arquivo)

Por fim, a sexta etapa e última etapa consiste no módulo de pós-exploração. A pós-exploração demonstra o que um invasor poderia fazer depois de obter credenciais válidas. No laboratório, usamos as credenciais `FTP msfadmin / msfadmin` para gravar um arquivo no servidor, o que mostra que o acesso permitia alterar o sistema, e não apenas consultá-lo. O arquivo `arquivo_servidor.txt` serve como prova dessa escrita.

Antes do FTP, tentou-se acessar o servidor por SSH, mas a conexão falhou por incompatibilidade de algoritmos legados entre o OpenSSH do Kali Linux e o OpenSSH 4.7p1 do Metasploitable 2. Por isso, o método de validação foi trocado para FTP.

O procedimento foi o seguinte:

1. Conectar ao servidor com `ftp 192.168.100.20` e informar as credenciais `msfadmin `/ `msfadmin`.

2. Mudar para o diretório temporário com `cd /tmp`, uma pasta com permissão de escrita em praticamente qualquer sistema Linux.

3. Enviar o arquivo com `put arquivo_servidor.txt`.


![Upload FTP - etapa 1](images/8.png)
![Upload FTP - etapa 2](images/9.png)
![Verificação em /tmp](images/10.png)

## Resultados

| Etapa | Serviço | Credencial válida | Observação |
|---|---|---|---|
| 2 | FTP | msfadmin / msfadmin | Acesso obtido por força bruta com Medusa |
| 3 | DVWA (HTTP) | admin / password | Acesso obtido por força bruta com Hydra |
| 5 | SMB | msfadmin / msfadmin | Credencial validada por password spraying com Medusa |
| 6 | FTP | msfadmin / msfadmin | Acesso utilizado para enviar o arquivo a `/tmp/` |

## Mitigações

Cada etapa do laboratório explorou uma falha específica, e a tabela abaixo relaciona cada uma delas à defesa correspondente. Em um ambiente real, essas medidas devem ser aplicadas em conjunto, pois nenhuma delas isoladamente impede todos os ataques.

| Etapa do ataque | Falha explorada | Mitigação principal | Mitigação complementar |
|---|---|---|---|
| Reconhecimento (nmap) | Portas e serviços desnecessários expostos (21, 22, 80, 139, 445) | Fechar portas não utilizadas com firewall | Limitar o acesso por IP de origem |
| Força bruta no FTP (Medusa) | Senhas fracas e ausência de bloqueio por tentativas | Política de senhas fortes e bloqueio após falhas | Migrar para SFTP ou FTPS |
| Força bruta no DVWA (Hydra) | Formulário de login sem proteção contra tentativas repetidas | Limitação de taxa e autenticação em dois fatores | Retirar aplicações vulneráveis de ambientes expostos |
| Enumeração SMB (enum4linux) | Acesso anônimo permitindo listar usuários e compartilhamentos | Desativar sessões anônimas no SMB | Desativar o SMBv1 e revisar compartilhamentos |
| Password spraying no SMB (Medusa) | Mesma senha fraca válida para vários usuários | Senhas exclusivas e políticas contra senhas comuns | Monitorar falhas distribuídas entre contas |
| Pós-exploração (FTP) | Permissão de escrita e credenciais válidas | Princípio do menor privilégio | Logs e alertas de upload |

### Senhas e bloqueio de tentativas

As credenciais `msfadmin` / `msfadmin` e `admin` / `password` foram quebradas por estarem entre as primeiras combinações das listas. A defesa começa com senhas longas e únicas, verificadas contra listas de senhas vazadas. O sistema também deve bloquear ou atrasar a conta após algumas falhas. No Linux, ferramentas como o fail2ban podem banir temporariamente o IP que gera muitas tentativas, o que interromperia o Medusa e o Hydra durante a execução.

### Protocolos de transmissão

O FTP envia usuário e senha em texto puro, o que permite capturá-los na rede. Substituí-lo pelo SFTP (sobre SSH) ou pelo FTPS (sobre TLS) criptografa a conexão. O SSH também deve ser mantido atualizado: a incompatibilidade de algoritmos legados que impediu o acesso no laboratório indica software desatualizado, e não deve ser contornada com configurações antigas.

### Serviço SMB

O enum4linux listou informações porque o servidor respondeu a consultas anônimas. Para reduzir essa exposição, é possível restringir o acesso anônimo com a opção `restrict anonymous` no Samba, desativar contas de convidado e revisar cada compartilhamento para que apenas usuários autorizados tenham acesso. O SMBv1 também deve ser desativado, pois possui falhas conhecidas e foi base de vários ataques históricos.

### Aplicação web

O DVWA é intencionalmente vulnerável e não deve ser exposto em ambientes reais. Em aplicações de produção, a defesa envolve limitar o número de tentativas por IP ou conta, exigir CAPTCHA após falhas, implementar autenticação em dois fatores e manter um WAF (firewall de aplicação web) para bloquear padrões de ataque conhecidos.

### Privilégios e monitoramento

Mesmo com credenciais válidas, o usuário não deveria poder gravar em qualquer diretório. Aplicar o princípio do menor privilégio limita o dano de uma conta comprometida. Registrar logs de autenticação e de transferência de arquivos, com alertas para picos de falhas e uploads incomuns, permite detectar o ataque durante a execução, e não apenas depois.

## Conclusão

Este laboratório demonstrou como serviços mal configurados e credenciais fracas podem ser explorados em uma sequência de ataques, desde o reconhecimento inicial até a escrita de arquivos no servidor. Os testes de força bruta no FTP e no formulário do DVWA, a enumeração de informações no SMB e o password spraying mostraram que a combinação de senhas previsíveis com a ausência de bloqueio de tentativas é suficiente para comprometer o sistema.

Por fim, compreender como ataques são planejados e executados é essencial para um profissional de cibersegurança executar as ações de mitigação e preventivas necessárias sobre seus sistemas. Devido a natureza única de cada sistema, é importante que o profissional seja capaz de reconhecer as melhores ferramentas para cada caso particular dos seus sistemas.
