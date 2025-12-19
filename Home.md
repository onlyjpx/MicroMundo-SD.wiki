# Reino dos Magos — Etapa 3 (TCP + JSON)

## O que foi implementado

- Comunicação **exclusivamente via sockets TCP** usando **mensagens JSON** em formato **NDJSON** (1 JSON por linha).
- Arquitetura baseada em mensagens com separação explícita:
  - `kind = COMMAND` (intenções do cliente)
  - `kind = EVENT` (notificações do servidor)
- Comunicação assíncrona:
  - cada conexão tem thread de leitura + fila/thread de escrita (`util.tcp.JsonTcpConnection`)
- Fluxo contínuo:
  - o `ServidorMundo` emite periodicamente `EVENT WORLD_STATE` em ticks (mesmo sem novos comandos)
- Mecanismo básico de nomenclatura:
  - `nameservice.NameService` registra e resolve nomes lógicos (`MUNDO`)

## Fluxo do sistema (em termos de código)

### 1) Ponto de entrada

- `src/Main.java` escolhe o modo:
  - `demo` (padrão): `demo.DemoEtapa3`
  - `ns`: `nameservice.NameService`
  - `mundo`: `servidor.ServidorMundo`
  - `mago`: `mago.Mago`

### 2) Demo (orquestração em uma JVM)

- `demo/DemoEtapa3.java` sobe, nessa ordem:
  1. `NameService` (thread `demo-ns`)
  2. `ServidorMundo` (thread `demo-mundo`), que tenta `NS_REGISTER` do serviço `MUNDO`
  3. Espera o `MUNDO` aparecer via `NameServiceClient.resolve` (evita corrida de startup)
  4. Cria magos via `mago/MagoFactory` (tipos/energias diferentes) e inicia as threads
  5. Abre o console do usuário (`ConsoleUsuarioEtapa3`); ao `quit`, a demo encerra o processo

### 3) Transporte TCP assíncrono (NDJSON)

- Cada conexão TCP usa `util.tcp.JsonTcpConnection`:
  - 1 thread de leitura (`tcp-json-reader-*`): faz `readLine()` e desserializa `Message`
  - 1 thread de escrita (`tcp-json-writer-*`): consome uma fila e envia JSON + `\n`
- Servidores TCP (`NameService` e `ServidorMundo`) aceitam sockets com `util.tcp.JsonTcpServer`:
  - thread `tcp-accept-loop-<port>` aceita conexões
  - cada conexão é entregue a um handler em thread do pool

### 4) NameService (registro e resolução)

- `nameservice/NameService.java` mantém um mapa `name -> (host,port)`.
- Fluxo:
  - Cliente envia `COMMAND NS_REGISTER {name,host,port}` → servidor responde `EVENT NS_REGISTERED {ok,name}`
  - Cliente envia `COMMAND NS_RESOLVE {name}` → servidor responde `EVENT NS_RESOLVED {ok,name,host,port}`
- `nameservice/NameServiceClient.java` é um cliente “simples”: abre socket, envia command e faz `poll()` com timeout.

### 5) Mundo (tick contínuo + comandos)

- `servidor/ServidorMundo.java` mantém:
  - estado dos magos (posição, direção, energia, ataquesRecebidos)
  - lista de sessões/conexões (`JsonTcpConnection`) para broadcast
- Fluxo principal:
  - Ao receber `COMMAND WORLD_JOIN`, cria estado do mago e emite `EVENT MAGE_JOINED` (broadcast)
  - Ao receber `COMMAND MAGE_SET_DIRECTION`, atualiza `dx/dy` do mago
  - A cada tick (scheduler `world-tick`, 250ms): atualiza posições e emite `EVENT WORLD_STATE` (broadcast)

### 6) Mago (cliente autônomo)

- `mago/Mago.java` (thread por mago):
  1. resolve o `MUNDO` via `NameServiceClient.resolve` com retry
  2. abre conexão TCP persistente com o Mundo
  3. envia `COMMAND WORLD_JOIN {name,energia}`
  4. em loop, envia `COMMAND MAGE_SET_DIRECTION {dx,dy}` periodicamente
  5. recebe `EVENT WORLD_STATE` (por padrão imprime; na demo interativa, `verbose=false` para não poluir o prompt)

### 7) Console do usuário (ataque)

- `demo/ConsoleUsuarioEtapa3.java`:
  - resolve o `MUNDO` via NameService e mantém conexão TCP
  - espelha o último `WORLD_STATE` para permitir `list/select/attack`
  - por padrão oculta ticks (`interagir`); `watch` mostra ticks com throttle
- Ao `attack`, envia `COMMAND WORLD_ATTACK {attacker}`.
- O Mundo aplica a regra: todos os magos com energia menor perdem energia fixa e têm `ataquesRecebidos++`.

## Fluxos de comunicação mais importantes (quem envia o quê, por quê, impacto)

### Descoberta e endereçamento (NameService)

- **Quem envia:** `ServidorMundo` → `NameService`
  - **O quê:** `COMMAND NS_REGISTER {name:"MUNDO", host, port}`
  - **Por quê:** publicar o endpoint do Mundo para que clientes não dependam de porta fixa hard-coded.
  - **Impacto:** magos/usuário conseguem localizar o Mundo por nome lógico.

- **Quem envia:** `Mago` e `ConsoleUsuarioEtapa3` → `NameService`
  - **O quê:** `COMMAND NS_RESOLVE {name:"MUNDO"}`
  - **Por quê:** descobrir o `host:port` atual do Mundo.
  - **Impacto:** permite trocar host/porta do Mundo sem mudar clientes; na demo existe retry/espera para evitar corrida.

### Entrada no mundo (join)

- **Quem envia:** `Mago` → `ServidorMundo`
  - **O quê:** `COMMAND WORLD_JOIN {name, energia}`
  - **Por quê:** anunciar presença e energia inicial (criada via `MagoFactory`).
  - **Impacto:** Mundo cria o estado do mago e passa a incluí-lo nos snapshots.

- **Quem envia:** `ServidorMundo` → todos os clientes conectados
  - **O quê:** `EVENT MAGE_JOINED {name,x,y}`
  - **Por quê:** confirmar e notificar que um mago entrou.
  - **Impacto:** observadores (incluindo usuário) conseguem ver entradas imediatamente.

### Movimento contínuo (direção + ticks)

- **Quem envia:** `Mago` → `ServidorMundo` (periodicamente)
  - **O quê:** `COMMAND MAGE_SET_DIRECTION {dx,dy}`
  - **Por quê:** expressar intenção de movimento (COMMAND = intenção).
  - **Impacto:** mundo atualiza `dx/dy` e aplica no próximo tick.

- **Quem envia:** `ServidorMundo` → todos os clientes conectados (periodicamente)
  - **O quê:** `EVENT WORLD_STATE {tick,w,h,magos:[...]}`
  - **Por quê:** publicar um snapshot do estado global (EVENT = notificação).
  - **Impacto:** cria o “feed” contínuo do sistema; clientes podem apenas reagir aos eventos sem pedir estado.

### Interação do usuário (ataque)

- **Quem envia:** `ConsoleUsuarioEtapa3` → `ServidorMundo`
  - **O quê:** `COMMAND WORLD_ATTACK {attacker}`
  - **Por quê:** permitir uma ação disparada pelo usuário.
  - **Impacto:** o Mundo aplica a regra do ataque (atinge quem tem energia menor) e atualiza `energia/ataquesRecebidos`.

- **Quem envia:** `ServidorMundo` → todos os clientes conectados
  - **O quê:** `EVENT ATTACK_PERFORMED {...}` (ou `ATTACK_REJECTED {...}` para o solicitante)
  - **Por quê:** notificar resultado do comando.
  - **Impacto:** usuários/observadores veem os efeitos; os efeitos também aparecem no próximo `WORLD_STATE`.

## Fluxo contínuo de dados (como o projeto aborda)

- O fluxo contínuo é implementado pelo **tick do Mundo** (`ServidorMundo`): a cada 250ms ele evolui o estado e emite `EVENT WORLD_STATE`, mesmo sem receber novos comandos.
- Isso separa claramente:
  - **COMMANDs**: mudanças de intenção/entrada/ação (ex.: direção, join, ataque).
  - **EVENTs**: stream de atualizações do estado (ex.: `WORLD_STATE`).
- No console do usuário, o stream pode ser observado com `watch` (com throttle para não travar o prompt) ou ocultado com `interagir`.

## Mecanismo de nomenclatura (processos)

### O que é armazenado

- O `NameService` mantém um registro em memória: `nomeLogico -> (host, port)`.
- Exemplo: `MUNDO -> 127.0.0.1:9000`.

### Como componentes se registram e se encontram

- O `ServidorMundo` tenta registrar ao iniciar:
  - envia `NS_REGISTER` com `name="MUNDO"` e seu endpoint.
- `Mago` e `ConsoleUsuarioEtapa3` resolvem antes de conectar:
  - enviam `NS_RESOLVE` com `name="MUNDO"` e recebem `host/port`.

### Como as informações são acessadas

- O acesso é via TCP+NDJSON usando mensagens JSON.
- Cliente típico: `nameservice/NameServiceClient.java` (abre socket, envia command, aguarda `EVENT` de resposta com timeout).

## Protocolo (resumo)

### NameService
- `COMMAND NS_REGISTER { name, host, port }`
- `COMMAND NS_RESOLVE { name }`
- `EVENT NS_REGISTERED { ok, name }`
- `EVENT NS_RESOLVED { ok, name, host, port }`

### Mundo
- `COMMAND WORLD_JOIN { name, energia }`
- `COMMAND MAGE_SET_DIRECTION { dx, dy }`
- `COMMAND WORLD_ATTACK { attacker }`
- `EVENT MAGE_JOINED { name, x, y }`
- `EVENT WORLD_STATE { tick, w, h, magos:[{name,x,y,energia,ataquesRecebidos}] }`
- `EVENT ATTACK_PERFORMED { attacker, attackerEnergy, danoEnergia, victims:[{name,energiaAntes,energiaDepois}] }`
- `EVENT ATTACK_REJECTED { reason, attacker }`

## Como executar (Windows PowerShell)

### Compilar sem instalar Maven (Maven Wrapper)

Se você não tem `mvn` instalado, use o wrapper do projeto:

```powershell
cd "<pasta-do-projeto>"
./mvnw.cmd -v
./mvnw.cmd -q test
```

### 1) Rodar a demo (interativa)

```powershell
cd "<pasta-do-projeto>"
./mvnw.cmd -q -DskipTests compile exec:java
```

Isso executa `Main` (default: `demo`). Ele sobe:
- `NameService`
- `ServidorMundo`
- alguns `Mago`s

e abre um console interativo do usuário.

Para sair, use `quit` (ou `Ctrl+C`).

### Observação importante (processo vs thread)

- No modo `demo`, `NameService` e `ServidorMundo` rodam como **threads** dentro do mesmo processo/JVM (apenas para facilitar a demonstração).
- No modo “processos separados”, cada um roda como **processo/JVM** separado (o comportamento do sistema e o protocolo TCP são os mesmos).

## Interação do usuário (console)

Ao rodar a demo interativa, use os comandos:
- `watch` (ver ticks do `WORLD_STATE`)
- `interagir` (ocultar ticks e focar em comandos)
- `list` (listar magos e energia)
- `select <nome>` (selecionar mago atacante)
- `attack` (ataca: todos os magos com energia menor recebem o ataque)
- `quit`

Mecânica aplicada no servidor:
- cada mago atingido perde `danoEnergia=5` de energia (nunca fica abaixo de 0)
- ninguém “morre”/é removido

### 2) Processos separados (3 terminais)

Terminal 1 (NameService):
```powershell
cd "<pasta-do-projeto>"
./mvnw.cmd -q -DskipTests compile exec:java -Dexec.args=ns
```

Terminal 2 (Servidor Mundo):
```powershell
cd "<pasta-do-projeto>"
./mvnw.cmd -q -DskipTests compile exec:java -Dexec.args=mundo
```

Terminal 3 (Mago):
```powershell
cd "<pasta-do-projeto>"
./mvnw.cmd -q -DskipTests compile exec:java -Dexec.args='mago Merlin 120 localhost 8000'
```

Opcional: Terminal 4 (Usuário/console interativo):
```powershell
cd "<pasta-do-projeto>"
./mvnw.cmd -q -DskipTests compile exec:java -Dexec.args=demo
```

> Nota: o console do usuário só é iniciado automaticamente na `demo`. No modo separado, o foco é validar o fluxo TCP entre processos; se você quiser, pode rodar a `demo` em outro terminal para usar o console, desde que as portas não conflitem.

> Observação: a estrutura de diretórios deste projeto não está no padrão `src/main/java`. Se você for usar Maven puro, pode ser necessário ajustar o `pom.xml` para compilar `src/`.
