# SSH, SFTP e SCP

Três formas de usar o protocolo SSH, que é a versão **criptografada e segura** de acesso remoto (substituiu o Telnet). Roda por padrão na **porta 22/tcp**.

## SSH — acesso remoto ao terminal

Só permite executar comandos na outra máquina, não serve para transferir arquivos diretamente.

```bash
ssh usuario@IP_DO_ALVO
```

## SFTP — transferência de arquivos via SSH

Funciona de forma parecida com o FTP comum, mas com toda a comunicação criptografada.

```bash
sftp usuario@IP_DO_ALVO
sftp> ls
sftp> get nome_do_arquivo
```

## SCP — cópia direta de arquivos via SSH

Não abre uma sessão interativa — copia o arquivo direto, rodado no seu próprio terminal (fora de qualquer sessão remota).

```bash
scp usuario@IP_DO_ALVO:/caminho/do/arquivo .
```

- O `.` no final baixa o arquivo para a pasta atual do seu terminal.

## Resumo comparativo

| Protocolo | Porta | Função | Criptografado |
|---|---|---|---|
| Telnet | 23 | Terminal remoto | ❌ Não |
| FTP | 21 | Transferência de arquivos | ❌ Não |
| SSH | 22 | Terminal remoto | ✅ Sim |
| SFTP | 22 | Transferência de arquivos | ✅ Sim |
| SCP | 22 | Cópia direta de arquivos | ✅ Sim |
