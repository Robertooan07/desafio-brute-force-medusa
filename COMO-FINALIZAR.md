# Como finalizar e entregar este desafio

O repositório (README, comandos, wordlists, defesas) já está pronto. Falta só a parte prática. Quando tiver tempo e as VMs:

## Passos

1. **Laboratório:** VirtualBox com Kali Linux + Metasploitable 2, as duas em rede **Host-only**.
2. **Descobrir o alvo** (no Kali):
   ```bash
   nmap -sn 192.168.56.0/24
   ```
3. **Rodar o Medusa** (troque ALVO pelo IP do Metasploitable):
   ```bash
   medusa -h ALVO -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
   ```
   (repita com `-M ssh` e `-M smbnt`)
4. **Capturar evidências:** prints do nmap, do Medusa rodando e da linha `SUCCESS`. Salve em `evidencias/`.
5. **Preencher** o `RESULTADOS.md` com o que você obteve.
6. **Enviar ao GitHub:**
   ```bash
   git add -A
   git commit -m "Adiciona resultados e evidencias do laboratorio"
   git push
   ```
7. **Entregar na DIO:** abra o desafio "Simulando um Ataque de Brute Force... com Medusa e Kali Linux", clique em **Entregar Projeto**, cole:
   `https://github.com/Robertooan07/desafio-brute-force-medusa`
   marque o aceite e confirme.

## Se quiser que eu finalize por você

Depois de rodar o lab, me mande a saída do Medusa e os prints (ou só me diga que já deu push). Eu completo o `RESULTADOS.md`, organizo as evidências e faço a entrega na DIO, como fiz com o GuardAI e o Malware.
