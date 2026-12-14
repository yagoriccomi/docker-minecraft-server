# 🎮 Servidor de Minecraft Descentralizado (P2P)

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](compose.yaml)
[![Minecraft](https://img.shields.io/badge/Minecraft-26.3-62B47A?logo=minecraft&logoColor=white)](#-o-que-alterar--e-para-quê)
[![Syncthing](https://img.shields.io/badge/Sync-Syncthing-0891D1?logo=syncthing&logoColor=white)](https://syncthing.net/)
[![Tailscale](https://img.shields.io/badge/VPN-Tailscale-242424?logo=tailscale&logoColor=white)](https://tailscale.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#)

Servidor de Minecraft **Java** rodando em **Docker**, com o mapa sincronizado entre
amigos via **Syncthing** sobre uma rede **Tailscale** (VPN mesh). Sem hospedagem paga,
sem abrir portas no roteador: cada um hospeda na sua vez, e o mundo "viaja" junto.

> **Ideia central:** só **uma** pessoa roda o servidor por vez. Enquanto ele está no ar, o mapa
> é sincronizado com os outros PCs **a cada 30 min**; ao terminar, o Syncthing envia a versão
> final para o outro jogador, que assume na próxima sessão.

---

## 📑 Índice

- [✨ Recursos](#-recursos)
- [🧩 Como funciona](#-como-funciona)
- [✅ Pré-requisitos](#-pré-requisitos)
- [🚀 Instalação (em qualquer PC)](#-instalação-em-qualquer-pc)
  - [🥇 Fluxo A — Primeiro PC](#-fluxo-a--primeiro-pc)
  - [🤝 Fluxo B — PC adicional](#-fluxo-b--pc-adicional)
- [🕹️ Como usar — o painel menu.bat](#️-como-usar--o-painel-menubat)
  - [📥 Importar um mundo existente](#-importar-um-mundo-existente)
  - [🔗 Sincronizar com um amigo](#-sincronizar-com-um-amigo-syncthing)
  - [🔄 Ciclo de revezamento](#-ciclo-de-revezamento-importante)
  - [🛟 Sync automático, backup diário e recuperação](#-sync-automático-backup-diário-e-recuperação)
  - [🧱 Resiliência: dois stacks Docker](#-resiliência-por-que-são-dois-stacks-docker)
  - [🔒 Syncthing sempre no ar (guardião)](#-syncthing-sempre-no-ar-guardião)
  - [🪶 Syncthing sem Docker (serviço do Windows)](#-syncthing-sem-docker-serviço-do-windows)
  - [📡 Vigia de rede e trava do host](#-vigia-de-rede-e-trava-do-host)
  - [⚙️ Configuração local (.env)](#️-configuração-local-env)
  - [🤖 Bot AFK (farms que precisam de jogador)](#-bot-afk-farms-que-precisam-de-jogador)
  - [⬆️ Atualizando da v1.0.0](#️-atualizando-da-v100)
- [🔧 O que alterar — e para quê](#-o-que-alterar--e-para-quê)
- [🧾 Captura de erros / diagnóstico](#-captura-de-erros--diagnóstico)
- [📂 Estrutura do projeto](#-estrutura-do-projeto)
- [📜 Licença](#-licença)

---

## ✨ Recursos

- 🐳 **Docker Compose** — sobe Minecraft + Syncthing com um comando.
- 🔁 **Sincronização P2P** do mundo via Syncthing (só a pasta de dados é compartilhada) — **a cada 30 min**
  com o servidor no ar, sempre com o mundo "congelado" (nada de arquivo gravado pela metade).
- 🖥️ **Painel `menu.bat`** — interface de console para iniciar, parar, status, logs, console RCON e backup.
- 💾 **Backup em `.zip`** — **automático todo dia às 22:00** (guarda os 3 mais recentes) ou manual em um
  clique, sem precisar parar o servidor.
- 🛑 **Anti split-brain** — o servidor **não sobe** se outro PC já está com ele (mesmo que esse PC
  tenha caído da rede), e um **vigia de rede** desliga o servidor do host que ficou sem internet e
  religa quando a rede volta.
- 🪶 **Syncthing sem Docker (opcional)** — como **serviço do Windows** (opção **`N`**): quem não está
  hospedando não precisa deixar o Docker/WSL ligado comendo RAM só para receber o mapa.
- 🧾 **Captura de erros** — cada ação registra sucesso/falha em `logs/menu.log`.
- 📦 **Portável** — os scripts detectam a própria pasta; funciona em **qualquer PC / qualquer letra de disco**.

---

## 🧩 Como funciona

```
   PC do Jogador 1  <──────── Tailscale (VPN) ────────>  PC do Jogador 2
   ┌───────────────┐                                     ┌───────────────┐
   │  Docker        │      Syncthing sincroniza          │  Docker        │
   │  ├─ Minecraft  │  <=====  a pasta ./data  =====>     │  ├─ Minecraft  │
   │  └─ Syncthing  │                                     │  └─ Syncthing  │
   └───────────────┘                                     └───────────────┘
     (ATIVO jogando)                                       (STANDBY recebendo)
```

Regra de ouro (anti "split-brain"/corrupção): **apenas um host roda o Minecraft por vez.**

> 🪶 Com a opção **`N`**, o Syncthing sai do Docker e vira um **serviço do Windows**: aí o Docker só
> fica aberto no PC **ATIVO** — o PC em STANDBY recebe o mapa sem Docker nenhum.

---

## ✅ Pré-requisitos

| Ferramenta | Para quê | Link |
|-----------|----------|------|
| **Docker Desktop** | Rodar os contêineres | https://www.docker.com/products/docker-desktop/ |
| **Tailscale** | Rede P2P entre os PCs | https://tailscale.com/ |
| **Git** | Clonar o repo e baixar atualizações (opção `U`) | https://git-scm.com/ |

> 💡 **Atalho:** já tem o projeto na mão? A opção **`X`** do menu baixa e instala **Docker,
> Git e Tailscale** automaticamente (via `winget`) e ainda agenda o sync (30 min) e o backup diário (22:00).

> Windows: o Docker Desktop usa o backend **WSL 2** (o instalador cuida disso).

---

## 🚀 Instalação (em qualquer PC)

1. **Instale** o Docker Desktop e o Tailscale, e faça login no Tailscale.
2. **Clone** este repositório na pasta que quiser (ex.: `D:\Server-Minecraft`):
   ```bash
   git clone https://github.com/yagoriccomi/docker-minecraft-server.git
   ```
   > Não usa Git? Baixe o ZIP pelo GitHub e extraia.
3. **Aceite o EULA da Minecraft:** já está definido em `compose.yaml` (`EULA: "TRUE"`).
   Ao usar, você concorda com o https://www.minecraft.net/eula.
4. **Inicie:** dê um duplo clique em **`menu.bat`** e escolha a opção **[1] Jogar**.
   - Na 1ª vez o Docker baixa as imagens e o servidor (~alguns minutos).
   - A pasta `data/` (mapa/config) é criada automaticamente.

Pronto! O servidor sobe em `localhost:25565` e o painel do Syncthing em `http://localhost:8384`.

> 💡 **Portabilidade:** o `menu.bat` descobre sozinho a pasta onde está (`%~dp0`).
> Você **não** precisa editar caminhos ao mudar de PC ou de disco.

---

### 🥇 Fluxo A — Primeiro PC
Você tem o mundo e vai hospedar. **Todo o roteiro está no menu: opção `P` → `[1]`**, que confere
cada pré-requisito e mostra o que falta.

1. **Dependências** — duplo clique em `menu.bat` → opção **`X`**. Instala Docker, Git e Tailscale
   e configura o salvamento automático de 30 min.
2. **Entre no Tailscale** (app ou `tailscale up`). É a rede por onde os amigos vão conectar.
3. **Abra o assistente** — opção **`P`** → **`[1] Este é o PRIMEIRO PC`**. Ele valida tudo acima.
4. **Traga seu mundo** — opção **`!`** (Importar mundo). Aponte a pasta do save (a que contém
   `level.dat`). Ele faz backup do que existir, copia e migra os UUIDs para modo offline.
5. **Compartilhe sua identidade** — assistente **`P`** → **`[3]`** mostra seu **Device ID** do
   Syncthing e seu **IP Tailscale**. Envie os dois para os amigos.
6. **Pareie** — assistente **`P`** → **`[4]`** e cole o Device ID de cada amigo.
7. **Suba o servidor** — opção **`1`**. Os amigos entram em `SEU-IP-TAILSCALE:25565`.
8. **Ao terminar** — opção **`2`** e aguarde o sync ficar `Up to Date` antes de desligar o PC.

### 🤝 Fluxo B — PC adicional
Alguém já tem o mundo e você vai se conectar. **Roteiro no menu: opção `P` → `[2]`.**

1. **Instale o Tailscale** e entre na **mesma rede** do primeiro PC.
2. **Clone o projeto** e rode `menu.bat` → opção **`X`** (dependências).
3. **Abra o assistente** — opção **`P`** → **`[2] Este é um PC ADICIONAL`**.
4. **Troque os Device IDs** — assistente **`P`** → **`[4]`**, cole o ID do dono do mundo; ele faz o
   mesmo com o seu (que aparece em **`P`** → **`[3]`**).
5. **Aguarde o mapa chegar a 100%.** O assistente mostra o progresso e quanto falta. Pode demorar —
   o mundo tem vários GB.
6. ⛔ **Não use a opção `1` antes de 100%.** Subir o servidor com o mapa incompleto cria uma versão
   paralela do mundo e gera **conflito (split-brain)**. Enquanto sincroniza, **entre no servidor do
   outro jogador** pelo IP Tailscale dele.
7. **Quando for sua vez de hospedar:** o outro roda a opção **`2`** e espera o sync terminar; só
   então você roda a opção **`1`**. Nunca os dois ao mesmo tempo.

---

## 🕹️ Como usar — o painel `menu.bat`

| Opção | O que faz |
|-------|-----------|
| **1 · Jogar** | Antes de subir, confere a rede deste PC, **se outro PC já está hospedando** (mostra quem, o IP e os jogadores) e se o mapa já chegou todo — em qualquer desses casos **não sobe**. Se a [trava do host](#-vigia-de-rede-e-trava-do-host) diz que outro PC é o host mas ele sumiu da rede, só sobe digitando `ASSUMIR`. Abre o Docker Desktop se estiver fechado, garante o Syncthing no ar, limpa conflitos, grava a trava e sobe o servidor. |
| **2 · Parar / passar a vez** | Encerramento limpo do Minecraft (use **antes do handoff**), **envia o save final** pelo Syncthing e mostra quanto falta para cada PC conectado. Com o Syncthing como serviço (opção **`N`**), **pergunta** se pode fechar o Docker Desktop para liberar a RAM (nem pergunta se houver outros containers rodando). |
| **3 · Status** | Contêineres dos **dois stacks**, saúde do Minecraft e **% de sincronização** de cada PC conectado (pelo nome). |
| **4 · Diagnóstico de erros** | Daemon, estado/saúde dos contêineres, erros nos logs e no Syncthing, **se o servidor já está ativo em outro host do Tailscale** (com IP) e o estado das tarefas de sync/backup. |
| **5 · Backup** | Backup manual em `backups/world_backup_AAAAMMDD_HHmmss.zip`, com o servidor ligado ou não (o mundo é congelado só durante a cópia). Nunca é apagado automaticamente. |
| **6 · Logs** | Logs de **onde o servidor estiver**: deste PC (container) ou de **outro PC** — neste caso, a cópia do `latest.log` que chega pelo Syncthing, dizendo de quem é e se a cópia está em dia. ENTER atualiza. |
| **7 · Console (RCON)** | Console para digitar comandos no servidor (`list`, `seed`, `op`, etc). |
| **8 · Painel Syncthing** | Abre `http://localhost:8384` no navegador. |
| **S · Syncthing: ligar/desligar** | O Syncthing é mantido **sempre no ar** por um guardião. Esta é a **única** forma de desligá-lo de propósito (pede para digitar `DESLIGAR`). Religa pela mesma opção — ou automaticamente ao **Jogar**. |
| **N · Syncthing: instalar/atualizar** | Instala, atualiza, **repara o caminho** ou remove o Syncthing como **serviço do Windows** (pede admin). Detalhes em [Syncthing sem Docker](#-syncthing-sem-docker-serviço-do-windows). |
| **9 · Reiniciar** | Reinicia só o Minecraft. |
| **X · Instalar dependências** | Baixa e instala **Docker, Git e Tailscale** (via `winget`) e agenda o sync e o backup diário (igual à opção `A`). |
| **A · Agendar sync/backup/vigia** | Só agenda as tarefas: **sync a cada 30 min**, **backup diário às 22:00** (guarda 3) e o **vigia de rede** (a cada 1 min). Não reinstala nada. |
| **V · Versão do Minecraft** | Lista as **releases oficiais** direto do manifest da Mojang (snapshots e pré-releases ficam de fora) e troca a `VERSION` do `compose.yaml`. Avisa se a troca é subida (converte o mapa, **irreversível**) ou descida (o mundo convertido **não abre** numa versão anterior), oferece backup antes e pode recriar o servidor na hora. |
| **D · Dificuldade do mundo** | Escolhe entre Pacífico, Fácil, Normal e Difícil. Grava no `data/server.properties`, que o Syncthing leva para os outros PCs (sem git), e aplica **na hora** se o servidor estiver neste PC. Se estiver em outro PC, mostra o comando para rodar no console de lá — ou vale no próximo início. |
| **M · Memória do servidor** | Detecta a RAM do PC e sugere 25% dela (piso 2 GB, teto 32 GB: PC de 8 GB → 2 GB, 64 GB → 16 GB, 128 GB+ → 32 GB). Grava `MC_MEMORY` no `.env` local — cada PC tem o seu valor. Com o servidor no ar, oferece recriar o container para aplicar (a opção `9` **não** aplica, pois `docker restart` não relê o `.env`). |
| **R · Distâncias** | Troca a distância de **visão** (chunks enviados a cada jogador: mais rede e RAM) e a de **simulação** (chunks que rodam em volta de cada jogador e do bot: mobs, plantas, farms, ou seja, CPU). Grava `MC_VIEW_DISTANCE` e `MC_SIMULATION_DISTANCE` no `.env` local e mostra o tempo por tick atual para ajudar a decidir. Recomendado: visão 10 a 12, simulação 8 a 10. Como a `M`, oferece recriar o servidor para aplicar. |
| **F · Áreas forçadas** | Liga ou desliga **todas** as áreas com `/forceload` sem perder nada: ao desligar, guarda a lista em `data/forceload-cadastro.json` (o Syncthing leva aos outros PCs) e só então tira as áreas; ao ligar, junta o que está ativo com o cadastro e recoloca tudo. O estado deste PC fica em `MC_FORCELOAD` no `.env` e é aplicado pelo **`1`** quando o servidor fica pronto. **Cadastrar** área nova é pelo console (**`7`**): `forceload add x1 z1 x2 z2`. |
| **B · Bot AFK** | Liga/desliga o "jogador" parado nas farms que só funcionam com alguém por perto e testa se a biblioteca do bot entra na versão do servidor. Detalhes em [Bot AFK](#-bot-afk-farms-que-precisam-de-jogador). |
| **U · Atualizar projeto** | `git pull` — baixa a versão mais recente do projeto no GitHub. Vindo da v1.0.0, o menu **migra os containers sozinho** na próxima abertura (veja *Atualizando da v1.0.0*). |
| **P · Primeiros passos** | **Assistente guiado**: instalar do zero (1º PC) ou conectar um PC adicional, ver seu Device ID e parear com um amigo. |
| **! · Importar mundo** | ⚠️ Importa um mundo externo (**substitui** o atual, com backup) e migra os UUIDs dos jogadores. |
| **K · Remover container** | ⚠️ `down` do stack do jogo. **O Syncthing não é afetado** — roda separado (serviço do Windows ou stack próprio). |
| **0 · Sair** | Fecha o painel. |

> 🎨 O painel mostra um **cabeçalho ao vivo** — **quem está hospedando** na rede Tailscale (com IP e
> jogadores online), o estado da replicação, os amigos conectados no sync e a **versão configurada** — e separa as ações
> em *Dia a dia*, *Ferramentas*, *Manutenção* e **Zona de risco**. As duas ações destrutivas usam
> as teclas **`!`** e **`K`** de propósito — ficam longe dos números do dia a dia, para não
> serem acionadas sem querer.

### 📥 Importar um mundo existente
Traga um mundo de outra instalação (ex.: seu single-player do MultiMC/`.minecraft`) para o servidor:

1. No painel, escolha **`!`**. O Minecraft é parado automaticamente.
2. Cole o **caminho da pasta do mundo** (a que contém o `level.dat`), ex.:
   `C:\Users\voce\AppData\Roaming\.minecraft\saves\MeuMundo`.
3. Confirme. O script:
   - 💾 faz um **backup `.zip`** do mundo atual em `backups/` (`world_antes_import_*.zip`);
   - 📦 copia o mundo novo para `data/world` (com verificação de integridade);
   - 👤 pergunta se quer **migrar os jogadores de UUID online→offline** — necessário quando
     `ONLINE_MODE=FALSE`, senão os jogadores entram com **inventário vazio**.
4. Para a migração de jogadores, o script busca o `usercache.json` (fonte dos apelidos) na raiz
   da instalação de origem; se não achar, ele pede o caminho.

> **Por que a migração de UUID?** Com o servidor em modo offline, o UUID de cada jogador passa a ser
> derivado do apelido (`MD5("OfflinePlayer:"+nick)`). Os arquivos do mundo antigo estão nos UUIDs
> antigos (online), então precisam ser renomeados para os novos (offline) — é isso que a opção faz.

### 🔗 Sincronizar com um amigo (Syncthing)
1. Abra o painel do Syncthing (opção **8**) — ou use o assistente **`P`** → **`[4]`**, que faz o pareamento para você.
2. **Add Remote Device** → cole o **Device ID** do seu amigo (e ele adiciona o seu).
3. Compartilhe **apenas** a pasta `minecraft-data` (a pasta `./data`).
4. Garanta que **ambos estejam online no Tailscale**. Dica: em *Advanced → Addresses*,
   fixe o endereço do outro como `tcp://<IP-Tailscale-dele>:22000` para conexão direta.

### 🔄 Ciclo de revezamento (IMPORTANTE)
- **Host ativo termina de jogar:** opção **2 (Parar / passar a vez)**. Ela envia o save final e espera os
  PCs conectados receberem tudo. Se algum aparecer como `offline`, deixe o PC ligado até ele conectar
  (a opção **3** mostra quanto cada PC já tem) **antes de desligar**.
- **O outro só então** dá **[1] Jogar** no PC dele. Nunca dois rodando o Minecraft ao mesmo tempo —
  o menu garante isso: enquanto a trava do host estiver com o outro PC, a opção **1** não sobe.

### 🛟 Sync automático, backup diário e recuperação

A opção **`A`** (ou a **`X`**) cria três tarefas no Agendador de Tarefas do Windows. Elas rodam
escondidas (sem janela) e foram feitas para o servidor **ligado 24/7**:

| Tarefa | Quando | O que faz |
|--------|--------|-----------|
| `MinecraftP2P-Sync` | a cada 30 min (minutos :15 e :45) | Congela o mundo, sincroniza o mapa com os outros PCs e descongela. |
| `MinecraftP2P-Backup` | todo dia às 22:00 | Gera `backups/world_diario_AAAAMMDD_HHmmss.zip` e guarda só os **3 mais recentes**. |
| `MinecraftP2P-NetGuard` | a cada 1 min | [Vigia de rede](#-vigia-de-rede-e-trava-do-host): para o servidor se a rede cair e religa quando ela volta. |

- **Por que "congelar" o mundo?** Com o servidor no ar, o Minecraft grava os arquivos de região o tempo
  todo, e copiar ou sincronizar nessa hora pega arquivos pela metade. Por isso cada ciclo faz `save-off` +
  `save-all flush` (tudo gravado, nenhuma escrita nova), lê a pasta e depois dá `save-on`. Quem está
  jogando **não percebe nada**. O sync congela por uns 10–40 s (ou até 2 min, se um PC conectado ainda
  estiver recebendo — o que faltar segue em segundo plano); o backup, por cerca de 1 min num mapa de ~2 GB. Sync e backup nunca rodam juntos.
- **Syncthing em modo agendado:** no PC com as tarefas, o *watcher* do Syncthing fica **desligado** e o
  rescan periódico zerado: só a tarefa de sync manda escanear (o ajuste é feito sozinho no 1º ciclo).
  Sem a tarefa, o watcher fica ligado. Os **logs** do servidor (data/logs) não esperam o ciclo: o
  guardião os envia a cada 5 min, para os outros PCs acompanharem pela opção **6**.
  Entre um ciclo e outro o painel pode mostrar `Up to Date` com mudanças ainda não enviadas. Para desfazer
  (remove as tarefas e religa o watcher):
  ```powershell
  powershell -ExecutionPolicy Bypass -File scripts\install-tasks.ps1 -Remove
  ```
- **Queda de energia:** o sync também grava o mundo em disco (`save-all flush`) a cada 30 min, então num
  desligamento abrupto perde-se **no máximo ~30 min** de progresso.
- **Auto-restart após queda de energia** — o serviço `mc` usa `restart: unless-stopped`. Se o PC
  reiniciar (pico de energia) **com o servidor rodando**, o Docker sobe o Minecraft sozinho no boot.
  Se você parar de propósito pela opção **2** (handoff), ele **fica parado** — sem risco de split-brain.
  (Requer o Docker Desktop iniciando com o Windows, o que já é o padrão configurado.)
- **Backups manuais** (opção **5**) e os feitos antes de importar um mundo (`world_antes_import_*`)
  **nunca** entram no rodízio dos 3 diários. Faça um manual antes de qualquer mudança arriscada.
- **PC desligado (ou sem ninguém logado) às 22:00?** O backup roda assim que o Windows voltar.
- Resultados em `logs/sync.log` e `logs/backup.log`; resumo nas opções **3** e **4** do menu.

**Restaurar um backup:**
1. Pare o Minecraft (opção **2**).
2. Mova a pasta `data\world` para **fora** de `data` (ex.: `backups\world_antigo`). Dentro de `data`
   ela seria sincronizada com os amigos.
3. Extraia o `.zip` para `data\world`. O `level.dat` precisa ficar direto em `data\world`, não numa subpasta.
4. Inicie pela opção **1**. O próximo sync envia o mundo restaurado para os outros PCs.

### 🧱 Resiliência: por que são dois stacks Docker
O projeto roda **dois projetos Docker independentes**:

| Stack | Arquivo (projeto) | Papel | Quando desligar |
|-------|-------------------|-------|-----------------|
| **Jogo** | `compose.yaml` (`minecraft-p2p`) | Servidor Minecraft | Sempre que não estiver jogando |
| **Replicação** | `compose.sync.yaml` (`minecraft-p2p-sync`) **ou** serviço `MinecraftP2P-Syncthing` (opção **`N`**) | Syncthing | **Nunca** |

**Por quê?** Antes os dois ficavam no mesmo compose, e um `docker compose down` derrubava
**os dois** — o PC parava de receber o mapa sem ninguém perceber. Se o outro jogador jogasse e
depois desligasse a máquina (queda de energia, por exemplo), o mapa ficava **ilhado** num único
PC, sem réplica. Com os projetos separados, qualquer `down` do jogo **não encosta** na replicação,
que usa `restart: always` e volta sozinha após reboot ou queda de energia.

> 🗂️ **Versionamento de arquivos:** a pasta usa *staggered file versioning* (retenção de **30
> dias**). Se um sync sobrescrever algo indevidamente, as versões antigas ficam em `.stversions/`
> dentro de `data/` — o Syncthing **não replica** essa pasta. É a rede de segurança contra
> conflito destrutivo.

> 💡 **A prova real de resiliência é ter uma 3ª cópia sempre online** (um Raspberry Pi, NAS ou
> VPS rodando só o Syncthing em *Receive Only*). Com 2 nós que se revezam, existe uma janela em
> que o mapa vive numa máquina só.

### 🔒 Syncthing sempre no ar (guardião)
O `restart: always` do compose cobre queda do processo e reboot — mas **não** cobre o container
ser removido (um `docker compose down`) nem o Docker Desktop fechado. Para isso existe o guardião,
a tarefa agendada **`MinecraftP2P-SyncGuard`** (criada pela opção **`X`**), que a cada 5 minutos,
sem abrir janela:

| Situação encontrada | O que o guardião faz |
|---|---|
| Syncthing no ar | nada |
| Container parado ou **removido** | sobe de novo (`compose.sync.yaml up -d`) |
| Docker Desktop **fechado** | abre o Docker Desktop (no máx. 1 tentativa a cada 20 min); o Syncthing sobe no ciclo seguinte |
| Docker aberto mas engine com defeito | não mexe — tenta de novo no próximo ciclo |
| **Desligado de propósito** (opção **`S`**) | **respeita** e deixa desligado |
| *Modo serviço:* serviço parado | liga o serviço de novo (sem abrir o Docker) |
| *Modo serviço:* apareceu um container `syncthing` | **remove** o container (mesmo Device ID = conflito) |

O "de propósito" é uma marca em `logs/syncthing-desligado.flag`: qualquer outra forma de derrubar o
Syncthing é tratada como acidente e revertida. Tudo o que o guardião faz fica em `logs/sync-guard.log`.

> 💡 Deixe **desligada** a opção do Docker *"Open Docker Dashboard when Docker Desktop starts"*
> (Settings → General): quando o guardião abrir o Docker, ele sobe só na bandeja.

### 🪶 Syncthing sem Docker (serviço do Windows)
Com o Syncthing no container, o PC que **não** está hospedando precisa deixar o Docker Desktop (e a
VM do WSL, que segura vários GB de RAM) ligado o tempo todo só para receber o mapa. A opção **`N`**
troca o container por um **serviço do Windows**, `MinecraftP2P-Syncthing`:

- **Mesma identidade:** reaproveita `syncthing_config/` (chaves, pareamentos, banco). O **Device ID
  não muda** — os outros PCs nem percebem. Dá para migrar um PC de cada vez.
- **Docker sob demanda:** a opção **`1`** abre o Docker Desktop na hora de jogar; a **`2`** oferece
  fechá-lo no fim. Para ele não abrir sozinho ao ligar o PC: Docker Desktop → Settings → General →
  desmarque *"Start Docker Desktop when you sign in"*.
- **Sobe sozinho** com o Windows (antes do login), religa se cair (wrapper
  [shawl](https://github.com/mtkennerly/shawl) + recuperação do serviço) e o guardião cuida do resto.
- **Menor privilégio:** roda com a conta virtual `NT SERVICE\MinecraftP2P-Syncthing` (sem senha, sem
  admin), com permissão só em `data/`, `syncthing_config/`, `bin/` e `logs/syncthing/`. O painel passa
  a ouvir só em `127.0.0.1:8384`, sem TLS (os scripts usam `http://`;
  com TLS ligado no painel o status e a checagem de host ficam sem resposta), e o firewall libera as portas 22000/21027 só para o Tailscale
  (`100.64.0.0/10`) e a rede local. Usuários comuns podem ligar/desligar o serviço (menu, guardião
  e SSH funcionam sem admin).
- **Binários verificados:** Syncthing **v2.1.1** e shawl **v1.9.0** são baixados para `bin/` com
  SHA256 conferido (versões fixas no topo de `scripts/install-sync-service.ps1`; sem auto-update).

**Como a migração acontece:** baixa e confere os binários → se o Minecraft roda neste PC, **congela
o mundo** → remove o container `syncthing` → backup em `syncthing_config.bak-<data>/` → ajusta o
`config.xml` (pasta `/data` → caminho do Windows) → cria o serviço → confere saúde, **Device ID** e
um scan completo da pasta (a 1ª vez relê ~2 GB). **Qualquer falha volta sozinha ao container.**
Registro em `logs/sync-service.log`; o log do Syncthing fica em `logs/syncthing/`.

**Instalar:** menu → **`N`** → digite `INSTALAR` → aceite o pedido de admin do Windows. Pronto: o
serviço sobe sozinho com o Windows a partir daí.

**Atualizar / reparar:** menu → **`N`** → **`R`** (ou `scripts\install-sync-service.ps1` como admin).
Use quando:
- a versão fixada no script mudou (a tela da `N` mostra *"desatualizado"*): troca os binários em `bin/`;
- a **pasta do projeto mudou de lugar** (ex.: `D:\Server-Minecraft` → `C:\Servidores\Server-Minecraft`).
  O serviço guarda o caminho absoluto do `shawl.exe`; com a pasta movida ele não sobe mais e o
  Windows registra *"O sistema não pode encontrar o arquivo especificado"* a cada tentativa. A tela da
  `N` avisa em vermelho; o `R` recria o serviço na pasta atual, corrige o caminho do mapa no
  `config.xml` e as permissões, mantendo o **mesmo Device ID**.

Já como serviço, o `R` **não abre o Docker** (só o usaria para voltar ao container se algo falhar).

Conferir: `Get-Service MinecraftP2P-Syncthing` deve mostrar `Running`; o painel em
`http://localhost:8384` mostra os PCs conectados e a pasta *Atualizada*.

**Para voltar ao Docker:** opção **`N`** → **`D`** (ou `scripts\install-sync-service.ps1
-Desinstalar`): remove o serviço e o firewall, devolve o `config.xml` ao formato do container e
sobe o `compose.sync.yaml` de novo.

> ⚠️ Nunca rode o serviço e o container ao mesmo tempo: os dois têm o **mesmo Device ID**. O
> instalador remove o container, e o guardião remove qualquer container `syncthing` que reapareça.

**Docker Desktop não abre ("initializing Secrets Engine … engine.sock.stale: Não é possível o acesso
ao arquivo pelo sistema"):** sobrou um `engine.sock` órfão em
`%LOCALAPPDATA%\docker-secrets-engine\` que o Windows não deixa abrir nem apagar. A opção **`1`**
(`scripts/ensure-docker.ps1`) já resolve sozinha: antes de abrir o Docker, renomeia essa pasta para
`docker-secrets-engine.stale-<data>` e o Docker cria uma nova. Na janela de erro, clique **Quit** —
**nunca** *Reset to factory defaults* (apaga imagens, containers e volumes).

### 📡 Vigia de rede e trava do host
Procurar o servidor na porta 25565 só enxerga quem está **online**. Se o host cai da rede com o
servidor ligado, ele some da varredura — e o outro PC acharia que está livre para subir um segundo
servidor em cima de um mapa desatualizado. Duas peças fecham esse buraco:

**Trava do host — `data/host-ativo.json`.** Viaja pelo Syncthing junto com o mapa e diz **qual PC
está com o servidor**. A opção **1** grava `ligado`; as opções **2**, **K** e **!** gravam `desligado`.
Enquanto a trava estiver `ligado` (ou `pausado`) com **outro** PC, a opção **1** não sobe, mesmo com
esse PC fora da rede — o painel mostra *"com Fulano, que SUMIU da rede"*. Se ele nunca mais voltar
(PC quebrado, por exemplo), dá para digitar `ASSUMIR`: o que foi jogado lá depois do último sync vira
conflito e o seu mapa prevalece.

**Vigia de rede — tarefa `MinecraftP2P-NetGuard` (a cada 1 min, criada pela opção `A`).**
"Com rede" = Tailscale conectado **e** internet respondendo (ping em `1.1.1.1`/`8.8.8.8`, ou HTTPS se a
rede bloquear ping).

| Situação encontrada | O que o vigia faz |
|---|---|
| Servidor rodando aqui e **3 checagens seguidas sem rede** (~3 min) | Avisa no chat, **para o servidor** (salva tudo) e marca a trava como `pausado` |
| Foi o vigia que parou e a **rede voltou** (2 checagens seguidas) | Espera o Syncthing trocar as novidades e **religa o servidor** — se ninguém assumiu e nenhum outro PC estiver no ar |
| Servidor rodando aqui, mas a trava diz que **outro PC é o host** | Para o daqui (ex.: o outro assumiu e o Docker religou este no boot) |
| Servidor rodando aqui **sem trava** | Grava a trava como `ligado` neste PC |

Parar pelo menu (opções **2**, **K** ou **!**) cancela a volta automática. Tudo o que o vigia faz fica
em `logs/net-guard.log`.

> ⚠️ **Antivírus:** o Kaspersky bloqueia um `.ps1` que junte o *Server List Ping* do Minecraft (socket
> com bytes crus) com a leitura da API key do Syncthing + POST. Por isso a trava fica num arquivo
> separado (`lib-lease.ps1`) — não junte os dois de volta.

### ⚙️ Configuração local (`.env`)
Cada PC tem o seu `.env` (fora do git) com o que depende do hardware e das escolhas de quem hospeda.
Copie o modelo e ajuste, ou deixe o menu gravar por você:

```bat
copy .env.example .env
```

| Variável | Opção do menu | Padrão | O que é |
|----------|---------------|--------|---------|
| `MC_MEMORY` | **M** | `4G` | RAM da JVM (recomendado 25% da RAM do PC) |
| `MC_VIEW_DISTANCE` | **R** | `10` | Chunks enviados a cada jogador |
| `MC_SIMULATION_DISTANCE` | **R** | `10` | Chunks que rodam em volta de cada jogador e do bot |
| `MC_FORCELOAD` | **F** | `ligado` | Liga/desliga as áreas com `/forceload` |

### 🤖 Bot AFK (farms que precisam de jogador)
O `/forceload` mantém chunks rodando (funis, redstone, pistões, plantas), mas **não** faz nascer
mobs: spawn natural e spawners precisam de um jogador por perto. O bot AFK resolve isso entrando
como jogador e ficando parado no ponto da farm.

- **Onde fica:** `bot/bots.json` (nome, coordenadas, descrição e `modo` de jogo de cada bot; sem
  `modo`, fica em aventura). Hoje: `AFK_pigman`, em sobrevivência.
- **Entra direto no ponto:** o jogo devolve o jogador para onde ele saiu, então depois da primeira
  vez o bot já loga na farm. Isso importa: entrando em outro lugar e sendo teleportado, ele fazia os
  mobs sumirem mas **não** fazia nascer piglins. Medido em 30/09/2026 na farm de pigman: só o bot
  ~49-54 blocos de ouro/h, só o dono ~53/h, os dois juntos ~48/h (o limite é a farm, não o número de
  jogadores).
- **Aviso para quem entra:** quando um jogador loga, ele recebe (só ele) uma mensagem dizendo que
  há um bot, em qual farm (campo `farm` do `bots.json`) e em que coordenadas.
- **Regras:** spawnpoint no ponto exato, nome com prefixo
  `AFK_` e time `bots` com rótulo `[BOT]`. O menu e os relatórios contam `AFK_*` como bot, não
  como jogador. A cada 60 s ele confere posição e modo e se corrige sozinho. Ele não anda nem envia
  pacotes de movimento: só confirma os teleportes do servidor (pela tradução de versão, o movimento
  traduzido era recusado com `invalid_player_movement`).
- **Só no PC que hospeda:** a opção **1** liga o bot depois do servidor; as opções **2** e **K** e o
  vigia de rede o desligam antes de parar o servidor. Ele fica no profile `bot` do compose, então um
  `docker compose up` comum não o liga.
- **Só loga se a versão for aprovada:** `scripts/check-bot.ps1` sobe um **servidor descartável**
  (mesma `VERSION`, mundo plano vazio, rede Docker própria, nada do seu mapa) e testa o bot entrando.
  Se a biblioteca não tiver a versão exata, testa dois modos alternativos: **protocolo forçado** (dados
  da versão vizinha, ex. 26.1, anunciando o protocolo do servidor) e **via proxy**, em que o bot entra
  como a versão vizinha num [ViaProxy](https://github.com/ViaVersion/ViaProxy) que traduz os pacotes
  para a versão do servidor. Em 30/09/2026, com o servidor na 26.3, só o modo via proxy passou.
  No modo via proxy, o container `minecraft-viaproxy` (Java, sem porta exposta) sobe e desce junto com o
  bot, e o `ViaProxy.jar` é baixado na primeira vez para `bot/viaproxy/` (fora do git). O veredito vale para o par
  *(versão do servidor, versão da biblioteca)* e fica em `logs/bot-compat.json`; mudou um dos dois, o
  bot não sobe até testar de novo (opção **B → 1**). A opção **V** avisa disso antes de trocar a versão.
- **Senha do RCON:** o bot a lê do `data/server.properties` (montado somente leitura). Nunca vai para o git.

### ⬆️ Atualizando da v1.0.0
A v1.1.0 separou o jogo e a replicação em dois projetos Docker. Os containers criados pela v1.0.0
ficam no projeto antigo — então, depois do `[U]`, **basta abrir o `menu.bat`**: ele migra sozinho.

- **Syncthing:** migrado na hora, sem perder config nem pareamentos (tudo fica em `syncthing_config/`).
- **Minecraft parado:** o container antigo é removido — o mundo em `data/` não é tocado.
- **Minecraft rodando:** nada é mexido. O menu só avisa e continua funcionando normalmente; a
  migração acontece sozinha na próxima vez que você parar o servidor (opção **2**).

---

## 🔧 O que alterar — e para quê

Quase tudo é configurado em **`compose.yaml`**, na seção `environment` do serviço `mc`:

| Variável | Padrão | Para que serve / quando mudar |
|----------|--------|-------------------------------|
| `VERSION` | `"26.3"` | Versão do Minecraft (último release oficial, 15/09/2026). **Deve casar com a versão do seu cliente.** Evite `LATEST` num mundo compartilhado (atualiza o mapa e pode quebrar compatibilidade). |
| `PLAYER_IDLE_TIMEOUT` | `"0"` | Minutos até expulsar um jogador parado. `0` = **nunca expulsa** — necessário para farms de AFK. |
| `PAUSE_WHEN_EMPTY_SECONDS` | `"0"` | Segundos sem jogadores até o servidor **pausar o mundo**. `0` = **nunca pausa**, para os chunks travados com `/forceload` (farms, armazém) seguirem rodando com ninguém online. O padrão do jogo é `60`; volte a ele se quiser poupar o PC que hospeda. |
| *(dificuldade)* | Difícil | **Não fica no `compose.yaml`**: mora no `data/server.properties`, sincronizado entre os PCs. Troque pela opção **`D`**. Na farm de pigman, o portal gera 1× piglins no Fácil, 2× no Normal e 3× no Difícil. |
| `MEMORY` | `"${MC_MEMORY:-4G}"` | RAM da JVM. **Não edite aqui:** vem de `MC_MEMORY` no `.env` deste PC (local, fora do git; padrão `4G` se não existir). Troque pela opção **`M`**, que recomenda **25% da RAM do PC** (mín. 2 GB, máx. 32 GB) e recusa mais de 50%. |
| `VIEW_DISTANCE` / `SIMULATION_DISTANCE` | `"${MC_VIEW_DISTANCE:-10}"` / `"${MC_SIMULATION_DISTANCE:-10}"` | **Não edite aqui:** vêm do `.env` deste PC (padrão 10). Troque pela opção **`R`**. Áreas com `/forceload` rodam sempre, independente da simulação. |
| `ONLINE_MODE` | `"FALSE"` | `FALSE` = permite login offline (contas não-premium/MultiMC). `TRUE` = exige conta Mojang. |
| `TYPE` | `"VANILLA"` | Tipo do servidor. Troque para `FABRIC`/`PAPER` se for usar mods/plugins. |
| `USE_AIKAR_FLAGS` | `"TRUE"` | Flags de GC otimizadas — melhora a performance. Deixe ligado. |
| `TZ` | `"America/Sao_Paulo"` | Fuso horário dos logs. |
| `EULA` | `"TRUE"` | Obrigatório para o servidor iniciar. |
| Porta `25565` | — | Porta do Minecraft. Mude o lado esquerdo (`"NOVA:25565"`) para usar outra porta no host. |

> ⚠️ **Não sincronize a pasta `syncthing_config/`** — ela guarda as **chaves privadas** de cada
> máquina. Só a pasta `data/` deve ser compartilhada no Syncthing (já é o padrão).

---

## 🧾 Captura de erros / diagnóstico

- **Opção `4` (Detector de erros)** — diagnóstico completo que aponta problemas: daemon do Docker
  parado, contêiner `exited`/`unhealthy`/em *crash loop*, códigos de saída (ex.: `137` = falta de
  memória), erros recentes nos logs do Minecraft e do Syncthing, histórico de erros do menu e se o
  último sync/backup automático falhou ou parou de rodar.
  Termina com um resumo de quantos pontos de atenção foram encontrados.
- **Guardião do revezamento (Tailscale)** — o detector varre os hosts da sua rede Tailscale e, se
  encontrar o Minecraft **já ativo em outro host** (porta 25565), avisa **em qual host e com qual IP**
  conectar, alertando que subir o seu próprio servidor causaria *split-brain* (perda do progresso de
  um dos mapas). No diagnóstico é só um aviso; na opção **1** é bloqueio. E quando outro host está ativo, o seu Minecraft parado
  passa a ser reconhecido como **"STANDBY"** (não como erro).
- **Healthcheck no Docker** — tanto o Minecraft (imagem `itzg`) quanto o Syncthing têm *healthcheck*;
  o Docker marca o contêiner como `unhealthy` automaticamente quando ele para de responder.
- Toda ação do menu registra **sucesso ou falha** com data/hora em **`logs/menu.log`**.
- Antes de iniciar, o menu **verifica se o Docker está rodando** e avisa se não estiver.
- A opção **3 (Status)** é o diagnóstico rápido: estado dos contêineres, saúde, quanto cada PC conectado
  já recebeu, próximas execuções do sync/backup e os backups diários guardados.
- Log ao vivo do servidor: opção **6**, ou no terminal:
  ```bash
  docker compose logs -f mc
  ```

---

## 📂 Estrutura do projeto

```
Server-Minecraft/
├── compose.yaml         # Stack do JOGO (Minecraft) — projeto `minecraft-p2p`
├── compose.sync.yaml    # Stack de REPLICAÇÃO (Syncthing) — projeto separado, sempre no ar
├── menu.bat             # Painel de controle (portável, com log de erros)
├── README.md            # Este arquivo
├── LICENSE              # Licença GNU GPL v3.0
├── .gitignore           # Ignora dados, segredos, backups e logs
├── .env.example         # Modelo do .env local (memória, distâncias, áreas forçadas)
├── bot/                 # Bot AFK: bot.js, bots.json (pontos), smoke.js (teste), lib.js, info.js
├── scripts/
│   ├── render-menu.ps1  # Desenha o painel (cabeçalho ao vivo + duas colunas)
│   ├── lib-hosts.ps1    # Descobre quem hospeda no Tailscale + ping do Minecraft + "este PC tem rede?"
│   ├── lib-lease.ps1    # Trava do host (data/host-ativo.json) — separada por causa do antivírus
│   ├── check-host.ps1   # Checagem da opção 1: não sobe se outro PC é o host, sem rede ou mapa chegando
│   ├── host-lease.ps1   # Grava a trava do host pelo menu (ligado/desligado)
│   ├── net-guard.ps1    # Vigia de rede: para o servidor sem rede e religa na volta (tarefa de 1 min)
│   ├── show-logs.ps1    # Logs locais ou do host remoto via Syncthing (opção 6)
│   ├── migrate-legacy.ps1 # Migra containers da v1.0.0 para os stacks separados
│   ├── setup-wizard.ps1 # Assistente de primeiros passos e pareamento (opção P)
│   ├── status.ps1       # Relatório de status (opção 3)
│   ├── detect-errors.ps1# Detector de erros / diagnóstico (opção 4)
│   ├── set-version.ps1  # Seletor de versão oficial do Minecraft (opção V)
│   ├── set-difficulty.ps1 # Seletor de dificuldade — grava no server.properties sincronizado (opção D)
│   ├── bot.ps1          # Liga/desliga/status do bot AFK (opção B; usado pelas opções 1, 2 e K)
│   ├── set-distance.ps1 # Distâncias de visão e simulação no .env (opção R)
│   ├── forceload.ps1    # Liga/desliga as áreas forçadas sem perder o cadastro (opção F)
│   ├── check-bot.ps1    # Teste de compatibilidade do bot num servidor descartável
│   ├── install-deps.ps1 # Instala Docker/Git/Tailscale + agenda as tarefas (opção X)
│   ├── install-tasks.ps1# Agenda sync (30 min) + backup diário 22:00 + vigia de rede (opção A)
│   ├── sync-world.ps1   # Sync consistente do mapa (tarefa de 30 min e opção 2)
│   ├── backup-world.ps1 # Backup .zip do mapa (diário guarda 3; manual pela opção 5)
│   ├── common.ps1       # Funções comuns: congelar o mundo, trava sync/backup, API do Syncthing
│   ├── ensure-sync.ps1  # Guardião: mantém o Syncthing sempre no ar (tarefa de 5 min + opção S)
│   ├── lib-sync.ps1     # Estado do Syncthing nos dois modos (serviço do Windows ou container)
│   ├── install-sync-service.ps1 # Syncthing como serviço do Windows: instala/migra/desinstala (opção N)
│   ├── ensure-docker.ps1# Abre o Docker Desktop e espera o engine (opção 1)
│   ├── free-docker.ps1  # Oferece fechar o Docker após parar o servidor (opção 2, modo serviço)
│   ├── run-hidden.vbs   # Lançador silencioso das tarefas agendadas (sem janela de console)
│   ├── import-world.ps1 # Importa um mundo externo (opção !)
│   └── migrate-uuids.ps1# Migra jogadores de UUID online→offline (usado pelo import)
│
│  --- gerados localmente, NÃO versionados (.gitignore) ---
├── data/                # Mundo + config do servidor + trava host-ativo.json (o mapa NÃO vai pro GitHub)
├── syncthing_config/    # Chaves/config do Syncthing (privado, por máquina)
├── syncthing_config.bak-*/ # Backup da config feito pela opção N antes de migrar
├── bin/                 # syncthing.exe + shawl.exe do modo serviço (opção N)
├── backups/             # Backups .zip do mapa
└── logs/                # Logs do menu.bat, do sync e do backup
```

---

## 📜 Licença

Distribuído sob a **GNU General Public License v3.0 (GPL-3.0)** — veja [LICENSE](LICENSE).
É uma licença *copyleft*: você pode usar, estudar, modificar e redistribuir, mas
trabalhos derivados devem permanecer abertos sob a mesma licença.

Minecraft® é marca da Mojang/Microsoft; este projeto é só infraestrutura e não
distribui o jogo. O servidor é baixado pela imagem `itzg/minecraft-server`,
sujeito ao [EULA da Minecraft](https://www.minecraft.net/eula).
