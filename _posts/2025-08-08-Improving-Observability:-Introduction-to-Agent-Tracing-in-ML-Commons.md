---
layout: post
title: "Improving Observability: Introduction to Agent Tracing in ML Commons"
authors:
  - chrlaii
  - pyek-bot
  - ylwu
  - kolchfa
date: 2025-08-08
categories:
  - technical-posts
meta_keywords: Agent Tracing, OpenTelemetry, Observability, ML Commons, Trace Visualization, OpenSearch Dashboards, Data Prepper, Agent Debugging
meta_description: Learn how to set up comprehensive agent tracing and visualization in OpenSearch using OpenTelemetry, Data Prepper, and OpenSearch Dashboards for enhanced observability of ML Commons agents.
---

As AI agents become increasingly complex and integral to modern applications, the need for comprehensive observability into their execution has never been more critical. OpenSearch ML Commons agents, particularly the plan-execute-reflect agent, can involve intricate multi-step workflows with branching logic and complex tool interactions. Traditional logging and basic trace systems fall short when it comes to understanding these sophisticated agent behaviors.

In this post, we'll explore how to implement comprehensive agent tracing and visualization in OpenSearch using OpenTelemetry, Data Prepper, and OpenSearch Dashboards. This solution provides deep insights into agent execution flows, enabling better debugging, performance optimization, and understanding of complex agent workflows.

## The Challenge of Agent Observability

Modern AI agents, especially those built with the plan-execute-reflect pattern, present unique observability challenges:

* **Complex Execution Flows**: Agents can have non-linear execution paths with branching, loops, and parallel operations
* **Multi-Agent Interactions**: Plan-execute-reflect agents involve multiple sub-agents (planner, executor) working together
* **Tool Dependencies**: Agents interact with various tools and external services, creating complex dependency chains
* **Performance Bottlenecks**: Identifying slow operations and resource usage patterns across distributed agent workflows
* **Debugging Complexity**: Understanding why agents make specific decisions or fail requires detailed execution context

Traditional approaches like simple logging or basic trace systems struggle to capture the full complexity of agent workflows. They often provide only linear, step-by-step views that don't reflect the true nature of agent execution.

## Solution Overview: OpenTelemetry-Based Agent Tracing

OpenSearch introduces comprehensive agent tracing capabilities built on OpenTelemetry standards. This solution provides:

* **Standardized Trace Collection**: Leverages OpenTelemetry's industry-standard approach to trace collection
* **Rich Metadata Capture**: Captures detailed information about agent operations, tool usage, and performance metrics
* **Flexible Visualization**: Supports both waterfall/list views and graph-based visualizations
* **Integration with Existing Infrastructure**: Works seamlessly with OpenSearch's observability stack

The architecture consists of three main components:

1. **Trace Capture**: OpenTelemetry instrumentation in ML Commons agents
2. **Trace Processing**: OpenTelemetry Collector and Data Prepper for data transformation
3. **Trace Visualization**: OpenSearch Dashboards for viewing and analyzing traces

## Key Benefits of Agent Tracing

Implementing comprehensive agent tracing provides several key benefits that address the challenges of agent observability:

### Enhanced Debugging and Troubleshooting

* **Detailed Execution Context**: See exactly what the agent was doing when issues occurred
* **Performance Analysis**: Identify slow operations and bottlenecks in agent workflows
* **Error Tracking**: Understand why agents fail and how to fix them
* **Root Cause Analysis**: Trace complex failures through multi-step agent processes

### Improved Development and Optimization

* **Iterative Improvement**: Analyze agent behavior to improve prompts and tool selection
* **A/B Testing**: Compare different agent configurations and strategies
* **Validation**: Verify that agents are making correct decisions and following expected paths
* **Resource Optimization**: Monitor token consumption, API costs, and performance metrics

### Operational Insights and Monitoring

* **Resource Usage Tracking**: Monitor token consumption across agent operations
* **Tool Effectiveness Analysis**: Understand which tools are most valuable for different tasks


## Setting Up Agent Tracing

Let's walk through setting up a complete agent tracing environment using Docker Compose.

### Prerequisites

Before starting, ensure you have:
* Docker and Docker Compose installed
* Basic understanding of OpenSearch and OpenTelemetry concepts
* Access to the ML Commons agent tracing configuration files

### Step 1: Create the Configuration Directory

```bash
mkdir opensearch-tracing
cd opensearch-tracing
```

### Step 2: Configure Docker Compose

Create a `docker-compose.yml` file that orchestrates all the services required for agent tracing:

```yaml
version: '3'
services:
  opensearch-node1:
    image: opensearchproject/opensearch:3.1.0
    container_name: opensearch-node1
    environment:
      - cluster.name=opensearch-cluster
      - node.name=opensearch-node1
      - discovery.type=single-node
      - bootstrap.memory_lock=true
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m -Dopensearch.experimental.feature.telemetry.enabled=true"
      - OPENSEARCH_INITIAL_ADMIN_PASSWORD=MyPassword123!
      - opensearch.experimental.feature.telemetry.enabled=true
      - telemetry.feature.tracer.enabled=true
      - telemetry.tracer.enabled=true
      - telemetry.tracer.sampler.probability=1.0
      - telemetry.otel.tracer.span.exporter.class=io.opentelemetry.exporter.otlp.trace.OtlpGrpcSpanExporter
      - plugins.ml_commons.tracing_enabled=true
      - plugins.ml_commons.agent_tracing_enabled=true
    ulimits:
      memlock:
        soft: -1
        hard: -1
      nofile:
        soft: 65536
        hard: 65536
    volumes:
      - opensearch-data1:/usr/share/opensearch/data
    command: >
      bash -c "
      bin/opensearch-plugin remove opensearch-skills; 
      bin/opensearch-plugin remove opensearch-ml; 
      bin/opensearch-plugin install --batch telemetry-otel --batch file:///usr/share/opensearch/ml-plugin/opensearch-ml-3.1.0.0-SNAPSHOT.zip; 
      OPENSEARCH_LOG4J_CONFIG_FILE=/usr/share/opensearch/config/telemetry-log4j2.xml ./opensearch-docker-entrypoint.sh opensearch"
    ports:
      - 9200:9200
      - 9600:9600
    networks:
      - opensearch-net
    depends_on:
      - otel-collector
    extra_hosts:
      - "localhost:172.17.0.1"

  opensearch-dashboards:
    image: opensearchproject/opensearch-dashboards:3.1.0
    container_name: opensearch-dashboards
    ports:
      - 5601:5601
    expose:
      - "5601"
    environment:
      OPENSEARCH_HOSTS: '["http://opensearch-node1:9200"]'
      DISABLE_SECURITY_DASHBOARDS_PLUGIN: "true"
    networks:
      - opensearch-net
    depends_on:
      - opensearch-node1

  data-prepper:
    restart: unless-stopped
    container_name: data-prepper
    image: opensearchproject/data-prepper:2
    volumes:
      - ./data-prepper-config.yaml:/usr/share/data-prepper/config/data-prepper-config.yaml
      - ./pipelines.yaml:/usr/share/data-prepper/pipelines/pipelines.yaml
      - ./ml_agent_trace.json:/usr/share/data-prepper/ml_agent_trace.json
    ports:
      - "21890:21890"
    networks:
      - opensearch-net

  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    container_name: otel-collector
    command: ["--config=/etc/otel-collector-config.yaml"]
    volumes:
      - ./otel-collector-config.yaml:/etc/otel-collector-config.yaml
    ports:
      - "4317:4317"
      - "4318:4318"
    networks:
      - opensearch-net
    depends_on:
      - data-prepper

volumes:
  opensearch-data1:

networks:
  opensearch-net:
```

**Key Configuration Points:**

* **Environment Variables**: The OpenSearch configuration includes critical environment variables for enabling agent tracing:
  * `opensearch.experimental.feature.telemetry.enabled=true`
  * `telemetry.feature.tracer.enabled=true`
  * `plugins.ml_commons.tracing_enabled=true`
  * `plugins.ml_commons.agent_tracing_enabled=true`

* **Volume Mounts**: Data Prepper expects configuration files to be mounted directly to specific paths inside the container

### Step 3: Configure OpenTelemetry Collector

Create `otel-collector-config.yaml` to configure the collector for receiving and processing traces:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  filter/traces:
    spans:
      include:
        match_type: regexp
        attributes:
          - key: service.type
            value: tracer
  batch/traces:
    timeout: 5s
    send_batch_size: 50

exporters:
  debug:
    verbosity: detailed
  otlp/data-prepper:
    endpoint: data-prepper:21890
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [filter/traces, batch/traces]
      exporters: [debug, otlp/data-prepper]
```

### Step 4: Configure Data Prepper

Create `pipelines.yaml` to define how traces are processed and stored:

```yaml
entry-pipeline:
  workers: 8
  source:
    otel_trace_source:
      ssl: false
      authentication:
        unauthenticated:
  buffer:
    bounded_blocking:
      buffer_size: 512
      batch_size: 8
  sink:
    - pipeline:
        name: "raw-trace-pipeline"
    - pipeline:
        name: "service-map-pipeline"

raw-trace-pipeline:
  workers: 8
  source:
    pipeline:
      name: "entry-pipeline"
  buffer:
    bounded_blocking:
      buffer_size: 512
      batch_size: 64
  processor:
    - otel_trace_raw:
    - otel_trace_group:
        hosts: [ "http://opensearch-node1:9200" ]
        username: "admin"
        password: "MyPassword123!"
  sink:
    - opensearch:
        hosts: ["http://opensearch-node1:9200"]
        insecure: true
        username: admin
        password: MyPassword123!
        index_type: custom
        index: otel-v1-apm-span-agent
        template_file: ml_agent_trace.json
        template_type: index-template

service-map-pipeline:
  workers: 8
  source:
    pipeline:
      name: "entry-pipeline"
  processor:
    - service_map_stateful:
        window_duration: 360
  buffer:
    bounded_blocking:
      buffer_size: 512
      batch_size: 8
  sink:
    - opensearch:
        hosts: ["http://opensearch-node1:9200"]
        insecure: true
        username: admin
        password: MyPassword123!
        index_type: trace-analytics-service-map
```

Create `data-prepper-config.yaml`:

```yaml
ssl: false
```

### Step 5: Configure Index Mapping

The `ml_agent_trace.json` file defines the custom index mapping for agent traces. This file should be copied from the ML Commons documentation and mounted in the Data Prepper container.

### Step 6: Start the Services

Start all services:

```bash
docker-compose up -d
```

Verify services are running:

```bash
docker-compose ps
```

## Understanding Agent Trace Data

Agent traces follow the OpenTelemetry span format, capturing detailed information about each execution step. Here's what gets captured:

### Trace Structure

Each agent execution creates a trace containing multiple spans:

* **Root Span**: Represents the entire agent execution
* **Child Spans**: Represent individual steps like planning, tool calls, model interactions
* **Attributes**: Metadata about the operation (agent type, tool name, model used, etc.)
* **Status**: Success/failure information

### Key Trace Attributes

Agent traces include rich metadata that provides insights into agent execution. Here's an example of some key information captured:

```json
{
  "name": "agent.llm_call",
  "traceId": "f35d6432f439e762cb60ed805d925953",
  "spanId": "7a15426d9d66705f",
  "parentSpanId": "5b5a69676f551ba4",
  "startTime": "2025-07-03T23:09:33.267522101Z",
  "endTime": "2025-07-03T23:09:35.682344019Z",
  "durationInNanos": 2414821918,
  "span.attributes": {
    "service@type": "tracer",
    "gen_ai@operation@name": "chat",
    "gen_ai@system": "aws.bedrock",
    "gen_ai@usage@total_tokens": "1525",
    "gen_ai@agent@task": "For the given objective, come up with a simple step by step plan...",
    "gen_ai@agent@result": "{\"steps\": [...], \"result\": \"\"}"
  }
}
```

This metadata captures essential information about agent operations, LLM interactions, timing, and results, enabling comprehensive analysis of agent behavior and performance.

## Visualizing Agent Traces

OpenSearch Dashboards provides multiple views for analyzing agent traces:

### Table View

The table view displays each span as a row with semi-customizable columns. For agent traces, useful columns include:

* Span ID and Trace ID
* Duration (ms)
* Agent operation name
* Token usage
* Agent task and result
* Tool information

### Timeline/Waterfall View

The timeline view shows traces chronologically, displaying the sequence of spans as they occurred. Each span is clickable, revealing detailed information about that specific operation.

### Hierarchical Tree View

The tree view organizes spans in a hierarchical structure, reflecting parent-child relationships between operations. This is particularly useful for understanding the relationship between planner and executor agents.

### Custom Graph Visualization

For more advanced analysis, you can create custom Vega visualizations to show agent execution as directed graphs. A pre-built Vega visualization implementation is available in the ML Commons tutorials documentation as `trace-graph-vega.json`, which provides a comprehensive graph view of agent execution flows.

To use this visualization:
1. Copy the Vega specification from `trace-graph-vega.json`
2. Paste it into the Vega editor in OpenSearch Dashboards
3. Update the `traceId` parameter to match your specific trace
4. Customize the visualization as needed for your use case

## Runtime Configuration

You can enable or disable agent tracing at runtime using cluster settings:

```bash
curl -X PUT "localhost:9200/_cluster/settings" -H 'Content-Type: application/json' -d'
{
  "persistent": {
    "plugins.ml_commons.agent_tracing_enabled": true
  }
}'
```

This allows you to turn tracing on or off without restarting your cluster.

## Troubleshooting

Common issues and solutions:

### Traces Not Appearing

* Check OpenTelemetry Collector logs: `docker-compose logs otel-collector`
* Verify tracing is enabled: Check cluster settings
* Ensure proper configuration: Validate all configuration files

### Performance Issues

* Reduce sampling rate for high-volume environments
* Optimize buffer sizes in Data Prepper
* Monitor resource usage of tracing components

### Visualization Problems

* Verify index creation: `curl localhost:9200/_cat/indices`
* Check index template: `curl localhost:9200/_index_template`
* Ensure proper field mappings in the trace index

## Real-World Example: Agent Tracing in Action

When you build and run agents normally, they automatically create traces as long as the tracing settings are enabled. For example, when you create a plan-execute-reflect agent following the [tutorial](https://docs.opensearch.org/latest/tutorials/gen-ai/agents/build-plan-execute-reflect-agent/) or run it as shown in the [intelligent troubleshooting blog post](https://opensearch.org/blog/intelligent-troubleshooting-using-opensearch-3-0s-plan-execute-reflect-agent/), the agent will generate comprehensive traces that capture every step of its execution.

These traces provide valuable insights into agent behavior, including performance bottlenecks, error patterns, decision points, and tool usage effectiveness. By analyzing the trace data, you can understand exactly what the agent was doing, identify issues, and optimize its performance.

## Conclusion

Agent tracing and visualization in OpenSearch provides a powerful foundation for understanding and optimizing AI agent behavior. By leveraging OpenTelemetry standards and OpenSearch's observability capabilities, you can gain deep insights into agent execution flows, performance characteristics, and decision-making processes.

The combination of comprehensive trace capture, flexible storage options, and rich visualization capabilities makes it possible to debug complex agent workflows, optimize performance, and improve the overall reliability of AI-powered applications.

Whether you're developing plan-execute-reflect agents, conversational agents, or other agent types, the tracing system provides the observability you need to build robust, reliable AI applications.

## Next Steps

To get started with agent tracing:

1. **Set up the environment**: Follow the configuration steps outlined in this post
2. **Enable tracing**: Configure your agents to use the tracing system
3. **Create dashboards**: Build custom visualizations for your specific use cases
4. **Monitor and optimize**: Use the insights to improve your agent implementations

For more information about agent tracing and ML Commons, see the [ML Commons documentation](https://docs.opensearch.org/docs/latest/ml-commons-plugin/) and [OpenSearch Observability documentation](https://docs.opensearch.org/docs/latest/observing-your-data/).

We welcome your contributions! If you have use cases or improvements to share, consider contributing to the OpenSearch project or sharing your experiences with the community.
