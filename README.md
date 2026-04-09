# DEIChain: Sistema de Simulação de Blockchain de Alto Desempenho

O **DEIChain** é um simulador de rede Blockchain desenvolvido em C para ambientes Linux, focado no estudo de **Sistemas Operativos** e computação concorrente. O sistema demonstra a orquestração complexa de múltiplos processos, gestão de memória partilhada, sincronização fina com semáforos e comunicação inter-processos (IPC) robusta.

---

## Arquitetura e Ecossistema do Sistema

A arquitetura baseia-se num modelo de micro-serviços simulados por processos independentes que partilham um estado global seguro.

### 1. O Núcleo (Controller)
O `controller.c` atua como o **Kernel do Sistema**. 
- **Bootstrapping:** Lê o ficheiro `config.cfg`, aloca os segmentos de memória partilhada (SHM) para o *Ledger* e a *Pool*, e inicializa os arrays de semáforos.
- **Orquestração:** Faz o `fork()` e `exec()` dos sub-sistemas (Miners, Validator, Statistics).
- **Graceful Shutdown:** Gere sinais (`SIGINT`) para garantir que todos os recursos IPC são libertados, evitando fugas de memória no sistema operativo.

### 2. Motor de Mineração (Miners & Threads)
Cada processo Miner é uma unidade de computação paralela:
- **Modelo de Threads:** Utiliza `pthreads` para realizar o *Proof of Work* (PoW) sem bloquear o processo principal.
- **Concorrência:** As threads competem pela *Transaction Pool* usando semáforos POSIX para garantir que duas threads não mineram a mesma transação simultaneamente.
- **PoW:** Implementa algoritmos de hash SHA-256 (via OpenSSL) com níveis de dificuldade dinâmicos.

### 3. Validação Hierárquica (Validator)
O Validator é o "guardião" do Ledger:
- **Comunicação via Pipes:** Recebe candidatos a blocos através de um *Named Pipe* (FIFO) de escrita múltipla e leitura única.
- **Integridade:** Verifica a validade do hash do bloco anterior (encadeamento) e a autenticidade das transações antes da persistência no Ledger partilhado.

### 4. Monitorização e Telemetria (Statistics)
Um processo dedicado à observabilidade:
- **Message Queues:** Utiliza filas de mensagens IPC para receber eventos de mineração em tempo real sem impactar a performance dos Miners.
- **Análise On-Demand:** Reage ao sinal `SIGUSR1` para gerar um relatório instantâneo da saúde da rede, recompensas acumuladas e rácio de blocos válidos/inválidos.

---

## Especificações Técnicas (IPCs & Sincronização)

| Recurso | Mecanismo | Finalidade |
| :--- | :--- | :--- |
| **Transaction Pool** | Shared Memory | Buffer circular onde as transações aguardam mineração. |
| **Blockchain Ledger** | Shared Memory | Base de dados persistente em memória contendo todos os blocos validados. |
| **Acesso ao Ledger** | Semáforos | Mutexes que impedem condições de corrida (Race Conditions) na escrita de novos blocos. |
| **Comunicação Miner->Validator** | Named Pipe (FIFO) | Fluxo de dados unidirecional para submissão de blocos. |
| **Telemetria** | Message Queue | Envio de estatísticas de sucesso/falha de cada Miner. |
| **Log do Sistema** | Mutex Protegido | Ficheiro `DEIChain_log.txt` com escrita sincronizada entre múltiplos processos. |

---

## Guia de Instalação e Execução

### Pré-requisitos
Certifique-se de que possui as ferramentas de compilação e as bibliotecas de criptografia instaladas:
```bash
sudo apt-get update
sudo apt-get install build-essential libssl-dev
```

### Compilação
O projeto utiliza um Makefile otimizado:

```bash
make        # Compila todos os binários
make clean  # Remove binários e ficheiros temporários
```

### Configuração
Edite o ficheiro `config.cfg` para ajustar a carga do sistema:

- `NUM_MINERS`: Quantidade de processos de mineração.
- `POOL_SIZE`: Capacidade da fila de transações.
- `TRANSACTION_PER_BLOCK`: Densidade de cada bloco.

### Fluxo de Trabalho Recomendado
Inicie o sistema central:

```bash
./controller
```

Num terminal adjacente, inicie o gerador de carga:

```bash
./TXgen
```

Para monitorizar, envie o sinal de estatísticas:

```bash
kill -SIGUSR1 $(pidof controller)
```

### Gestão de Erros e Robustez
O sistema foi desenhado para ser resiliente:

- **Zombies:** O Controller monitoriza os processos filhos e faz a limpeza automática de processos terminados.
- **IPC Cleanup:** Em caso de erro crítico, o script `kill_ipcs.sh` garante que nenhum recurso de memória partilhada fica "órfão", o que é vital em servidores partilhados.
- **Logs Detalhados:** Cada evento, desde a criação de uma thread até à validação de um hash, é registado com timestamp e ID do processo.