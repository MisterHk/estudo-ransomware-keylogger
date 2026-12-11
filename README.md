<h1 align="center">🦠 Estudo de Malware: Ransomware & Keylogger</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Tema-Malware_Analysis-E63946?style=for-the-badge" alt="Malware"/>
  <img src="https://img.shields.io/badge/Abordagem-Defensiva-2A9D8F?style=for-the-badge" alt="Defensiva"/>
  <img src="https://img.shields.io/badge/Foco-Detecção_e_Mitigação-2aa5ff?style=for-the-badge" alt="Detecção"/>
  <img src="https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge" alt="Status"/>
</p>

<p align="center">
  Estudo técnico e <b>defensivo</b> sobre duas das ameaças mais comuns — <b>ransomware</b> e <b>keylogger</b> — cobrindo como funcionam, seus vetores de ataque, indicadores de comprometimento (IoCs), técnicas de detecção e medidas de mitigação.
</p>

> ⚠️ **Aviso:** Este material tem finalidade **exclusivamente educacional e defensiva**. Não contém código malicioso funcional. O objetivo é compreender as ameaças para saber **detectá-las e preveni-las** — a função de um profissional de segurança.

---

## 📑 Índice
- [Objetivos](#-objetivos)
- [1. Ransomware](#1-ransomware)
- [2. Keylogger](#2-keylogger)
- [3. Análise Segura em Laboratório](#3-análise-segura-em-laboratório)
- [4. Quadro Comparativo](#4-quadro-comparativo)
- [Conclusão](#-conclusão)
- [Referências](#-referências)

---

## 🎯 Objetivos

- Compreender o funcionamento de **ransomware** e **keylogger**;
- Reconhecer seus **vetores de ataque** e **indicadores de comprometimento**;
- Conhecer técnicas de **detecção** e **mitigação** de cada ameaça;
- Entender como **analisar malware com segurança** em ambiente isolado.

---

## 1. Ransomware

### O que é
Malware que **cifra (criptografa) os arquivos** da vítima — ou bloqueia o sistema — e exige **resgate** (geralmente em criptomoeda) para liberar o acesso. Variantes modernas praticam **dupla extorsão**: além de cifrar, roubam os dados e ameaçam vazá-los.

### Como funciona (fases típicas)
1. **Infecção** — chega por e-mail de phishing, anexo malicioso, link, RDP exposto ou exploração de vulnerabilidade.
2. **Execução e persistência** — se instala e garante que vai rodar de novo (chaves de registro, tarefas agendadas).
3. **Reconhecimento** — mapeia arquivos, unidades de rede e backups.
4. **Sabotagem de recuperação** — apaga *shadow copies* e backups para impedir restauração.
5. **Criptografia** — cifra os arquivos (documentos, fotos, bancos de dados).
6. **Extorsão** — exibe a nota de resgate com as instruções de pagamento.

### Vetores de ataque mais comuns
- Phishing com anexo/macro malicioso
- RDP (porta 3389) exposto com senha fraca
- Exploração de vulnerabilidades não corrigidas
- Downloads e software pirata

### 🔎 Indicadores de Comprometimento (IoCs)
- Extensões de arquivo estranhas em massa (ex.: `.locked`, `.crypt`)
- Arquivos de nota de resgate (ex.: `README_DECRYPT.txt`) em várias pastas
- Pico anormal de atividade de disco / CPU
- Comandos de exclusão de *shadow copies* (`vssadmin delete shadows`)
- Conexões a domínios/IPs suspeitos (C2)

### 🛡️ Detecção
- **EDR/Antivírus** com análise comportamental (detecta cifragem em massa)
- Monitoramento de **entropia** dos arquivos (arquivos cifrados têm alta entropia)
- Alertas para exclusão de backups e *shadow copies*
- Regras no SIEM para criação massiva/renomeação de arquivos

### 🧯 Mitigação e Prevenção
- **Backups** offline e testados (regra 3-2-1)
- **Patches** em dia (sistema e aplicações)
- **Princípio do menor privilégio** e segmentação de rede
- **MFA** e fechamento/VPN para RDP
- Treinamento anti-phishing dos usuários
- Bloqueio de macros em documentos vindos da internet

---

## 2. Keylogger

### O que é
Ferramenta que **registra as teclas digitadas** pela vítima, capturando senhas, mensagens e dados sensíveis. Pode ser **software** (programa instalado) ou **hardware** (dispositivo físico entre o teclado e o PC).

### Como funciona (conceito)
No nível de software, um keylogger normalmente se "pendura" no fluxo de entrada do teclado do sistema operacional para receber cada tecla pressionada antes dela chegar ao aplicativo. Os dados capturados são salvos localmente e/ou **exfiltrados** (enviados para o atacante por e-mail, FTP ou um servidor C2).

> ℹ️ *Nota técnica (defensiva):* no Windows, essa interceptação costuma usar APIs públicas do sistema como `SetWindowsHookEx` ou `GetAsyncKeyState` — conhecê-las ajuda na **detecção**, não na criação.

### Tipos
| Tipo | Descrição |
|---|---|
| Software (user-mode) | Programa comum que captura teclas; mais fácil de detectar |
| Software (kernel/rootkit) | Opera em nível baixo; mais furtivo e perigoso |
| Hardware | Dispositivo físico; invisível ao antivírus |

### 🔎 Indicadores de Comprometimento (IoCs)
- Processo desconhecido rodando em segundo plano
- Arquivos de log crescendo em pastas temporárias
- Conexões de saída estranhas (exfiltração)
- Dispositivo físico desconhecido conectado ao teclado/USB
- Lentidão ou travamentos de digitação

### 🛡️ Detecção
- **Antivírus/EDR** atualizado
- Monitoramento de **processos** e **conexões de rede** (ex.: `netstat`, Process Explorer)
- Inspeção de itens de inicialização e tarefas agendadas
- Verificação física das portas USB/teclado (para keyloggers de hardware)

### 🧯 Mitigação e Prevenção
- **Autenticação multifator (MFA)** — mesmo com a senha capturada, o acesso é barrado
- Gerenciador de senhas (preenchimento automático reduz digitação)
- Manter SO e antivírus atualizados
- Não instalar software de fonte não confiável
- Teclado virtual para dados críticos (defesa parcial)
- Inspeção física de equipamentos compartilhados

---

## 3. Análise Segura em Laboratório

Para estudar malware **sem risco**, usa-se um ambiente isolado:

- **Máquina virtual** dedicada (VirtualBox/VMware) com *snapshots* para reverter
- **Rede isolada** (host-only) ou totalmente desconectada da internet
- Ferramentas de **análise estática** (sem executar): `strings`, `PEStudio`, hashes
- Ferramentas de **análise dinâmica** (comportamento): Process Monitor, Wireshark, Regshot
- Nunca analisar amostra real na máquina principal ou na rede de produção

> Este estudo foi conduzido de forma **conceitual e defensiva**, sem execução de amostras reais.

---

## 4. Quadro Comparativo

| Aspecto | Ransomware | Keylogger |
|---|---|---|
| Objetivo | Extorsão (cifrar/bloquear dados) | Roubo de credenciais/dados |
| Visibilidade | Barulhento (a vítima percebe) | Furtivo (passa despercebido) |
| Impacto | Indisponibilidade + vazamento | Comprometimento de contas |
| Defesa-chave | Backup + patch + segmentação | MFA + antivírus + boas práticas |

---

## ✅ Conclusão

Com este estudo, entendi que ransomware e keylogger, apesar de terem objetivos diferentes — um busca extorsão cifrando os dados, o outro rouba informações de forma silenciosa — compartilham um ponto em comum: exploram falhas de configuração e descuidos do usuário para agir.

Percebi que o papel do profissional de segurança não é só conhecer o ataque, mas saber **detectá-lo e preveni-lo**. Medidas relativamente simples reduzem drasticamente o risco: backups offline e testados contra ransomware, e autenticação multifator (MFA) contra keyloggers, somadas a sistemas atualizados, antivírus/EDR e conscientização dos usuários.

Mais do que a ferramenta em si, o que fica é a mentalidade defensiva: entender a ameaça a fundo é o primeiro passo para se proteger dela.

---

## 📚 Referências

- [CISA – Stop Ransomware](https://www.cisa.gov/stopransomware)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP](https://owasp.org/)
- [Kali Linux – Documentação Oficial](https://www.kali.org/)

---

> Projeto desenvolvido por **Edison Trajano (MisterHk)** como parte do desafio da **DIO (Digital Innovation One)**.
>
> 🤖 Documentação estruturada com o apoio do **Claude (Anthropic)**.
