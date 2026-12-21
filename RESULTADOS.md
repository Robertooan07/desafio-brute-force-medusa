# Resultados da execução

> **Status: execução do laboratório pendente.** A documentação (metodologia, comandos, wordlists e defesas) está completa no [README](README.md). Esta seção será preenchida com a execução real do Medusa nas VMs e as evidências. Veja [COMO-FINALIZAR.md](COMO-FINALIZAR.md).
>
> Preencha com a sua execução no laboratório. As partes entre `< >` são para você substituir.

## Ambiente

- Atacante: Kali Linux `< versão >`
- Alvo: Metasploitable 2, IP `< ex.: 192.168.56.101 >`
- Rede: Host-only
- Data do teste: `< data >`

## Serviços testados

| Serviço | Comando usado | Resultado |
|---------|---------------|-----------|
| FTP | `medusa -h ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp` | `< achou? qual par? >` |
| SSH | `medusa -h ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ssh` | `< ... >` |
| SMB | `medusa -h ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M smbnt` | `< ... >` |

## Credenciais encontradas

| Usuário | Senha | Serviço |
|---------|-------|---------|
| `< ex.: msfadmin >` | `< ex.: msfadmin >` | `< ex.: FTP/SSH >` |

## Saída do Medusa (cole aqui o trecho com o SUCCESS)

```
< cole aqui a linha ACCOUNT FOUND / SUCCESS >
```

## O que aprendi

`< 2 a 4 linhas: por que a senha caiu tão rápido e quais defesas você aplicaria. >`
