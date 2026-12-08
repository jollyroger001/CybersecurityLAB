# 🛡️ CybersecurityLAB

**CybersecurityLAB** è una raccolta didattica di laboratori, script, configurazioni e documentazione dedicati alla sicurezza informatica, all'analisi delle vulnerabilità e alle tecniche di penetration testing.

> [!WARNING]
> Questo repository è destinato esclusivamente a esercitazioni autorizzate, ambienti isolati e formazione personale. Non utilizzare script o tecniche contro sistemi, reti o persone prive di autorizzazione esplicita.

## My contribution

Questo repository nasce da un fork di [N93403/cyber](https://github.com/N93403/cyber) ed è ora autonomo — l'attribuzione all'autore originale è mantenuta (vedi "Fonte originale" in fondo).

Il mio lavoro qui:
- Ho curato e organizzato i laboratori, l'indice e la documentazione.
- Nel novembre 2026 ho neutralizzato materiale sensibile committato per errore (chiavi private RSA e segreti condivisi di laboratorio) e aggiunto le relative regole di ignore.

Non ho scritto tutti i laboratori: gran parte del materiale proviene dal progetto originale.

## Indice dei laboratori

### Analisi vulnerabilità e sfruttamento

| Laboratorio | Contenuto |
|---|---|
| [ARP](./ARP/) | Laboratorio ARP, script Python e README dedicato |
| [Heartbleed-Attack-Lab](./Heartbleed-Attack-Lab/) | Configurazioni, script di attacco, tool di analisi, report e documentazione |
| [Heartbleed-Lab-Didattico](./Heartbleed-Lab-Didattico/) | Ambiente Docker vulnerabile/patched e relative istruzioni |
| [http](./http/) | Laboratorio HTTP/MITM con Vagrant, Bettercap e Wireshark |
| [mitm-lab](./mitm-lab/) | Materiale didattico, script e diagrammi per MITM |
| [RSA-OAEP decryption on a server](./RSA-OAEP%20decryption%20on%20a%20server/) | Esempio client/server e scambio di ciphertext RSA-OAEP |

### Fuzzing e concolic execution

| Laboratorio | Contenuto |
|---|---|
| [Concolic](./Concolic/) | Esempio C, solver Python e istruzioni Make |
| [Fuzz_SMTP](./Fuzz_SMTP/) | Template SMTP Spike/SPK e README |
| [Fuzzing-Ethical-Hacking-Lab](./Fuzzing-Ethical-Hacking-Lab/) | AFL, Heartbleed, SMTP, analisi, teoria e installazione dei tool |
| [FuzzingPythonAFL](./FuzzingPythonAFL/) | Harness Python, seed di test e script AFL |

### Malware, ransomware e analisi software

| Laboratorio | Contenuto |
|---|---|
| [malware-analysis](./malware-analysis/) | Analizzatori statici/dinamici, report, test e guide VM |
| [Ransomware-Hybrid-VM-Sim](./Ransomware-Hybrid-VM-Sim/) | Simulazione separata tra server attaccante e client vittima |
| [encoder-analysis](./encoder-analysis/) | Encoder XOR, generazione payload e script di analisi |

### Rete, botnet e servizi

| Laboratorio | Contenuto |
|---|---|
| [BotNet](./BotNet/) | Client bot e server C2 didattici |
| [Didactic-Python-Chat-Server](./Didactic-Python-Chat-Server/) | Server e client chat Python didattici |
| [cybersecurity-dos-lab](./cybersecurity-dos-lab/) | Configurazioni, monitoraggio, test di connettività e scenari botnet/DoS |

### Red team e framework offensivi

| Laboratorio | Contenuto |
|---|---|
| [Meterpreter-RedTeam](./Meterpreter-RedTeam/) | Comandi, cheat sheet, scenari, script RC e considerazioni OPSEC |
| [caldera-red-team](./caldera-red-team/) | Distribuzione CALDERA, configurazioni VM e script |
| [metasploit-play-with-docker](./metasploit-play-with-docker/) | Esercizi Metasploit con Docker |

### OSINT e test web

| Laboratorio | Contenuto |
|---|---|
| [discover-osint](./discover-osint/) | Configurazioni, esercizi, script e guide OSINT |
| [discover-osint-penetration-test](./discover-osint-penetration-test/) | Documentazione di un laboratorio di penetration test OSINT |
| [webvm-burp-lab](./webvm-burp-lab/) | Esempi SQLi, XSS, Intruder, pfSense e utility Burp/Vm |

### Crittografia e autenticazione

| Laboratorio | Contenuto |
|---|---|
| [mTLS-DH-CyberLab](./mTLS-DH-CyberLab/) | Certificati, client/server TLS reciproco e scambio Diffie-Hellman |

## Struttura convenzionale

Ogni laboratorio può contenere:

- `README.md` — descrizione, requisiti e istruzioni;
- `docs/` — teoria e guide;
- `scripts/` — strumenti e automazioni;
- `config/` o `setup/` — configurazioni e certificati di laboratorio;
- `tests/` — verifiche e test;
- `results/` o `reports/` — risultati generati o template di report.

## Requisiti comuni

I requisiti dipendono dal laboratorio. Tra i più frequenti:

- Linux o Kali Linux;
- Python 3 e Bash;
- Docker o Docker Compose;
- Vagrant e VirtualBox o altri hypervisor;
- AFL, Spike, Metasploit, CALDERA o altri strumenti indicati nei README specifici.

Consultare sempre il README dentro ogni cartella prima dell'esecuzione.

## Note sulla sicurezza

- Tenere i laboratori su VM isolate o reti prive di connessione esterna.
- Non inserire chiavi API, token, password o chiavi private reali.
- Proteggere i file con informazioni sensibili e rimuoverli dagli ambienti condivisi.
- Salvare i risultati generati separatamente dal codice sorgente.

## Indice generale

Per una panoramica dei contenuti del corso consulta [COURSE_OVERVIEW.md](./COURSE_OVERVIEW.md).
Per indicazioni etiche consulta [Disclaimer](./Disclaimer).

## Fonte originale

Questo repository nasce da un fork del progetto [N93403/cyber](https://github.com/N93403/cyber) ed è ora autonomo.
