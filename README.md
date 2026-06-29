# 🖥️ Laboratório: Guacamole com Cloudflare Tunnel + Nginx Proxy Manager

> **Guia completo e didático** para montar um ambiente de acesso remoto seguro via navegador, publicado na internet sem abrir portas no firewall.

---

## Índice

1. [Introdução](#1-introdução)
2. [Conceitos Fundamentais](#2-conceitos-fundamentais)
3. [Arquitetura Completa](#3-arquitetura-completa)
4. [Instalação do Docker](#4-instalação-do-docker)
5. [Instalação do Docker Compose](#5-instalação-do-docker-compose)
6. [Instalação do Portainer](#6-instalação-do-portainer)
7. [Instalação do Cloudflared e Nginx Proxy Manager](#7-instalação-do-cloudflared-e-nginx-proxy-manager)
8. [Configuração da Cloudflare](#8-configuração-da-cloudflare)
9. [Configuração do Nginx Proxy Manager](#9-configuração-do-nginx-proxy-manager)
10. [Instalação do Guacamole](#10-instalação-do-guacamole)
11. [Fluxo Completo de uma Requisição](#11-fluxo-completo-de-uma-requisição)
12. [WebSocket: Por que Importa](#12-websocket-por-que-importa)
13. [Troubleshooting](#13-troubleshooting)
14. [Boas Práticas](#14-boas-práticas)

---

## 1. Introdução

### O que este laboratório monta

Este guia descreve como construir um ambiente de **acesso remoto via navegador**, totalmente publicado na internet de forma segura, sem precisar abrir portas no seu firewall ou roteador.

O resultado final permite que um usuário acesse máquinas remotas (via RDP, SSH ou VNC) simplesmente abrindo uma URL no navegador — como `https://guacamole.seudominio.com.br` — sem instalar nenhum software adicional no computador do usuário.

### Por que essa arquitetura foi escolhida

| Problema | Solução adotada |
|---|---|
| Expor o servidor diretamente na internet é arriscado | Cloudflare Tunnel: nenhuma porta aberta |
| Gerenciar múltiplos domínios e SSL é complexo | Nginx Proxy Manager: interface visual |
| Administrar containers via terminal é trabalhoso | Portainer: painel web |
| Acesso remoto exige instalação de software no cliente | Apache Guacamole: 100% via navegador |

### Visão geral do fluxo

```mermaid
flowchart TD
    A["🌐 Usuário no Navegador\nhttps://guacamole.seudominio.com.br"] --> B

    subgraph CF["☁️ Cloudflare (Nuvem)"]
        B["DNS\nguacamole.seudominio.com.br\n→ CNAME tunnel"]
        B --> C["Cloudflare Edge\nTermina TLS, filtra tráfego"]
        C --> D["Cloudflare Tunnel\n(canal criptografado)"]
    end

    subgraph SRV["🖥️ Seu Servidor (sem portas abertas)"]
        E["cloudflared\n(agente de túnel)"]
        D -->|"conexão de saída\n(outbound only)"| E
        E --> F["Nginx Proxy Manager\n:80 / :443"]
        F -->|"reverse proxy\nWebSocket support"| G["Apache Guacamole\n:8080"]
        G --> H["guacd\n(protocolo RDP/SSH/VNC)"]
        H --> I["🖥️ Máquinas Remotas\n(RDP / SSH / VNC)"]
    end

    style CF fill:#f6821f,color:#fff
    style SRV fill:#1a1a2e,color:#fff
```

---

## 2. Conceitos Fundamentais

> 📖 **Leia esta seção antes de executar qualquer comando.** Entender os conceitos evita erros e facilita o diagnóstico de problemas.

---

### 2.1 O que é Docker

Docker é uma plataforma que permite **empacotar aplicações e suas dependências** em unidades isoladas chamadas **containers**.

Pense assim: imagine que você precisa instalar um banco de dados PostgreSQL. Normalmente, isso envolve instalar pacotes, configurar usuários do sistema operacional, ajustar variáveis de ambiente, e torcer para não conflitar com outra versão já instalada. Com Docker, você executa um único comando e o banco está rodando — isolado, portátil e descartável.

#### Conceitos essenciais

**Imagem (Image)**

Uma imagem é um "molde" somente-leitura que define o que um container vai conter: qual sistema operacional base, quais arquivos, quais variáveis de ambiente e qual comando executar ao iniciar. É como um `.iso` de um sistema operacional, mas muito menor e especializado.

Exemplos de imagens usadas neste laboratório:
- `guacamole/guacamole:latest` → imagem oficial do Apache Guacamole
- `postgres:16` → imagem oficial do PostgreSQL versão 16
- `jc21/nginx-proxy-manager:latest` → imagem do Nginx Proxy Manager

**Container**

Um container é uma **instância em execução** de uma imagem. Você pode criar vários containers a partir da mesma imagem. Cada container é isolado dos outros e do sistema host.

```
Imagem  ──→  Container (instância 1)
        ──→  Container (instância 2)
        ──→  Container (instância N)
```

**Volume**

Containers são efêmeros por natureza: quando um container é removido, todos os dados que estavam dentro dele são perdidos. **Volumes** resolvem esse problema — são diretórios gerenciados pelo Docker que **persistem dados** mesmo após o container ser removido ou recriado.

Exemplo: o banco de dados do Guacamole usa um volume para que os usuários e configurações não sejam perdidos ao atualizar a imagem.

**Network (Rede)**

Por padrão, containers não se enxergam. Para que dois containers se comuniquem, eles precisam estar na **mesma rede Docker**. Neste laboratório, usamos duas redes:

- `guac-internal`: rede privada entre os containers do Guacamole (banco, cache, daemon)
- `proxy` (externa): rede compartilhada entre o NPM, o cloudflared e o Guacamole

**Diferença entre Container e Máquina Virtual**

| Característica | Container | Máquina Virtual |
|---|---|---|
| Isolamento | Processo isolado | Sistema operacional completo |
| Tamanho | Megabytes | Gigabytes |
| Tempo de inicialização | Segundos | Minutos |
| Compartilha o kernel do host | Sim | Não |
| Overhead de recursos | Mínimo | Significativo |

---

### 2.2 O que é Docker Compose

Docker Compose é uma ferramenta que permite **definir e executar múltiplos containers** através de um único arquivo de configuração chamado `docker-compose.yml`.

Em vez de executar vários comandos `docker run` com dezenas de parâmetros, você escreve um arquivo declarativo que descreve todos os serviços, redes e volumes do seu ambiente. Com um único comando (`docker compose up -d`), tudo sobe junto, na ordem correta, com as dependências respeitadas.

#### Por que usar

- **Reprodutibilidade**: o mesmo arquivo gera o mesmo ambiente em qualquer máquina
- **Legibilidade**: toda a configuração fica em um lugar só, versionável no Git
- **Gerenciamento simplificado**: `up`, `down`, `logs`, `restart` — comandos simples para controlar tudo

---

### 2.3 O que é Portainer

Portainer é uma **interface web de gerenciamento** para ambientes Docker. Em vez de usar o terminal para listar containers, ver logs, inspecionar redes ou reiniciar serviços, você faz tudo isso pelo navegador.

#### Quando utilizar

- Para visualizar o status de todos os containers de forma rápida
- Para inspecionar logs sem decorar flags do terminal
- Para gerenciar volumes e redes visualmente
- Para times em que nem todos os membros dominam o terminal

> ⚠️ **Atenção**: o Portainer **não substitui** o conhecimento de Docker. Use-o como complemento, não como muleta. Para automação e CI/CD, o terminal e os arquivos Compose sempre serão mais apropriados.

---

### 2.4 O que é Cloudflare Tunnel (cloudflared)

O Cloudflare Tunnel é um serviço que permite **publicar aplicações na internet sem abrir nenhuma porta** no seu firewall ou roteador.

#### Como funciona

O agente `cloudflared` roda dentro da sua rede e **estabelece uma conexão de saída (outbound)** para os servidores da Cloudflare. Essa conexão é mantida aberta, e o tráfego que chega ao seu domínio na Cloudflare é encaminhado por dentro desse túnel até a sua aplicação.

```mermaid
sequenceDiagram
    participant U as 🌐 Usuário
    participant CF as ☁️ Cloudflare Edge
    participant T as 🔒 Tunnel (Cloudflare)
    participant A as 🤖 cloudflared (seu servidor)
    participant N as 🔀 Nginx Proxy Manager

    U->>CF: GET https://guacamole.seudominio.com.br
    CF->>T: Roteia via tunnel configurado
    T->>A: Entrega pelo canal persistente (outbound)
    A->>N: HTTP para nginx-proxy-manager:80
    N-->>A: Resposta
    A-->>T: Resposta pelo túnel
    T-->>CF: Repassa
    CF-->>U: Entrega ao navegador (HTTPS)
```

#### Por que isso é importante para segurança

Em uma arquitetura tradicional, você precisaria abrir as portas 80 e 443 no seu roteador/firewall e apontá-las diretamente para o servidor. Isso expõe seu IP público e cria vetores de ataque. Com o Cloudflare Tunnel:

- **Nenhuma porta de entrada** precisa ser aberta
- O IP real do servidor fica oculto
- O tráfego passa pela proteção da Cloudflare (WAF, DDoS, bot management)

---

### 2.5 O que é Nginx Proxy Manager

O **Nginx Proxy Manager (NPM)** é uma interface web que facilita a administração do Nginx como **reverse proxy**.

#### O que é um reverse proxy

Um reverse proxy é um servidor que fica na frente das suas aplicações e **encaminha as requisições** para o serviço correto com base no domínio ou no caminho da URL.

```
https://guacamole.seudominio.com.br  →  NPM  →  guacamole:8080
https://portainer.seudominio.com.br  →  NPM  →  portainer:9443
```

Sem o NPM, cada aplicação precisaria estar exposta em uma porta diferente (`seuip:8090`, `seuip:9443`, etc.), o que é impraticável para usuários finais.

#### O que o NPM oferece

- **Proxy Host**: configuração visual para mapear domínio → upstream
- **SSL automático**: integração com Let's Encrypt para certificados HTTPS gratuitos
- **WebSocket Support**: flag que configura os headers corretos para conexões WebSocket
- **Force SSL**: redireciona HTTP → HTTPS automaticamente
- **HTTP/2**: protocolo mais eficiente que o HTTP/1.1

---

### 2.6 O que é Apache Guacamole

Apache Guacamole é um **gateway de acesso remoto clientless**, ou seja, sem cliente — tudo funciona direto no navegador, sem instalar nenhum software adicional no computador do usuário.

#### Protocolos suportados

| Protocolo | Uso típico |
|---|---|
| **RDP** | Windows Remote Desktop (acesso ao desktop gráfico) |
| **SSH** | Servidores Linux (terminal de linha de comando) |
| **VNC** | Acesso gráfico multiplataforma |
| **Telnet** | Equipamentos legados (não recomendado) |

#### Como funciona internamente

O Guacamole tem dois componentes principais que são executados como containers separados:

**`guacd`** (Guacamole Daemon): o "motor" do Guacamole. É um daemon escrito em C que fala os protocolos de acesso remoto (RDP, SSH, VNC) e traduz tudo para o **Protocolo Guacamole** — um protocolo baseado em texto que pode ser transportado via WebSocket.

**`guacamole`** (Web Application): a interface web Java/Tomcat. Recebe as conexões do navegador via WebSocket, autentica o usuário, consulta o banco de dados para saber quais conexões ele pode acessar, e se comunica com o `guacd` para intermediar a sessão.

```mermaid
flowchart LR
    BR["🌐 Navegador\n(WebSocket)"]
    GW["guacamole\n(Tomcat :8080)"]
    GD["guacd\n(:4822)"]
    DB["PostgreSQL\n(:5432)"]
    RD["Redis\n(:6379)"]
    M1["🖥️ Windows\n(RDP)"]
    M2["🐧 Linux\n(SSH)"]

    BR <-->|"WebSocket\nProtocolo Guacamole"| GW
    GW <-->|"Protocolo Guacamole\n(TCP)"| GD
    GW <-->|"Usuários, conexões\nsessões"| DB
    GW <-->|"Cache de sessão\ntoken"| RD
    GD <-->|"RDP"| M1
    GD <-->|"SSH"| M2
```

---

## 3. Arquitetura Completa

```mermaid
flowchart TD
    USER["🌐 Usuário\nNavegador"]

    subgraph INTERNET["Internet"]
        USER
    end

    subgraph CF["☁️ Cloudflare"]
        DNS["DNS\nCNAME → tunnel UUID"]
        EDGE["Cloudflare Edge\nTLS Termination\nDDoS Protection"]
        TUNNEL_CF["Cloudflare Tunnel\nInfrastructure"]
    end

    subgraph HOST["🖥️ Host Docker (seu servidor)"]
        subgraph NET_PROXY["Rede Docker: proxy"]
            CLFD["cloudflared\n(agente do túnel)"]
            NPM["Nginx Proxy Manager\n:80 / :443 / :81"]
        end

        subgraph NET_INTERNAL["Rede Docker: guac-internal"]
            GUAC["guacamole\n(Tomcat :8080)"]
            GUACD["guacd\n(:4822)"]
            PG["PostgreSQL\n(:5432)"]
            REDIS["Redis\n(:6379)"]
        end

        GUAC -.->|"está em ambas as redes"| NET_PROXY
    end

    subgraph TARGETS["Máquinas Alvo"]
        WIN["🖥️ Windows\nRDP :3389"]
        LNX["🐧 Linux\nSSH :22"]
        VNC["📺 VNC\n:5900"]
    end

    USER -->|"HTTPS"| DNS
    DNS --> EDGE
    EDGE --> TUNNEL_CF
    TUNNEL_CF -->|"Túnel criptografado\n(outbound)"| CLFD
    CLFD -->|"HTTP interno"| NPM
    NPM -->|"Reverse Proxy\nWebSocket"| GUAC
    GUAC -->|"Protocolo Guacamole"| GUACD
    GUAC --- PG
    GUAC --- REDIS
    GUACD -->|"RDP"| WIN
    GUACD -->|"SSH"| LNX
    GUACD -->|"VNC"| VNC

    style CF fill:#f6821f,color:#fff
    style HOST fill:#1a1a2e,color:#fff
    style TARGETS fill:#2d5a27,color:#fff
```

### Caminho de uma requisição (passo a passo)

1. O usuário digita `https://guacamole.seudominio.com.br` no navegador
2. O DNS da Cloudflare resolve o domínio para o endereço do túnel (CNAME)
3. O tráfego chega ao edge da Cloudflare, que termina o TLS (HTTPS)
4. A Cloudflare encaminha a requisição pelo túnel para o `cloudflared` rodando no servidor
5. O `cloudflared` entrega a requisição ao Nginx Proxy Manager na porta 80 (HTTP interno)
6. O NPM verifica a regra de proxy host para `guacamole.seudominio.com.br` e encaminha para `guacamole:8080`
7. O container `guacamole` recebe a requisição, autentica o usuário via PostgreSQL
8. O navegador estabelece uma conexão WebSocket com o `guacamole`
9. O `guacamole` instrui o `guacd` a conectar na máquina remota desejada
10. A sessão remota começa a fluir pelo navegador do usuário

---

## 4. Instalação do Docker

> 🎯 **Objetivo**: instalar o Docker Engine no servidor Linux que será o host de todos os containers.

Os comandos abaixo são para **Ubuntu/Debian**. Execute-os como `root` ou com `sudo`.

### Passo 1: Atualizar o sistema e instalar dependências

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg lsb-release
```

**O que cada pacote faz:**
- `ca-certificates`: garante que o sistema reconhece certificados SSL ao baixar pacotes
- `curl`: ferramenta para fazer requisições HTTP — usada para baixar o repositório do Docker
- `gnupg`: permite verificar a assinatura criptográfica do repositório (autenticidade)
- `lsb-release`: exibe informações sobre a distribuição Linux — usado para identificar a versão correta do pacote

### Passo 2: Adicionar a chave GPG oficial do Docker

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

**O que está acontecendo:**
- Criamos o diretório `/etc/apt/keyrings` para armazenar chaves de repositórios externos
- Baixamos a chave pública do Docker e a convertemos para o formato binário (`--dearmor`)
- Ajustamos a permissão para que o `apt` possa lê-la

Isso garante que os pacotes baixados do repositório do Docker sejam **autênticos e não foram adulterados**.

### Passo 3: Adicionar o repositório oficial do Docker

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**O que está acontecendo:**
- `dpkg --print-architecture`: detecta automaticamente a arquitetura do servidor (amd64, arm64, etc.)
- `lsb_release -cs`: detecta o codinome da distribuição (ex: `jammy` para Ubuntu 22.04)
- O resultado é uma linha que instrui o `apt` a buscar pacotes Docker nesse repositório

### Passo 4: Instalar o Docker Engine

```bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**O que cada pacote instala:**
- `docker-ce`: o Docker Community Edition (motor principal)
- `docker-ce-cli`: a ferramenta de linha de comando `docker`
- `containerd.io`: o runtime de containers (camada baixo nível)
- `docker-buildx-plugin`: plugin para build de imagens multiplataforma
- `docker-compose-plugin`: o Docker Compose integrado ao CLI do Docker (comando `docker compose`)

### Passo 5: Validar a instalação

```bash
sudo docker run hello-world
```

Se tudo estiver correto, você verá a mensagem `Hello from Docker!`. Esse comando baixa a imagem `hello-world`, cria um container, executa-o e o container imprime a mensagem e encerra.

### Passo 6: Permitir uso sem sudo (opcional, recomendado)

```bash
sudo usermod -aG docker $USER
newgrp docker
```

**O que faz:** adiciona seu usuário ao grupo `docker`, permitindo executar comandos `docker` sem precisar de `sudo` em toda sessão. O `newgrp docker` aplica a mudança na sessão atual sem precisar fazer logout.

---

## 5. Instalação do Docker Compose

> ℹ️ **Boa notícia**: se você instalou o Docker pelo passo anterior, o `docker-compose-plugin` já está instalado. O Docker Compose moderno é invocado como `docker compose` (com espaço), não `docker-compose` (com hífen).

### Validar

```bash
docker compose version
```

Saída esperada:
```
Docker Compose version v2.x.x
```

> ⚠️ **Atenção**: este guia usa sempre `docker compose` (plugin moderno). Se você ver tutoriais usando `docker-compose` (com hífen), é a versão antiga standalone. Evite misturar.

---

## 6. Instalação do Portainer

### Estrutura de diretórios recomendada

Antes de criar qualquer arquivo Compose, organize seus projetos:

```bash
mkdir -p ~/docker/portainer
cd ~/docker/portainer
```

### O arquivo docker-compose.yml

```yaml
services:
  portainer:
    image: portainer/portainer-ee:latest
    container_name: portainer
    restart: always
    ports:
      - "8000:8000"
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
```

### Explicação linha por linha

**`services:`**
Define a seção de serviços (containers) que serão criados. Cada entrada abaixo é um container.

---

**`portainer:`**
É o nome lógico do serviço dentro do Compose. Pode ser qualquer nome; é usado para referências internas e para comandos como `docker compose logs portainer`.

---

**`image: portainer/portainer-ee:latest`**
Define qual imagem Docker usar. O formato é `repositório/nome:tag`.
- `portainer/portainer-ee` é o Portainer Business Edition (com funcionalidades extras)
- `latest` é a tag da versão mais recente disponível

> 💡 **Dica**: em produção, substitua `latest` por uma versão específica como `2.21.0` para evitar surpresas em atualizações automáticas.

---

**`container_name: portainer`**
Define o nome fixo do container. Sem isso, o Docker gera um nome aleatório como `portainer-portainer-1`. Nomes fixos facilitam comandos manuais como `docker logs portainer` ou `docker restart portainer`.

---

**`restart: always`**
Define a política de reinicialização:
- `always`: reinicia sempre que o container para, inclusive após reinicialização do host
- `unless-stopped`: igual ao `always`, mas não reinicia se você parou manualmente
- `on-failure`: reinicia somente em caso de erro (exit code diferente de 0)
- `no`: nunca reinicia automaticamente

Para serviços de infraestrutura como o Portainer, `always` é adequado.

---

**`ports:`**
Mapeia portas do host para portas do container no formato `"HOST:CONTAINER"`.

- `"8000:8000"`: porta usada pelo Portainer Agent para comunicação entre instâncias Portainer
- `"9443:9443"`: interface web do Portainer via HTTPS

Após acessar o Portainer pela primeira vez e configurar o NPM como proxy, você pode remover o mapeamento `9443:9443` e acessar o Portainer apenas via proxy reverso.

---

**`volumes:`** (dentro do serviço)
```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
  - portainer_data:/data
```

`/var/run/docker.sock:/var/run/docker.sock`
Este é o **socket Unix do Docker**. Ao montar o socket dentro do container, o Portainer consegue se comunicar com o Docker Engine do host e gerenciar containers, imagens, redes e volumes. Sem isso, o Portainer não teria acesso ao Docker.

> ⚠️ **Atenção de segurança**: montar o socket Docker concede ao container acesso total ao Docker Engine do host, equivalente ao acesso root. Use isso apenas em containers confiáveis como o Portainer.

`portainer_data:/data`
Monta o volume nomeado `portainer_data` no diretório `/data` dentro do container, onde o Portainer armazena sua configuração, usuários e dados persistentes.

---

**`volumes:` (nível raiz)**
```yaml
volumes:
  portainer_data:
```
Declara o volume nomeado `portainer_data` para que o Docker o gerencie. Volumes nomeados são armazenados em `/var/lib/docker/volumes/` e persistem independentemente do ciclo de vida do container.

---

### Iniciando o Portainer

```bash
# Certifique-se de estar no diretório do arquivo compose
cd ~/docker/portainer

# Subir em modo detached (segundo plano)
docker compose up -d

# Verificar se o container subiu
docker compose ps

# Ver os logs
docker compose logs -f portainer
```

**Explicação dos flags:**
- `-d` (detached): executa os containers em background, liberando o terminal
- `-f` em `logs`: segue os logs em tempo real (como `tail -f`)
- `ps`: lista os containers do Compose com seu estado

### Primeiro acesso

Acesse `https://IP_DO_SERVIDOR:9443` e crie o usuário administrador na primeira tela.

---

## 7. Instalação do Cloudflared e Nginx Proxy Manager

Estes dois serviços compartilham o mesmo arquivo Compose e a mesma rede Docker (`proxy`), pois precisam se comunicar diretamente.

### Estrutura de diretórios

```bash
mkdir -p ~/docker/proxy
cd ~/docker/proxy
```

### Criando a rede compartilhada

Esta rede precisa ser criada **antes** de subir qualquer stack que a utilize, pois ela é declarada como `external: true` nos arquivos Compose.

```bash
docker network create proxy
```

Isso cria uma rede Docker bridge chamada `proxy`. Qualquer container em qualquer stack Compose pode se conectar a ela declarando-a como rede externa.

### O arquivo .env

Crie o arquivo com as variáveis sensíveis:

```bash
# ~/docker/proxy/.env
CLOUDFLARE_TUNNEL_TOKEN=seu_token_aqui
```

> 🔒 **Segurança**: nunca coloque tokens e senhas diretamente no `docker-compose.yml`. Use sempre `.env` e adicione-o ao `.gitignore` se o projeto estiver no Git.

### O arquivo docker-compose.yml

```yaml
services:
  # ─── Nginx Proxy Manager ──────────────────────────────────────────
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "81:81"    # ← feche essa porta no firewall após configurar
    volumes:
      - npm_data:/data
      - npm_letsencrypt:/etc/letsencrypt
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:81/api/"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    networks:
      - proxy

  # ─── Cloudflare Tunnel ────────────────────────────────────────────
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}
    command: tunnel --no-autoupdate run
    depends_on:
      npm:
        condition: service_healthy
    networks:
      - proxy

# ─── Volumes ──────────────────────────────────────────────────────
volumes:
  npm_data:
  npm_letsencrypt:

# ─── Redes ────────────────────────────────────────────────────────
networks:
  proxy:
    external: true
```

### Explicação linha por linha — NPM

**`image: jc21/nginx-proxy-manager:latest`**
Imagem mantida por Jamie Curnow (`jc21`). É a imagem oficial do Nginx Proxy Manager.

---

**`restart: unless-stopped`**
Reinicia automaticamente exceto quando o container foi parado manualmente com `docker stop`. Mais adequado para serviços que você pode querer parar temporariamente para manutenção.

---

**`ports:`**
```yaml
ports:
  - "80:80"    # HTTP — recebe o tráfego do cloudflared
  - "443:443"  # HTTPS — para certificados e acesso direto se necessário
  - "81:81"    # Interface administrativa do NPM
```

> ⚠️ **Importante**: após concluir a configuração inicial do NPM, recomenda-se fechar a porta `81` no firewall do servidor, pois o painel de administração ficará acessível apenas via túnel/proxy.

---

**`volumes:`**
```yaml
volumes:
  - npm_data:/data
  - npm_letsencrypt:/etc/letsencrypt
```

- `npm_data:/data`: armazena a configuração do NPM, proxy hosts, streams e configurações de acesso
- `npm_letsencrypt:/etc/letsencrypt`: armazena os certificados SSL gerados pelo Let's Encrypt. **Crucial para não perder certificados ao recriar o container.**

---

**`healthcheck:`**
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:81/api/"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 30s
```

O healthcheck verifica se o NPM está saudável antes de liberar dependências (como o `cloudflared`).

- `test`: comando executado para verificar a saúde. `-f` faz o curl falhar com erro se o HTTP status for 4xx/5xx
- `interval`: verifica a cada 30 segundos
- `timeout`: aguarda até 10 segundos pela resposta antes de considerar falha
- `retries`: tenta 3 vezes antes de marcar como `unhealthy`
- `start_period`: aguarda 30 segundos antes de iniciar as verificações (tempo para o NPM inicializar)

---

**`networks: - proxy`**
Conecta o container NPM à rede `proxy`, permitindo que o `cloudflared` e o `guacamole` se comuniquem com ele.

---

### Explicação linha por linha — Cloudflared

**`image: cloudflare/cloudflared:latest`**
Imagem oficial do agente de túnel da Cloudflare.

---

**`environment:`**
```yaml
environment:
  TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}
```
Passa o token do túnel como variável de ambiente. O `${CLOUDFLARE_TUNNEL_TOKEN}` é substituído pelo valor definido no arquivo `.env`.

---

**`command: tunnel --no-autoupdate run`**
Comando executado ao iniciar o container:
- `tunnel run`: inicia o túnel usando o token fornecido
- `--no-autoupdate`: desabilita atualização automática do binário dentro do container (a atualização é feita trocando a imagem Docker, não pelo binário interno)

---

**`depends_on: npm: condition: service_healthy`**
O `cloudflared` só inicia **após o NPM estar saudável** (healthcheck passando). Isso garante que o cloudflared não tente rotear tráfego para um NPM que ainda não está pronto.

---

**`networks: - proxy`**
O `cloudflared` precisa estar na mesma rede que o NPM para entregar requisições a ele via nome de container (`nginx-proxy-manager`).

---

### Iniciando a stack

```bash
cd ~/docker/proxy
docker compose up -d
docker compose ps
docker compose logs -f
```

---

## 8. Configuração da Cloudflare

### Pré-requisitos

- Domínio cadastrado na Cloudflare (DNS gerenciado pela Cloudflare)
- Conta Cloudflare com acesso ao Zero Trust

### Criando o Tunnel

1. Acesse [dash.cloudflare.com](https://dash.cloudflare.com)
2. Vá em **Zero Trust** → **Networks** → **Tunnels**
3. Clique em **Create a Tunnel**
4. Selecione **Cloudflared** como conector
5. Dê um nome ao túnel (ex: `homelab-tunnel`)
6. Na tela seguinte, o Cloudflare exibirá o **token do túnel** — copie-o e coloque no seu `.env`:
   ```
   CLOUDFLARE_TUNNEL_TOKEN=eyJhIjoiYWJjZGVmMTIz...
   ```
7. Clique em **Next** para prosseguir para a configuração de Public Hostnames

### Configurando Public Hostnames

Public Hostnames são as URLs que o túnel vai expor. Para cada serviço, adicione uma entrada:

| Campo | Valor para o Guacamole |
|---|---|
| **Subdomain** | `guacamole` |
| **Domain** | `seudominio.com.br` |
| **Service Type** | `HTTP` |
| **URL** | `nginx-proxy-manager:80` |

> 💡 **Por que `nginx-proxy-manager:80`?** O `cloudflared` e o NPM estão na mesma rede Docker. O Docker resolve `nginx-proxy-manager` para o IP interno do container NPM automaticamente, sem precisar de IP explícito.

> ⚠️ **Atenção**: o serviço é `HTTP` (não HTTPS) porque o TLS é terminado na Cloudflare Edge. A comunicação interna entre `cloudflared` e NPM é HTTP simples dentro da rede Docker privada — o que é seguro neste contexto.

### DNS configurado automaticamente

Ao salvar o Public Hostname, a Cloudflare **cria automaticamente** um registro DNS CNAME para o seu domínio apontando para o endereço do túnel (`UUID.cfargotunnel.com`). Você não precisa criar o DNS manualmente.

---

## 9. Configuração do Nginx Proxy Manager

### Primeiro acesso

Acesse `http://IP_DO_SERVIDOR:81` e faça login com as credenciais padrão:

- **Email**: `admin@example.com`
- **Senha**: `changeme`

> 🔒 **Troque imediatamente** o email e a senha na primeira vez que acessar.

### Criando um Proxy Host para o Guacamole

1. Vá em **Hosts** → **Proxy Hosts** → **Add Proxy Host**

#### Aba Details

| Campo | Valor | Por que |
|---|---|---|
| **Domain Names** | `guacamole.seudominio.com.br` | O domínio que o NPM vai interceptar |
| **Scheme** | `http` | O Guacamole expõe HTTP interno (não HTTPS) |
| **Forward Hostname / IP** | `guacamole` | Nome do container na rede Docker |
| **Forward Port** | `8080` | Porta que o Guacamole escuta |
| **Cache Assets** | Desabilitado | Não é recomendado para aplicações dinâmicas |
| **Block Common Exploits** | Habilitado | Ativa regras básicas de proteção no Nginx |
| **Websockets Support** | **Habilitado** | **Obrigatório para o Guacamole funcionar** |

**Por que WebSocket Support é obrigatório aqui?**

O Guacamole usa WebSocket para transmitir os dados da sessão remota em tempo real. Sem essa opção, o Nginx não encaminha corretamente o header `Upgrade: websocket` e a conexão cai. Veja a seção 12 para explicação detalhada.

#### Aba SSL

| Campo | Valor | Por que |
|---|---|---|
| **SSL Certificate** | None | O TLS é gerenciado pela Cloudflare |
| **Force SSL** | Desabilitado | O NPM recebe HTTP do cloudflared |
| **HTTP/2 Support** | Habilitado se HTTPS | Melhora performance |

> ℹ️ **Por que sem SSL no NPM?** Nesta arquitetura, o Cloudflare termina o HTTPS na sua borda. O tráfego entre o `cloudflared` e o NPM é HTTP puro dentro da rede Docker privada. Não é necessário — e pode causar problemas — tentar configurar HTTPS nesse trecho.

Se quiser HTTPS de ponta a ponta (Cloudflare → NPM com HTTPS), configure o Cloudflare para **modo SSL Full (Strict)** e emita um certificado no NPM via Let's Encrypt.

#### Aba Advanced (opcional)

Para headers de segurança adicionais, adicione em **Custom Nginx Configuration**:

```nginx
add_header X-Frame-Options "SAMEORIGIN";
add_header X-Content-Type-Options "nosniff";
add_header Referrer-Policy "strict-origin-when-cross-origin";
proxy_read_timeout 3600s;
proxy_send_timeout 3600s;
```

O `proxy_read_timeout 3600s` é importante para sessões remotas longas — sem isso, o Nginx pode encerrar a conexão após o timeout padrão de 60 segundos.

---

## 10. Instalação do Guacamole

### Estrutura de diretórios

```bash
mkdir -p ~/docker/guacamole
cd ~/docker/guacamole
```

### O arquivo .env

```bash
# ~/docker/guacamole/.env
POSTGRES_DB=guacamole_db
POSTGRES_USER=guacamole_user
POSTGRES_PASSWORD=SenhaPostgresForte123!
REDIS_PASSWORD=SenhaRedisForte456!
```

> 🔒 Use senhas longas e aleatórias. Ferramentas como `openssl rand -base64 32` geram senhas seguras.

### O arquivo docker-compose.yml

```yaml
services:

  # ─── Init: Gera o SQL ─────────────────────────────────────────────
  guacamole-initdb-dump:
    image: guacamole/guacamole:latest
    container_name: guacamole-initdb-dump
    restart: "no"
    user: root
    entrypoint: []
    command: ["/bin/sh", "-c", "/opt/guacamole/bin/initdb.sh --postgresql > /initdb/initdb.sql"]
    volumes:
      - guac_initdb:/initdb
    networks:
      - internal

  # ─── Init: Aplica o SQL no Postgres ──────────────────────────────
  guacamole-init:
    image: postgres:16
    container_name: guacamole-init
    restart: "no"
    depends_on:
      postgres:
        condition: service_healthy
      guacamole-initdb-dump:
        condition: service_completed_successfully
    environment:
      PGPASSWORD: ${POSTGRES_PASSWORD}
    entrypoint: []
    command:
      - /bin/sh
      - -c
      - |
        TABLE=$$(psql -h postgres -U ${POSTGRES_USER} -d ${POSTGRES_DB} -tAc \
          "SELECT to_regclass('public.guacamole_user');")
        if [ "$$TABLE" = "guacamole_user" ]; then
          echo "Schema já existe, pulando."
        else
          psql -h postgres -U ${POSTGRES_USER} -d ${POSTGRES_DB} -f /initdb/initdb.sql
          echo "Schema aplicado com sucesso."
        fi
    volumes:
      - guac_initdb:/initdb
    networks:
      - internal

  # ─── Daemon Guacamole ─────────────────────────────────────────────
  guacd:
    image: guacamole/guacd:latest
    container_name: guacd
    restart: unless-stopped
    networks:
      - internal

  # ─── Banco de Dados ───────────────────────────────────────────────
  postgres:
    image: postgres:16
    container_name: guac-postgres
    restart: unless-stopped
    environment:
      TZ: America/Sao_Paulo
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - guac_postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s
    networks:
      - internal

  # ─── Cache / Sessão ───────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    container_name: guac-redis
    restart: unless-stopped
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    volumes:
      - guac_redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s
    networks:
      - internal

  # ─── Aplicação Principal ──────────────────────────────────────────
  guacamole:
    image: guacamole/guacamole:latest
    container_name: guacamole
    restart: unless-stopped
    depends_on:
      guacd:
        condition: service_started
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      guacamole-init:
        condition: service_completed_successfully
    environment:
      TZ: America/Sao_Paulo
      GUACD_HOSTNAME: guacd
      GUACD_PORT: 4822
      POSTGRESQL_HOSTNAME: postgres
      POSTGRESQL_PORT: 5432
      POSTGRESQL_DATABASE: ${POSTGRES_DB}
      POSTGRESQL_USER: ${POSTGRES_USER}
      POSTGRESQL_PASSWORD: ${POSTGRES_PASSWORD}
      REDIS_HOSTNAME: redis
      REDIS_PORT: 6379
      REDIS_PASSWORD: ${REDIS_PASSWORD}
      WEBAPP_CONTEXT: ROOT
      REMOTE_IP_VALVE_ENABLED: "true"
      REMOTE_IP_VALVE_REMOTE_IP_HEADER: X-Forwarded-For
      REMOTE_IP_VALVE_PROTOCOL_HEADER: X-Forwarded-Proto
      TOTP_ENABLED: "true"
    expose:
      - "8080"
    ports:
      - "8090:8080"   # ← remover após configuração inicial
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    networks:
      - internal
      - proxy

volumes:
  guac_postgres_data:
  guac_redis_data:
  guac_initdb:

networks:
  internal:
    name: guac-internal
    driver: bridge
  proxy:
    external: true
```

### Explicação de cada container

---

#### `guacamole-initdb-dump` — Gerador do SQL de inicialização

```yaml
restart: "no"
user: root
entrypoint: []
command: ["/bin/sh", "-c", "/opt/guacamole/bin/initdb.sh --postgresql > /initdb/initdb.sql"]
```

Este container é um **job de inicialização** — ele executa uma tarefa e encerra. Não é um serviço contínuo.

- `restart: "no"`: não reinicia após encerrar (comportamento correto para jobs)
- `user: root`: executa como root para ter permissão de escrever no volume
- `entrypoint: []`: sobrescreve o entrypoint padrão da imagem (deixa em branco)
- `command`: executa o script `initdb.sh` que gera o SQL de criação do schema do Guacamole para PostgreSQL, redirecionando a saída para `/initdb/initdb.sql` no volume compartilhado

**Por que isso existe?** A imagem do Guacamole inclui um script que gera o DDL (Data Definition Language) do banco. Em vez de você baixar e executar manualmente, este container faz isso automaticamente na primeira vez.

---

#### `guacamole-init` — Aplicador do SQL

```yaml
depends_on:
  postgres:
    condition: service_healthy
  guacamole-initdb-dump:
    condition: service_completed_successfully
```

Outro job de inicialização. Aguarda o PostgreSQL estar saudável **e** o dump ter sido gerado com sucesso antes de executar.

O comando verifica se a tabela `guacamole_user` já existe (indicando que o schema já foi aplicado) e só aplica o SQL se necessário:

```bash
TABLE=$(psql ... "SELECT to_regclass('public.guacamole_user');")
if [ "$TABLE" = "guacamole_user" ]; then
  echo "Schema já existe, pulando."
else
  psql ... -f /initdb/initdb.sql
fi
```

**Isso é idempotente**: executar `docker compose up` múltiplas vezes não vai quebrar o banco nem duplicar dados.

---

#### `guacd` — Daemon de Protocolo

```yaml
image: guacamole/guacd:latest
container_name: guacd
restart: unless-stopped
networks:
  - internal
```

O `guacd` é o coração do Guacamole. É um servidor C que:
- Escuta na porta `4822` (TCP) dentro da rede `internal`
- Traduz RDP, SSH e VNC para o Protocolo Guacamole
- Gerencia as conexões com as máquinas remotas

Ele fica apenas na rede `internal` — **nunca** deve ser exposto externamente.

---

#### `postgres` — Banco de Dados

```yaml
environment:
  TZ: America/Sao_Paulo
  POSTGRES_DB: ${POSTGRES_DB}
  POSTGRES_USER: ${POSTGRES_USER}
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```

- `TZ: America/Sao_Paulo`: define o fuso horário do container (afeta timestamps no banco)
- `POSTGRES_DB`: nome do banco de dados criado automaticamente na primeira execução
- `POSTGRES_USER`/`POSTGRES_PASSWORD`: credenciais do usuário do banco

**Healthcheck:**
```yaml
test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
```
`pg_isready` verifica se o PostgreSQL está aceitando conexões. O healthcheck é fundamental aqui porque outros containers dependem dele com `condition: service_healthy`.

---

#### `redis` — Cache e Sessão

```yaml
command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
```

- `--appendonly yes`: habilita persistência AOF (Append-Only File) — cada operação é gravada em disco, garantindo que os dados sobrevivam a reinicializações
- `--requirepass`: exige autenticação com senha para acessar o Redis

O Guacamole usa o Redis para armazenar tokens de sessão e dados de cache, melhorando performance e permitindo que sessões sobrevivam a reinicializações da aplicação.

---

#### `guacamole` — Aplicação Principal

**Variáveis de ambiente detalhadas:**

```yaml
GUACD_HOSTNAME: guacd
GUACD_PORT: 4822
```
Informa ao Guacamole onde encontrar o daemon `guacd`. O nome `guacd` é resolvido automaticamente pelo DNS interno do Docker.

```yaml
POSTGRESQL_HOSTNAME: postgres
POSTGRESQL_PORT: 5432
POSTGRESQL_DATABASE: ${POSTGRES_DB}
POSTGRESQL_USER: ${POSTGRES_USER}
POSTGRESQL_PASSWORD: ${POSTGRES_PASSWORD}
```
Configuração da conexão com o PostgreSQL.

```yaml
REDIS_HOSTNAME: redis
REDIS_PORT: 6379
REDIS_PASSWORD: ${REDIS_PASSWORD}
```
Configuração da conexão com o Redis.

```yaml
WEBAPP_CONTEXT: ROOT
```
Define o contexto da aplicação web. `ROOT` significa que o Guacamole estará acessível em `/` (raiz), não em `/guacamole/`. Sem isso, a URL seria `https://guacamole.seudominio.com.br/guacamole/`.

```yaml
REMOTE_IP_VALVE_ENABLED: "true"
REMOTE_IP_VALVE_REMOTE_IP_HEADER: X-Forwarded-For
REMOTE_IP_VALVE_PROTOCOL_HEADER: X-Forwarded-Proto
```
Habilita o Tomcat para confiar nos headers `X-Forwarded-For` e `X-Forwarded-Proto` enviados pelo proxy reverso. Sem isso, o Guacamole registraria o IP do NPM como IP do usuário em vez do IP real. **Importante para logs de auditoria e segurança.**

```yaml
TOTP_ENABLED: "true"
```
Habilita autenticação de dois fatores (TOTP — Time-based One-Time Password, compatível com Google Authenticator, Authy, etc.). **Fortemente recomendado** para um serviço de acesso remoto exposto na internet.

**`expose` vs `ports`:**
```yaml
expose:
  - "8080"
ports:
  - "8090:8080"   # ← remover após configuração inicial
```

- `expose`: declara que o container escuta na porta 8080 **dentro da rede Docker** (não expõe no host)
- `ports`: mapeia a porta para o host (permite acesso direto via `IP:8090`) — útil para configuração inicial, mas deve ser removido após o NPM estar configurado

**Redes:**
```yaml
networks:
  - internal
  - proxy
```
O `guacamole` é o **único container** conectado às duas redes. Ele recebe requisições da rede `proxy` (via NPM) e se comunica com `guacd`, PostgreSQL e Redis pela rede `internal`.

---

### Iniciando o Guacamole

```bash
cd ~/docker/guacamole
docker compose up -d
```

Aguarde todos os containers iniciarem. Monitore com:

```bash
docker compose ps
docker compose logs -f
```

### Primeiro acesso

Acesse `http://IP_DO_SERVIDOR:8090` (temporário) ou `https://guacamole.seudominio.com.br` (via túnel).

Credenciais padrão:
- **Usuário**: `guacadmin`
- **Senha**: `guacadmin`

> 🔒 **Troque a senha imediatamente** e configure o TOTP para o usuário administrador.

---

## 11. Fluxo Completo de uma Requisição

```mermaid
sequenceDiagram
    actor U as 👤 Usuário
    participant DNS as 🌐 Cloudflare DNS
    participant EDGE as ☁️ Cloudflare Edge
    participant T as 🔒 Tunnel
    participant CF as 🤖 cloudflared
    participant NPM as 🔀 Nginx Proxy Manager
    participant G as 🖥️ Guacamole
    participant GD as ⚙️ guacd
    participant WIN as 💻 Windows (RDP)

    U->>DNS: Resolve guacamole.seudominio.com.br
    DNS-->>U: CNAME → UUID.cfargotunnel.com

    U->>EDGE: GET https://guacamole.seudominio.com.br (HTTPS)
    EDGE->>T: Roteia pelo túnel configurado
    T->>CF: Entrega via canal persistente (outbound)
    CF->>NPM: HTTP nginx-proxy-manager:80

    NPM->>NPM: Verifica Proxy Host para guacamole.seudominio.com.br
    NPM->>G: Reverse proxy → guacamole:8080

    G-->>NPM: HTML/JS da interface
    NPM-->>CF: Resposta
    CF-->>T: Via túnel
    T-->>EDGE: Repassa
    EDGE-->>U: Resposta HTTPS

    Note over U,G: Usuário faz login e seleciona conexão RDP

    U->>EDGE: Upgrade: websocket (WebSocket Handshake)
    EDGE->>T: WebSocket via túnel
    T->>CF: WebSocket
    CF->>NPM: WebSocket (proxy_set_header Upgrade)
    NPM->>G: WebSocket para /websocket-tunnel
    G->>GD: Protocolo Guacamole TCP :4822
    GD->>WIN: RDP :3389

    Note over U,WIN: Sessão RDP ativa via WebSocket em tempo real
```

---

## 12. WebSocket: Por que Importa

### O que é WebSocket

O WebSocket é um **protocolo de comunicação bidirecional e persistente** sobre uma única conexão TCP. Diferente do HTTP tradicional (onde o cliente faz uma requisição e o servidor responde, encerrando a conexão), o WebSocket mantém a conexão aberta e permite que **ambos os lados enviem dados a qualquer momento**.

```
HTTP tradicional:
Cliente ──── [requisição] ────► Servidor
Cliente ◄─── [resposta] ─────  Servidor
            [conexão encerrada]

WebSocket:
Cliente ──── [handshake HTTP] ───► Servidor
           [upgrade para WebSocket]
Cliente ◄══════════════════════► Servidor
           [conexão persistente
            dados fluem nos dois sentidos]
```

### Por que o Guacamole usa WebSocket

O Guacamole precisa transmitir em tempo real:
- **Quadros de vídeo** (a tela da máquina remota)
- **Eventos de teclado e mouse** (inputs do usuário)
- **Dados de áudio** (se configurado)

Isso exige baixa latência e alta taxa de atualização. O modelo de requisição/resposta do HTTP seria completamente inadequado — imagine precisar fazer uma nova requisição HTTP a cada frame de vídeo. O WebSocket resolve isso mantendo uma conexão permanente onde os dados fluem livremente.

### Por que o reverse proxy precisa configurar WebSocket corretamente

Para estabelecer uma conexão WebSocket, o navegador envia uma requisição HTTP especial com os headers:

```http
Upgrade: websocket
Connection: Upgrade
```

O servidor responde com `101 Switching Protocols` e a conexão "sobe" para WebSocket.

Se o reverse proxy **não encaminhar esses headers**, ele age como um proxy HTTP comum e a conexão WebSocket nunca é estabelecida — o Guacamole parece abrir mas a sessão remota não funciona.

O Nginx Proxy Manager, com **WebSocket Support habilitado**, adiciona automaticamente as configurações necessárias:

```nginx
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

---

### Cloudflare Tunnel direto ao Guacamole vs com Nginx Proxy Manager

Uma pergunta comum é: **preciso do Nginx Proxy Manager? Não posso apontar o Cloudflare Tunnel diretamente para o Guacamole?**

#### Arquitetura A: Cloudflare Tunnel → Guacamole (direto)

```
Internet → Cloudflare → cloudflared → guacamole:8080
```

#### Arquitetura B: Cloudflare Tunnel → NPM → Guacamole (este laboratório)

```
Internet → Cloudflare → cloudflared → nginx-proxy-manager:80 → guacamole:8080
```

#### Comparação técnica

| Aspecto | Arquitetura A (direto) | Arquitetura B (com NPM) |
|---|---|---|
| **WebSocket** | ✅ Suportado pelo Cloudflare Tunnel | ✅ Suportado com flag habilitada |
| **Complexidade** | Menor | Maior |
| **Múltiplos serviços** | ❌ Um tunnel por serviço | ✅ Um tunnel, múltiplos proxy hosts |
| **SSL/TLS** | Gerenciado pela Cloudflare | Flexível (Cloudflare ou Let's Encrypt) |
| **Timeouts customizados** | Limitado | ✅ Configurável por proxy host |
| **Headers customizados** | Limitado | ✅ Nginx config completa |
| **Path-based routing** | Limitado | ✅ Nativo no Nginx |
| **Access control por IP** | Via Cloudflare Access | ✅ NPM + Cloudflare Access |
| **Logs de acesso** | Cloudflare dashboard | ✅ NPM + Cloudflare |

#### Sobre WebSocket no Cloudflare Tunnel

O Cloudflare Tunnel **suporta WebSocket de forma nativa**, então tecnicamente a Arquitetura A funciona para o Guacamole. No entanto:

1. **Timeout de conexão**: o Cloudflare tem timeouts que podem encerrar sessões remotas longas. Com o NPM, você pode configurar `proxy_read_timeout 3600s` para manter sessões ativas por horas.

2. **Escalabilidade**: com múltiplos serviços (Guacamole, Portainer, outras aplicações), a Arquitetura B permite gerenciar tudo em um único ponto de entrada, com um único tunnel e múltiplos Proxy Hosts no NPM.

3. **Controle granular**: o NPM permite configurações de Nginx por serviço que não são possíveis apenas com o Cloudflare Tunnel.

#### Recomendação

Use a **Arquitetura B** (com NPM) quando:
- Você tem ou planeja ter múltiplos serviços
- Precisa de controle granular de timeouts e headers
- Quer centralizar configurações SSL e proxy em um único lugar
- Está construindo um homelab ou ambiente de produção com múltiplas aplicações

Use a **Arquitetura A** (direto) quando:
- Tem apenas um serviço para publicar
- Quer a solução mais simples possível
- Os timeouts padrão do Cloudflare são aceitáveis

---

## 13. Troubleshooting

### Container não sobe

**Sintoma:** `docker compose up -d` não deixa o container em estado `running`.

**Diagnóstico:**
```bash
docker compose ps
docker compose logs nome-do-servico
```

**Causas comuns:**
- Erro no `docker-compose.yml` (YAML inválido) — use um validador YAML online
- Variável do `.env` não definida — verifique se o arquivo `.env` existe e contém todas as variáveis
- Porta em uso (veja abaixo)

---

### Porta em uso

**Sintoma:** `Bind for 0.0.0.0:80 failed: port is already allocated`

**Diagnóstico:**
```bash
sudo ss -tlnp | grep :80
sudo lsof -i :80
```

**Solução:**
Identifique qual processo usa a porta e decida: parar o processo (`systemctl stop nginx`) ou mudar a porta no Compose.

---

### Cloudflare Tunnel Offline

**Sintoma:** no painel do Cloudflare Zero Trust, o tunnel aparece como "Offline" ou "Degraded".

**Diagnóstico:**
```bash
docker compose logs cloudflared
```

**Causas comuns:**
- `CLOUDFLARE_TUNNEL_TOKEN` incorreto ou expirado
- NPM não passou no healthcheck (o cloudflared depende do NPM com `condition: service_healthy`)
- Problema de conectividade de saída do servidor

**Solução:**
```bash
# Verificar se o NPM está healthy
docker inspect nginx-proxy-manager | grep -A5 Health

# Recriar o cloudflared
docker compose restart cloudflared
```

---

### DNS não resolve

**Sintoma:** `guacamole.seudominio.com.br` retorna NXDOMAIN ou IP incorreto.

**Diagnóstico:**
```bash
dig guacamole.seudominio.com.br
nslookup guacamole.seudominio.com.br 1.1.1.1
```

**Causas comuns:**
- O Public Hostname ainda não foi configurado no Cloudflare
- Propagação DNS ainda em andamento (aguarde até 5 minutos)
- O registro DNS foi criado mas o tunnel está offline

---

### Proxy Host não funciona

**Sintoma:** NPM mostra o Proxy Host configurado mas o acesso retorna erro.

**Diagnóstico:**
- Verifique se o Guacamole está na rede `proxy`: `docker inspect guacamole | grep -A20 Networks`
- Teste a conectividade interna: `docker exec nginx-proxy-manager curl -v http://guacamole:8080/`

**Solução:**
Se o container Guacamole não estiver na rede `proxy`, verifique o arquivo Compose e recrie os containers.

---

### Erro 502 Bad Gateway

**Sintoma:** o NPM retorna 502 ao tentar acessar o serviço.

**Causa:** o NPM não consegue alcançar o upstream (container `guacamole`).

**Diagnóstico:**
```bash
# O Guacamole está rodando?
docker compose ps guacamole

# O NPM consegue alcançar o Guacamole?
docker exec nginx-proxy-manager curl -sv http://guacamole:8080/

# O Guacamole está saudável?
docker inspect guacamole | grep -A5 Health
```

---

### Erro 404

**Sintoma:** a requisição chega ao NPM mas retorna 404.

**Causa:** o Proxy Host não foi configurado para o domínio correto, ou o `WEBAPP_CONTEXT` não está como `ROOT`.

**Verificação:**
- Confirme que o domínio no Proxy Host bate exatamente com o domínio acessado
- Verifique se `WEBAPP_CONTEXT: ROOT` está configurado no container Guacamole

---

### SSL inválido / ERR_CERT_AUTHORITY_INVALID

**Causa:** normalmente o Cloudflare está em modo "Flexible" SSL mas o NPM está servindo HTTPS com certificado autoassinado.

**Solução:**
- Se usando Cloudflare como único terminador TLS: mantenha o NPM em HTTP (sem SSL no Proxy Host)
- Se quiser SSL end-to-end: configure o Cloudflare para modo "Full (Strict)" e emita um certificado Let's Encrypt no NPM

---

### Problemas de WebSocket

**Sintoma:** o Guacamole abre a interface mas a sessão remota não carrega, ou desconecta imediatamente com erro.

**Diagnóstico:**
1. Abra o DevTools do navegador (F12) → aba Network
2. Procure por requisições `websocket-tunnel` com status 101
3. Se o status for diferente de 101, o WebSocket não está sendo estabelecido

**Causas e soluções:**
- **WebSocket Support não habilitado no NPM**: edite o Proxy Host e habilite a opção
- **Timeout**: adicione `proxy_read_timeout 3600s; proxy_send_timeout 3600s;` nas configurações avançadas do NPM
- **Cloudflare**: verifique se o WebSocket está habilitado nas configurações do domínio (Network → WebSockets)

---

### Guacamole não abre

**Sintoma:** a URL carrega mas a tela de login não aparece.

**Diagnóstico:**
```bash
docker compose logs guacamole
docker compose logs guacamole-init
```

**Causas comuns:**
- Banco de dados não inicializou corretamente — verifique os logs do `guacamole-init`
- O container `guacamole` ainda está aguardando dependências — aguarde e verifique `docker compose ps`
- `WEBAPP_CONTEXT` incorreto — verifique se está como `ROOT`

---

### Guacamole abre mas não conecta via RDP

**Sintoma:** a sessão RDP inicia mas falha com erro de conexão ou tela preta.

**Diagnóstico:**
- Teste conectividade direta: `docker exec guacd nc -zv IP_WINDOWS 3389`
- Verifique se o firewall do Windows permite RDP
- Verifique se o usuário RDP existe e tem permissão

**Causas comuns:**
- NLA (Network Level Authentication) bloqueando: configure o Guacamole com `security: nla` ou `any`
- Certificado RDP não confiável: configure `ignore-cert: true` na conexão
- Firewall bloqueando a porta 3389 entre o Docker host e o destino

---

### Guacamole abre mas não conecta via SSH

**Sintoma:** a sessão SSH falha na autenticação ou na conexão.

**Diagnóstico:**
- Teste diretamente: `docker exec guacd nc -zv IP_LINUX 22`
- Verifique as credenciais: usuário, senha ou chave privada

**Causas comuns:**
- Chave privada não configurada corretamente (deve ser no formato PEM, sem passphrase ou com passphrase configurada na conexão)
- Servidor SSH não aceita autenticação por senha (`PasswordAuthentication no` no `sshd_config`)
- Firewall bloqueando a porta 22

---

## 14. Boas Práticas

### Organização de diretórios

```
~/docker/
├── proxy/
│   ├── docker-compose.yml
│   └── .env
├── portainer/
│   └── docker-compose.yml
└── guacamole/
    ├── docker-compose.yml
    └── .env
```

Mantenha cada stack em seu próprio diretório. Isso facilita atualizações, backups e troubleshooting independente.

---

### Backup dos volumes

Volumes Docker ficam em `/var/lib/docker/volumes/`. Faça backup regularmente:

```bash
# Backup do banco do Guacamole
docker exec guac-postgres pg_dump \
  -U $POSTGRES_USER \
  -d $POSTGRES_DB \
  > backup_guacamole_$(date +%Y%m%d).sql

# Backup completo de um volume
docker run --rm \
  -v guac_postgres_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/guac_postgres_data_$(date +%Y%m%d).tar.gz /data
```

---

### Use versões fixas em produção

```yaml
# Evite em produção:
image: guacamole/guacamole:latest

# Prefira:
image: guacamole/guacamole:1.5.5
image: postgres:16.3
image: redis:7.2-alpine
```

Tags `latest` podem trazer atualizações incompatíveis silenciosamente. Versões fixas garantem reprodutibilidade e permitem atualizar de forma controlada.

> 💡 Exceção: em ambientes de laboratório e desenvolvimento, `latest` é aceitável pela conveniência.

---

### Uso do arquivo .env

- **Nunca** coloque senhas, tokens ou chaves diretamente no `docker-compose.yml`
- Adicione `.env` ao `.gitignore` se o projeto estiver no Git
- Documente quais variáveis são necessárias em um arquivo `.env.example` sem valores reais:

```bash
# .env.example
POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PASSWORD=
REDIS_PASSWORD=
CLOUDFLARE_TUNNEL_TOKEN=
```

---

### Nomenclatura de containers

Use nomes consistentes e descritivos:

```yaml
container_name: guac-postgres    # produto-componente
container_name: guacamole        # produto principal
container_name: nginx-proxy-manager
```

Evite nomes genéricos como `db`, `app`, `web` que causam confusão quando você tem múltiplas stacks.

---

### Fechar portas de administração

Após concluir a configuração inicial:

- Remova `ports: - "8090:8080"` do Guacamole
- Remova ou bloqueie no firewall a porta `81` (admin do NPM)
- Acesse tudo via domínios configurados no NPM/Cloudflare

```bash
# Verificar portas abertas no servidor
sudo ss -tlnp
```

---

### Atualização das imagens

```bash
# Verificar se há novas versões disponíveis
docker compose pull

# Recriar containers com novas imagens (zero downtime não é garantido)
docker compose up -d --pull always

# Remover imagens antigas
docker image prune -f
```

---

### Senhas seguras

Use sempre senhas geradas aleatoriamente:

```bash
# Gerar senha de 32 caracteres
openssl rand -base64 32

# Ou com apenas caracteres alfanuméricos
openssl rand -hex 24
```

---

### Monitoramento

Considere adicionar monitoramento dos containers:

```bash
# Status geral
docker compose ps

# Uso de recursos
docker stats

# Logs em tempo real de todas as stacks
docker compose logs -f --tail=50
```

---

### Habilite TOTP (2FA) para todos os usuários do Guacamole

A variável `TOTP_ENABLED: "true"` já está configurada no Compose fornecido. Certifique-se de que:

1. Todos os usuários configurem o TOTP no primeiro login
2. Senhas de recuperação sejam armazenadas com segurança
3. A conta `guacadmin` padrão seja desabilitada ou renomeada após criar seu usuário pessoal

---

> 📝 **Referências**
> - [Documentação oficial do Apache Guacamole](https://guacamole.apache.org/doc/gug/)
> - [Documentação do Nginx Proxy Manager](https://nginxproxymanager.com/guide/)
> - [Cloudflare Tunnel — Documentação](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
> - [Docker Documentation](https://docs.docker.com/)
> - [Portainer Documentation](https://docs.portainer.io/)
