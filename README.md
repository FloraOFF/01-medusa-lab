# Laboratório de Brute Force com Medusa

## Objetivo

Demonstrar, em um ambiente controlado, o funcionamento de ataques de força bruta utilizando a ferramenta Medusa, identificando credenciais vulneráveis e discutindo medidas de proteção.

## Ambiente utilizado

- **Sistema de ataque:** Kali Linux
- **Alvo:** Metasploitable 2
- **Virtualização:** Oracle VirtualBox
- **Rede:** Host-only (`192.168.56.0/24`)
- **Ferramenta:** Medusa 2.3

## Teste 1 — FTP

### Identificação do serviço

Foi realizada uma varredura para identificar o serviço FTP no alvo:

```bash
nmap -sV -p 21 192.168.56.101
```

### Preparação da wordlist

Foi criada uma lista de senhas fictícias para o teste, contendo quatro entradas.

### Execução do Medusa

```bash
medusa -h 192.168.56.101 -u msfadmin -P passwords.txt -M ftp -t 2 -f -v 6
```

### Resultado

O Medusa identificou uma combinação válida:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

A autenticação foi validada manualmente por meio do cliente FTP, que retornou `230 Login successful`.

### Evidência

![Resultado do teste FTP](evidencias/Captura_de_tela_20261220_180819.png)

## Análise e medidas de proteção

O teste demonstrou o risco do uso de credenciais padrão ou fracas.

Medidas recomendadas:

- Remover ou alterar credenciais padrão.
- Utilizar senhas fortes e exclusivas.
- Restringir o acesso ao serviço FTP.
- Monitorar tentativas de autenticação.
- Aplicar mecanismos de limitação de tentativas.
- Preferir protocolos seguros, como SFTP, quando aplicável.

## Teste 2 — Brute Force em aplicação web (DVWA)

### Configuração

- Aplicação: Damn Vulnerable Web Application (DVWA)
- Nível de segurança: Low
- Método HTTP: GET
- Ferramenta: Medusa
- Módulo: web-form

### Parâmetros identificados

- Usuário: `username`
- Senha: `password`
- Envio: `Login`
- Sessão: `PHPSESSID`

### Resultado

O Medusa identificou uma combinação válida de autenticação:

- **Usuário:** `admin`
- **Senha:** `password`

O resultado foi indicado pela mensagem `ACCOUNT FOUND`, confirmando que a aplicação aceitou as credenciais testadas.

### Evidência

![Resultado do força bruta](evidencias/Captura_de_tela_20261220_185101.png)

### Análise

O teste demonstrou como senhas fracas e ausência de mecanismos adequados de proteção contra tentativas automatizadas podem comprometer a autenticação de aplicações web.

Medidas de proteção incluem limitação de tentativas, atrasos progressivos, monitoramento de autenticação, senhas fortes e autenticação multifator.

## Teste 3 — Enumeração e Brute Force SMB

### Identificação do serviço

Foi realizada uma varredura para identificar serviços SMB:

```bash
nmap -sV -p 139,445 192.168.56.101
```

Foram identificadas as portas 139 e 445 abertas, executando Samba.

### Enumeração de usuários

Foi utilizada a ferramenta enum4linux:

```bash
enum4linux -U 192.168.56.101
```

A enumeração foi bem-sucedida, identificando 34 contas de usuário, incluindo `msfadmin`, `root`, `user` e `postgres`.

Também foi identificado que o servidor permitia sessões anônimas.

### Execução do Medusa

```bash
medusa -h 192.168.56.101 -u msfadmin -P passwords.txt -M smbnt -t 2 -f -v 6
```

### Resultado

O Medusa identificou uma combinação válida:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`
- **Serviço:** SMB
- **Resultado:** `SUCCESS (ADMIN$ - Access Allowed)`

O resultado confirmou autenticação válida e acesso ao compartilhamento administrativo `ADMIN$`.

### Evidência

![Resultado do força bruta](evidencias/Captura_de_tela_20261220_191714.png)

### Medidas de proteção

- Desabilitar enumeração anônima quando desnecessária.
- Utilizar senhas fortes e exclusivas.
- Restringir o acesso às portas SMB.
- Aplicar o princípio do menor privilégio.
- Monitorar tentativas de autenticação.
- Evitar exposição de compartilhamentos administrativos.

## Observação

Todos os testes foram realizados exclusivamente em máquinas virtuais próprias, dentro de uma rede isolada, para fins educacionais.
