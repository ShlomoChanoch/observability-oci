# Laboratório de Observabilidade no OCI

Este Laboratório simples consiste em implementar Prometheus e Grafana com Docker Compose para observar e monitorar instâncias e cluster criados no OCI.

Neste lab, criaremos dois containers com Docker Compose, um para o Prometheus e outro para o Grafana. Porém, é possível instalá-los no seu computador também.

## Monitoramento vs Observabilidade

Enquanto o monitoramento diz o quê está acontecendo e avisa quando algo quebra (reativo), a observabilidade responde por quê aconteceu e permite entender o estado interno do sistema (proativo). O monitoramento é uma parte básica da observabilidade.

Ambas são fundamentais no DevOps, SRE e Engenharia de Plataforma.

## Por quê usar Prometheus?

Se a sua empresa adota uma estratégia de Multicloud (usa OCI junto com AWS, Azure ou Google Cloud) ou mantém infraestrutura Híbrida (on-premises + nuvem), o Prometheus funciona como uma camada universal.

### Com OCI Nativo
Você precisa aprender MQL, que é uma linguagem exclusiva da Oracle. Se amanhã precisar migrar ou espelhar um serviço para outra nuvem, terá que refazer todos os alertas e painéis do zero na linguagem proprietária do outro provedor. Essa opção é melhor se você usa apenas OCI.

#### Seu Cenário
> "Meu ambiente principal é a Oracle Cloud, quero usar os painéis e a estrutura deles e não quero me preocupar em gerenciar servidores de banco de dados para monitoramento."

### Com Prometheus e Grafana
As suas queries (em PromQL), regras de alerta e painéis do Grafana são exatamente os mesmos, independentemente de onde a aplicação esteja rodando.

Embora o MQL da OCI seja incrível para a agregação de infraestrutura, o PromQL (Prometheus Query Language) é considerado a linguagem padrão de fato para o mundo de contêineres e microsserviços.

#### Seu Cenário
> "Tenho uma estratégia de Multicloud e quero usar a mesma ferramenta de monitoramento para todas as minhas aplicações, independentemente de onde elas estejam rodando. Quero ter um Grafana centralizado na minha máquina/empresa rodando queries direto no meu Prometheus, monitorando várias coisas diferentes (inclusive coisas fora da Oracle)."

### Onde a OCI nativa ainda ganha?
Para ser justo, o monitoramento nativo da OCI com MQL tem vantagens imbatíveis em dois cenários.

Primeiro, usando Métricas de Infraestrutura Base. CPU de instâncias Compute, IOPS de Block Volumes, tráfego de redes virtuais (VCN) e status de instâncias do Autonomous Database são métricas que já nascem dentro da OCI e o monitoramento nativo não custa quase nada (ou é gratuito até certo limite), além de não exigir que você gerencie nenhum agente.

Em segundo lugar, alertas baseados em OCI IAM (políticas de acesso) e auditoria de recursos funcionam nativamente de forma muito mais integrada, oferecendo mais Governança e Segurança.

### Usando Ambos

A própria [documentação da Oracle](https://docs.oracle.com/en-us/iaas/management-agents/doc/set-management-agents-collect-prometheus-metrics.html) reflete uma recomendação para as empresas: use o OCI Management Agent para raspar as métricas do Prometheus e jogá-las para dentro do OCI Monitoring.

Fazendo isso, você ganha a riqueza de dados e o ecossistema do Prometheus nas suas aplicações, mas armazena e centraliza tudo na infraestrutura gerenciada da OCI, podendo usar o MQL para cruzar dados da aplicação com os dados da infraestrutura subjacente.

## Passo 1. Criando VM e instalando o Prometheus Node Exporter

Crie uma instância de VM no OCI. Na hora de criar a imagem, uma boa opção é usar:
* Imagem: Oracle Linux 8
* Shape: Ampere (VM.Standard.A1.Flex)
* Oracle Cloud Agents: Compute Instance Run Command (Obrigatório), Compute Instance Monitoring (Recomendado), Block Volume Management (Recomendado)

> Nota: Caso você esteja querendo as ferramentas da Oracle de Observabilidade ao invés do Prometheus e Grafana, é possível instalar o Oracle Management Agent logo ao subir a VM.

Por padrão, a Oracle Cloud bloqueia todas as portas de entrada. Você precisa avisar a rede da OCI que o seu Prometheus local tem permissão para puxar esses dados.

1. No painel da OCI, vá na sua instância e clique na Subnet (Rede) dela.

2. Clique na Security List (Lista de Segurança).

3. Adicione algumas Ingress Rules (Regras de Entrada) com as seguintes configurações:

* **Source CIDR**: O IP público da sua rede local (onde o Prometheus está rodando). Se for apenas para testes rápidos, pode usar 0.0.0.0/0 (libera para o mundo), mas lembre-se de fechar depois por segurança.
* **IP Protocol**: TCP
* **Destination Port Range**: 9100

4. Salve a regra e aguarde alguns minutos para que as mudanças sejam aplicadas. Enquanto isso, entre via SSH na sua VM OCI para garantir que ela está rodando e permita que ela use a porta 9100 para o Node Exporter.

```
sudo firewall-cmd --permanent --add-port=9100/tcp
sudo firewall-cmd --reload
```

5. Agora instale o Node Exporter na sua VM OCI. Siga os seguintes comandos para baixar e rodar o Node Exporter:

```
wget https://github.com/prometheus/node_exporter/releases/download/v*/node_exporter-*.*-amd64.tar.gz

tar xvfz node_exporter-*.*-amd64.tar.gz

cd node_exporter-*.*-amd64

./node_exporter
```

O asterisco (*) deve ser substituído por qualquer versão estável disponível do Node Exporter, que pode ser encontrada na [página de releases do projeto no GitHub](https://github.com/prometheus/node_exporter/).

> Créditos a [Nirav Gandhi e Zubair Ansari](https://blogs.oracle.com/observability/using-oci-management-agents-to-collect-performance-metrics-for-cloud-native-environments) pelas as instruções de como baixar o Node Exporter.

## Passo 2. Configurando o Prometheus e Grafana com Docker Compose

Agora que a VM está expondo as métricas e a rede está liberada, volte para a sua máquina local e suba o Prometheus e o Grafana usando Docker Compose. Não esqueça de ter o `prometheus.yml` na mesma pasta.

`docker-compose.yml`

```
volumes:
  prometheus_data: {}
  grafana_data: {}

networks:
  monitoring:
    driver: bridge # cria uma rede isolada entre o Prometheus e o Grafana

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=15d' # Evita que o Prometheus lote seu disco local indefinidamente
    ports:
      - "9090:9090"
    restart: always
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    user: "1000"
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - "3000:3000"
    restart: always
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false # Segurança básica para evitar cadastros externos      
    depends_on:
      - prometheus
    networks:
      - monitoring
```

`prometheus.yml`
```
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'oci_vm_metrics'
    static_configs:
      - targets: ['IP_PUBLICO_DA_SUA_VM_OCI:9100']
```

1. Cheque se o Prometheus subiu depois do `docker compose up -d`

`http://localhost:9090/`

![01](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/01.png)

2. Se o Prometheus estiver rodando, ele deve estar coletando as métricas do Node Exporter da sua VM OCI. Você pode testar isso indo em `http://localhost:9090/targets` e procurando pelo job `oci_vm_metrics`. Ele deve mostrar o status "UP" para o target com o IP público da sua VM.

![02](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/02.png)

3. Agora acesse o Grafana em `http://localhost:3000/` com o usuário `admin` e a senha `admin` (ou a senha que você definiu na variável de ambiente). Essa senha vai mudar no primeiro login.

![03](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/03.png)

4. No Grafana, adicione o Prometheus como fonte de dados:
Vá em Connections, Data Sources, Add Data Source, escolha Prometheus e configure a URL como `http://prometheus:9090` (porque o Grafana e o Prometheus estão na mesma rede Docker, ele consegue resolver pelo nome do serviço).

5. Salve a fonte de dados. Agora clique no Sinal de + e em Import Dashboard (ou apenas acesse `http://localhost:3000/dashboards/import`), e importe um dashboard pré-feito para Node Exporter, como o [Node Exporter Full](https://grafana.com/grafana/dashboards/1860-node-exporter-full/).

![04](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/04.png)

6. Se tudo estiver certo, o Grafana vai conseguir se conectar ao Prometheus e você poderá criar painéis usando as métricas coletadas da sua VM OCI.

![05](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/05.png)
![06](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/06.png)
![07](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/07.png)
![08](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/08.png)
![09](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/09.png)
![10](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/10.png)
![11](https://github.com/ShlomoChanoch/observability-oci/blob/main/imgs/11.png)


