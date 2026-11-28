# Monitoramento e Observabilidade — QuickPizza (DevOps Tools)

Projeto prático desenvolvido para a disciplina de **DevOps Tools (UVV)**, focado na conteinerização, monitoramento de métricas, verificação de disponibilidade, alertas automatizados e testes de carga utilizando a aplicação open-source **QuickPizza** (`grafana/quickpizza`).

---

## 1. Arquitetura da Solução

A infraestrutura é orquestrada via **Docker Compose** em uma rede bridge dedicada (`quickpizza-net`), com volumes persistentes e política de reinicialização `unless-stopped`.

| Serviço | Container | Porta Host | Função |
| :--- | :--- | :--- | :--- |
| **QuickPizza** | `quickpizza-app` | `3333` | Aplicação web principal (Backend em Go + Frontend). Limitada a **1.0 CPU** e **2 GB de RAM**. |
| **PostgreSQL** | `quickpizza-db` | Interna (`5432`) | Banco de dados relacional para persistência das pizzas geradas. |
| **Prometheus** | `quickpizza-prometheus` | `9090` | Coleta periódica (*scrape* a cada `5s`) das métricas expostas em `/metrics`. |
| **Grafana** | `quickpizza-grafana` | `3000` | Visualização das métricas em dashboard customizado em tempo real. |
| **Uptime Kuma** | `quickpizza-uptime-kuma` | `3001` | Monitoramento HTTP da disponibilidade da aplicação e disparo de alertas para o Discord. |

---

## 2. Pré-requisitos

* [Docker](https://docker.com) instalado e em execução.
* [Docker Compose](https://docker.com) (v2+).
* [Apache JMeter](https://apache.org) (apenas para execução local dos testes de carga).

---

## 3. Como Executar o Ambiente

1. **Clone o repositório:**
   ```bash
   git clone <URL_DO_SEU_REPOSITORIO>
   cd quickpizza
   ```

2. **Configure as variáveis de ambiente:**
   Crie o arquivo `.env` na raiz do projeto a partir do modelo `.env.example` (por segurança, credenciais reais não são versionadas no Git):
   ```bash
   cp .env.example .env
   ```

3. **Construa a imagem e suba todos os containers:**
   ```bash
   docker compose up -d --build
   ```

4. **Acesse os serviços no navegador:**
   * **Aplicação QuickPizza:** `http://localhost:3333`
   * **Prometheus:** `http://localhost:9090`
   * **Grafana:** `http://localhost:3000` (credenciais definidas no `.env`)
   * **Uptime Kuma:** `http://localhost:3001`

---

## 4. Consultas PromQL Utilizadas no Grafana

O dashboard customizado no Grafana atualiza a cada **5 segundos** e utiliza as seguintes consultas diretamente do endpoint `/metrics` da aplicação:

* **Consumo de CPU (%):**
  ```promql
  rate(process_cpu_seconds_total{job="quickpizza"}[1m]) * 100
  ```
  *Calcula a taxa média de consumo de CPU por segundo do processo da aplicação na janela de 1 minuto, convertida para porcentagem.*

* **Consumo de Memória RAM (Bytes/MiB):**
  ```promql
  process_resident_memory_bytes{job="quickpizza"}
  ```
  *Exibe a memória física residente (RSS) alocada pelo container da aplicação em tempo real.*

* **Status da Aplicação (`Online` / `Offline`):**
  ```promql
  up{job="quickpizza"}
  ```
  *Retorna `1` quando o Prometheus consegue coletar métricas da aplicação (mapeado visualmente para **Online** em verde) e `0` quando o serviço está indisponível (**Offline** em vermelho).*

* **Tráfego de Requisições HTTP (req/s):**
  ```promql
  sum(rate(quickpizza_server_http_requests_total{job="quickpizza"}[1m]))
  ```
  *Mede a vazão de requisições HTTP recebidas pelo servidor da aplicação por segundo.*

---

## 5. Cenários de Teste e Análise dos Resultados

### Cenário 1 — Indisponibilidade
* **Procedimento:** O container da aplicação foi interrompido manualmente via `docker compose stop quickpizza`.
* **Comportamento Observado:** Dentro do intervalo de verificação configurado (`20s`), o **Uptime Kuma** identificou falha de conexão (`connect EHOSTUNREACH`), alterou o estado do monitor para **Desligado** e disparou automaticamente a notificação de queda via Webhook para o canal do **Discord**. No **Grafana**, o indicador de status mudou para **Offline**.

---

### Cenário 2 — Recuperação
* **Procedimento:** O container da aplicação foi religado via `docker compose start quickpizza`.
* **Comportamento Observado:** O **Uptime Kuma** detectou o retorno da resposta HTTP `200 OK` (tempo de resposta de `5 ms`), restabeleceu o status para **Ligado** no histórico e enviou o alerta de recuperação para o **Discord**. No **Grafana**, o indicador retornou para **Online**.

---

### Cenário 3 — Teste de Carga com Apache JMeter
* **Configuração do Plano de Teste (`Summary Report.jmx`):**
  * **Número de Threads (Usuários Virtuais):** `150`
  * **Ramp-up Period:** `5` segundos
  * **Loop Count:** `10` iterações por usuário (totalizando **1.500 requisições** para `http://localhost:3333/`).

* **Resultados Obtidos no JMeter (`Summary Report`):**
  * **Total de Amostras (`# Samples`):** `1.500`
  * **Taxa de Erro (`Error %`):** `0.00%` (todas as requisições foram atendidas com sucesso)
  * **Tempo Médio de Resposta (`Average`):** `1 ms` (mínimo `0 ms` / máximo `66 ms`)
  * **Vazão (`Throughput`):** `315.0 requisições/segundo`

* **Análise do Comportamento no Grafana sob Carga:**
  Durante a execução do teste de carga, o dashboard do Grafana registrou claramente o impacto das 1.500 requisições simultâneas:
  * **CPU:** Saltou da média em repouso (~`0.05%`) para um pico de **`1.5%`**, demonstrando alta eficiência do binário compilado em Go dentro do limite de `1.0 CPU`.
  * **Memória RAM:** Manteve-se estável entre **`29 MiB` e `32 MiB`**, operando com ampla folga em relação ao limite máximo de `2 GB` configurado no `docker-compose.yml`.
  * **Tráfego HTTP:** Apresentou um pico acentuado no gráfico de requisições por segundo (`~27 req/s` na média da janela de 1 minuto) sem degradação ou queda do serviço (**Status: Online**).

