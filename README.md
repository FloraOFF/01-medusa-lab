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

## Observação

Todos os testes foram realizados exclusivamente em máquinas virtuais próprias, dentro de uma rede isolada, para fins educacionais.
