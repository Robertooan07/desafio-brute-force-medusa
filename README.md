# Brute Force de Senhas com Medusa e Kali Linux 🔐

Laboratório de **teste de força bruta em ambiente autorizado**, feito como desafio do Bootcamp **Santander - Cibersegurança do Zero à Prática** (DIO).

O objetivo é **entender, na prática, por que senhas fracas são um risco** e como se defender delas. Todo o teste acontece em um laboratório isolado, montado para isso. O alvo é uma máquina virtual proposital e vulnerável (Metasploitable 2), nunca um sistema de terceiros.

> ⚠️ **Uso ético e legal.** Ataque de força bruta contra qualquer sistema sem autorização por escrito do dono é crime (no Brasil, Lei 12.737/2012 e a LGPD). Este material só se aplica ao seu próprio laboratório, em rede isolada. Veja a seção [Defesas](#defesas) — é a parte mais importante.

## O que é força bruta

Força bruta é tentar muitas combinações de usuário e senha até acertar. Quanto mais fraca e comum a senha, mais rápido ela cai. O **Medusa** é uma ferramenta que automatiza essas tentativas contra serviços de rede (FTP, SSH, SMB, etc.), testando uma lista de senhas para um ou mais usuários.

## O laboratório

| Componente | Papel | Rede |
|------------|-------|------|
| **Kali Linux** | Máquina atacante (onde roda o Medusa) | Host-only |
| **Metasploitable 2** | Alvo vulnerável de propósito | Host-only |

**Pontos obrigatórios de segurança do laboratório:**
- As duas VMs ficam em rede **host-only** (ou interna). Nunca em bridge/NAT com acesso à internet. Assim o alvo vulnerável não fica exposto.
- O Metasploitable 2 é feito para ser atacado em treino. Não o coloque em nenhuma rede real.
- Desligue o laboratório quando terminar.

### Montando

1. Instale o VirtualBox.
2. Importe a VM do **Kali Linux** (imagem oficial da Offensive Security).
3. Baixe e importe o **Metasploitable 2** (imagem oficial, da Rapid7/SourceForge).
4. Nas duas VMs, configure o adaptador de rede como **Host-only Adapter**.
5. Suba as duas e descubra o IP do alvo (no Kali):
   ```bash
   # descobre hosts ativos na rede host-only (ajuste a faixa à sua rede)
   nmap -sn 192.168.56.0/24
   ```
   Anote o IP do Metasploitable (aqui chamado de `ALVO`).

## Executando o teste com Medusa

As wordlists de exemplo estão em [`wordlists/`](wordlists/). Troque `ALVO` pelo IP do Metasploitable.

### Sintaxe do Medusa

```
medusa -h ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M <servico>
```
- `-h` alvo (ou `-H` para um arquivo com vários alvos)
- `-u` um usuário / `-U` arquivo de usuários
- `-p` uma senha / `-P` arquivo de senhas
- `-M` módulo do serviço (`ftp`, `ssh`, `smbnt`, ...)
- `-t` número de tentativas em paralelo (ex.: `-t 4`)
- `-f` para no primeiro acerto por host

### FTP

```bash
medusa -h ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
```

### SSH

```bash
medusa -h ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ssh -t 4
```

### SMB

```bash
medusa -h ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M smbnt -t 4
```

Quando o Medusa encontra um par válido, a linha vem marcada como `SUCCESS`. No Metasploitable 2, credenciais conhecidas como `msfadmin:msfadmin` costumam cair rápido — é exatamente o ponto: a senha é fraca e padrão.

## Registrando os resultados

Preencha o arquivo [`RESULTADOS.md`](RESULTADOS.md) com a sua execução e salve os prints em [`evidencias/`](evidencias/). Esse registro é o que a DIO avalia.

## Defesas

Encontrar a falha é só metade. A outra metade — e o objetivo real — é saber defender. Contra força bruta:

- **Senhas fortes e únicas.** Longas, aleatórias, sem padrão. Isso sozinho já inviabiliza a maioria dos ataques.
- **Bloqueio por tentativas.** Ferramentas como **fail2ban** bloqueiam o IP após X falhas de login.
- **Limite de taxa (rate limiting).** Atrasar ou limitar tentativas por minuto.
- **Autenticação por chave (SSH).** Desabilite login por senha no SSH e use chaves; ative MFA onde der.
- **Não usar credenciais padrão.** Troque todo usuário/senha de fábrica (foi o que derrubou o alvo).
- **Monitoramento.** Alertar sobre picos de falhas de autenticação.
- **Menor exposição.** Não exponha serviços à internet sem necessidade; use VPN/firewall.

## Estrutura do repositório

```
.
├── README.md              # este guia
├── RESULTADOS.md          # modelo para você preencher com a sua execução
├── wordlists/             # listas de exemplo para o laboratório
│   ├── usuarios.txt
│   └── senhas.txt
└── evidencias/            # seus prints da execução
    └── README.md
```

## Créditos

Desafio do Bootcamp Santander - Cibersegurança do Zero à Prática (DIO). Laboratório educacional e defensivo.
