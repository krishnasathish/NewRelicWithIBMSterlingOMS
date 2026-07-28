# Implementing New Relic on IBM Sterling Order Management System

## Introduction

**To successfully implement New Relic on IBM Sterling Order Management System (OMS), the recommended rollout strategy is to first deploy the New Relic Java agent to all Sterling OMS Java Virtual Machines (JVMs) to capture APM, distributed tracing, and database telemetry, followed by deploying the New Relic Infrastructure agent to all hosts for system metrics and log forwarding, and finally, enabling "Logs in Context" to correlate all telemetry data.** This incremental approach ensures that application performance, host health, and log data can be validated at each stage, providing a comprehensive observability solution for on-premise or hybrid Sterling OMS environments.

**Key Points:**
*   **Sterling OMS Architecture:** The core Sterling OMS application runs on IBM WebSphere Liberty, a Java application server, while asynchronous tasks and integrations are handled by Java-based Agent and Integration Servers that use JMS queues     . This architecture makes the New Relic Java APM agent the primary tool for application-level visibility.
*   **Agent-to-Telemetry Mapping:** The **New Relic Java Agent** provides APM transactions, errors, JVM metrics, and distributed tracing spans by instrumenting the application's bytecode in-process [1]. The **New Relic Infrastructure Agent** is a separate process that collects host metrics (CPU, memory, disk) and acts as a log forwarder, shipping logs to the New Relic platform  .
*   **Log and Trace Correlation:** Full observability is achieved via the **"Logs in Context"** feature, which is not a separate agent but an enrichment process that links log data to the corresponding APM transaction and distributed trace data  . This requires both distributed tracing to be enabled in the Java agent and a log forwarding solution (either via the APM agent or the Infrastructure agent) to be active .
*   **Database Visibility:** The New Relic Java agent automatically captures JDBC metrics and SQL queries within transaction traces . By default, SQL queries are obfuscated, stripping numeric and string literals for security . While the agent can capture query execution plans, this feature is only supported for MySQL and PostgreSQL, not for databases like Oracle or DB2 commonly used with Sterling OMS  .

This report provides a detailed, step-by-step guide for instrumenting each component of the IBM Sterling Order Management System with New Relic. The following sections will cover the specific configurations required for the application servers, agent and integration servers, log forwarding, and database monitoring to establish end-to-end visibility.
## Sterling OMS instrumentation map (where to install/configure what)

To effectively instrument IBM Sterling Order Management System (OMS), you must align New Relic agents with the system's distinct Java-based runtime layers. The architecture consists of a synchronous application server tier running on IBM WebSphere Liberty, complemented by asynchronous Agent and Integration servers that process background tasks and external communications via Java Message Service (JMS) queues    . Each of these Java Virtual Machines (JVMs) is a critical target for the New Relic Java APM agent.

### Core Runtime Layers and Agent Placement

The Sterling OMS platform is segmented into specific functional tiers, each requiring targeted instrumentation to achieve comprehensive end-to-end visibility.

#### 1. Synchronous OMS Runtime (WebSphere Liberty)
*   **Component Role:** This is the primary application server tier that handles all synchronous user-facing and API-driven traffic, such as requests from the Sterling Business Center . It runs the core OMS applications on the IBM WebSphere Liberty Java EE application server  .
*   **New Relic Placement:** The **New Relic Java APM agent** must be attached to the Liberty JVM(s). This is the most critical placement for capturing the performance of core business transactions.

#### 2. Agent Servers (Time-Triggered & Work Queues)
*   **Component Role:** Agent servers are dedicated Java processes that execute asynchronous, time-triggered tasks and other background jobs. They poll for work from internal tables (like `YFS_TASK_Q`) and dedicated JMS "agent queues"   .
*   **New Relic Placement:** The **New Relic Java APM agent** must be attached to each Agent Server JVM. This provides visibility into background job performance, which is often a source of system bottlenecks.

#### 3. Integration Servers (Asynchronous Messaging)
*   **Component Role:** Integration servers are specialized Java processes designed to handle asynchronous communication with external systems. They consume messages from JMS "integration queues" to trigger workflows, such as creating an order from an external system by invoking the `createOrder` API   .
*   **New Relic Placement:** The **New Relic Java APM agent** must be attached to each Integration Server JVM. This is essential for tracing the flow of data from external systems into Sterling OMS.

### Cross-Cutting Instrumentation Touchpoints

Beyond the primary runtime layers, several key technologies are used across the Sterling OMS stack. The New Relic Java agent provides automatic instrumentation for these, ensuring that data flows are traced across architectural boundaries.

*   **JMS Messaging (IBM MQ, ActiveMQ, etc.):** Sterling OMS heavily relies on JMS for decoupling its asynchronous components . The Java agent will automatically instrument JMS message production and consumption, allowing distributed traces to connect transactions that cross from the Liberty server to an Agent or Integration server via a queue  .
*   **JDBC Database Calls:** All three Java runtime layers (Liberty, Agent, and Integration servers) interact with the backend database (e.g., Oracle, DB2) via JDBC. The Java agent's automatic JDBC instrumentation captures SQL query performance as part of transaction traces, providing deep insight into database-related slowdowns .

### Pragmatic Instrumentation Mapping Table

The following table provides a concise map of where to install New Relic components and what telemetry to capture for each part of the Sterling OMS architecture.

| Sterling OMS Runtime Layer | New Relic Agent Placement | Logs to Forward | Traces to Capture | Database Calls to Capture |
| :--- | :--- | :--- | :--- | :--- |
| **Synchronous OMS Runtime** | **Java APM Agent** on Liberty JVMs | Liberty application & server logs | **Web Transactions** for HTTP requests & API calls | All JDBC queries executed by core application logic |
| **Agent Servers** | **Java APM Agent** on Agent Server JVMs | Agent server-specific logs | **Background Transactions** for time-triggered jobs & JMS message processing | All JDBC queries related to background task execution |
| **Integration Servers** | **Java APM Agent** on Integration Server JVMs | Integration server-specific logs | **Background Transactions** for JMS message consumption & integration workflows | All JDBC queries executed during API invocations |
| **Database Host(s)** | **Infrastructure Agent** on DB server VMs/hosts | Database-specific logs (e.g., alert logs, query logs) | N/A (Traces are captured at the application via JDBC) | N/A (Captured by the Java agent on the application side) |
| **All Application Hosts** | **Infrastructure Agent** on all VMs/hosts | All relevant system and application logs from the host | N/A (Agent captures host metrics, not traces) | N/A |

By following this instrumentation map, you will establish a robust observability foundation, capturing performance data from every critical component of the Sterling OMS application and infrastructure stack.
## Step-by-step implementation runbook

This runbook provides a phased, operational sequence for deploying New Relic on an on-premise or hybrid IBM Sterling Order Management System (OMS) environment. Each phase includes concrete steps, configuration details, validation checks, and clear go/no-go criteria to ensure a successful and controlled rollout.

### Phase 1: Prerequisites and Initial Setup

This preparatory phase ensures all necessary accounts, configurations, and network paths are established before any agents are deployed.

#### **Operational Steps:**

1.  **Gather New Relic Account Information:**
    *   Obtain your New Relic account ID.
    *   Generate and securely store a New Relic Ingest License Key. This key is mandatory for all agent configurations [1].
2.  **Define Application Naming Strategy:**
    *   Establish a consistent naming convention for the `app_name` attribute in your `newrelic.yml` file.
    *   **Recommendation:** Use distinct names for each Sterling OMS runtime layer to isolate their performance data in the New Relic UI. For example:
        *   `SterlingOMS-Liberty-PROD`
        *   `SterlingOMS-AgentServer-PROD`
        *   `SterlingOMS-IntegrationServer-PROD`
3.  **Verify Network Connectivity:**
    *   Confirm that all Sterling OMS application and database hosts have outbound HTTPS access on TCP port 443 to New Relic's domains. This is non-negotiable for data reporting   .
    *   Key endpoints include `infra-api.newrelic.com` for infrastructure data and `log-api.newrelic.com` for logs (region-specific variants exist)  .
    *   If a proxy is required, document the proxy host, port, and credentials. This information will be needed for both the Java and Infrastructure agent configurations  .

#### **Go/No-Go Criteria:**

*   **GO:** All account credentials are confirmed, a clear application naming convention is documented, and network connectivity from a sample host to New Relic endpoints is successfully validated.
*   **NO-GO:** License key is unavailable, or network firewalls block outbound access to New Relic. **Do not proceed until all prerequisites are met.**

### Phase 2: Java Agent Deployment and APM/Distributed Tracing

This phase focuses on instrumenting the Sterling OMS Java Virtual Machines (JVMs) to capture core application performance metrics and enable end-to-end tracing.

#### **Operational Steps:**

1.  **Deploy the New Relic Java Agent:**
    *   Download the latest New Relic Java agent ZIP file and extract it to a stable, accessible directory on each Sterling OMS application host (e.g., `/opt/newrelic/`) .
2.  **Configure `newrelic.yml`:**
    *   In the agent directory, create a `newrelic.yml` file.
    *   Populate it with the mandatory `license_key` and the appropriate `app_name` based on your naming strategy.
    *   Enable distributed tracing, which is the default for recent agent versions but should be explicitly confirmed [2].
    ```yaml
    # newrelic.yml - Example for a Sterling Liberty Server
    license_key: 'YOUR_INGEST_LICENSE_KEY'
    app_name: 'SterlingOMS-Liberty-PROD'
    
    distributed_tracing:
      enabled: true
    
    # If using a proxy server:
    # proxy_host: your_proxy_host
    # proxy_port: 8080
    ```
3.  **Attach Agent to Sterling OMS JVMs:**
    *   For each Sterling OMS component (Liberty App Server, Agent Server, Integration Server), modify its JVM startup arguments.
    *   In the **WebSphere Admin Console**, navigate to the server's JVM settings and add the `-javaagent` flag to the "Generic JVM arguments" field .
    *   **Argument:** `-javaagent:/full/path/to/newrelic.jar`
    *   **Note:** For containerized environments, this argument should be added to the container's entrypoint command or relevant environment variable (e.g., `JAVA_OPTS`).
4.  **Restart and Validate:**
    *   Perform a rolling restart of the Sterling OMS JVMs.
    *   **Validation:** Within 5-10 minutes, the defined applications should appear in the New Relic APM UI. Click into an application and verify that JVM metrics (Heap, CPU) are reporting. Check the "Distributed tracing" view to confirm traces are being captured.

#### **Go/No-Go Criteria:**

*   **GO:** All instrumented Sterling OMS applications are reporting to New Relic, and distributed traces connecting multiple services (e.g., Liberty to a JMS queue) are visible.
*   **NO-GO:** Applications do not appear in the UI, or no transaction data is being reported. Troubleshoot agent attachment and network connectivity before proceeding.

### Phase 3: Infrastructure Agent and Log Forwarding

With APM data flowing, this phase adds host-level metrics and centralizes log collection.

#### **Operational Steps:**

1.  **Install the Infrastructure Agent:**
    *   On each Sterling OMS host (application and database servers), install the New Relic Infrastructure agent following the OS-specific instructions.
2.  **Configure Log Forwarding:**
    *   The Infrastructure agent uses Fluent Bit for log forwarding . Configuration is managed via YAML files in `/etc/newrelic-infra/logging.d/` (Linux) or `C:\Program Files\New Relic\newrelic-infra\logging.d\` (Windows) .
    *   Create a configuration file (e.g., `sterling-oms.yml`) to tail the log files for all Sterling components on the host.
    ```yaml
    # /etc/newrelic-infra/logging.d/sterling-oms.yml
    logs:
      - name: "sterling-liberty-logs"
        file: /path/to/sterling/liberty/logs/*.log
        attributes:
          logtype: sterling-liberty
      - name: "sterling-agent-logs"
        file: /path/to/sterling/agent/logs/*.log
        attributes:
          logtype: sterling-agent
    ```
3.  **Enable "Logs in Context":**
    *   The goal is to have the Java agent automatically enrich logs with trace metadata.
    *   In your `newrelic.yml` for the Java agent, ensure APM log forwarding is disabled to prevent duplicate log shipping, but decorating is enabled.
    ```yaml
    # newrelic.yml - Add to each Java agent's config
    application_logging:
      forwarding:
        enabled: false # IMPORTANT: Set to false to let Infrastructure agent handle shipping
      local_decorating:
        enabled: true # This adds the trace.id and span.id to logs
    ```
4.  **Restart and Validate:**
    *   Restart the Java agent JVMs for the `newrelic.yml` change to take effect. The Infrastructure agent will pick up its new log configuration automatically.
    *   **Validation:** In the New Relic Logs UI, verify that Sterling logs are arriving. Navigate to a distributed trace in the APM UI and look for a "See logs" button, which should link directly to the logs associated with that specific trace .

#### **Go/No-Go Criteria:**

*   **GO:** Host metrics are visible in the Infrastructure UI, logs are arriving in the Logs UI, and the "Logs in Context" feature successfully links traces to log entries.
*   **NO-GO:** Logs are not arriving or are not correlated with traces. Verify Infrastructure agent permissions and the `local_decorating` setting in `newrelic.yml`.

### Phase 4: Database (JDBC) Monitoring

The final step is to enable detailed visibility into SQL queries executed by Sterling OMS.

#### **Operational Steps:**

1.  **Configure SQL Capture in `newrelic.yml`:**
    *   The Java agent captures JDBC calls automatically, but you must configure the level of detail.
    *   Modify the `transaction_tracer` section in the `newrelic.yml` for all Sterling Java agents. The safest and recommended setting is `obfuscated` .
    ```yaml
    # newrelic.yml - Add to the common or production section
    transaction_tracer:
      enabled: true
      record_sql: obfuscated # Strips sensitive literals from queries. Use 'raw' with caution.
      stack_trace_threshold: 0.5 # Captures stack traces for SQL queries slower than 500ms.
    ```
    *   **Note:** `explain_enabled` is not effective for Oracle or DB2, the common databases for Sterling OMS  .
2.  **Restart and Validate:**
    *   Perform a final rolling restart of the Sterling OMS JVMs.
    *   **Validation:** In the New Relic APM UI, select a transaction trace that involves database activity. In the trace details, you should see a "Database" tab with a breakdown of the obfuscated SQL queries and their execution times. For queries exceeding the `stack_trace_threshold`, a full stack trace should be available.

#### **Go/No-Go Criteria:**

*   **GO:** Obfuscated SQL queries and their performance metrics are visible within APM transaction traces.
*   **NO-GO:** No SQL data is present in transaction traces. Verify that `record_sql` is not set to `off` and that the application is indeed making JDBC calls.- **Outbound Connectivity and Proxy Configuration**: Detail the specific New Relic domains and port (443) that must be accessible. Explain that all traffic is outbound and encrypted via TLS. Provide guidance on how to configure the `proxy_host`, `proxy_port`, etc., in `newrelic.yml` for environments that require a proxy.
- **WebSphere Security Policies**: Focus on the `java.policy` file modification. Quote the specific permissions needed (`AllPermission`, `SocketPermission` for `*.newrelic.com`). Emphasize the need for forward slashes in the `codeBase` path and the mandatory server restart.
- **Operational Gotchas**:
    - **JVM Restarts**: State clearly that most agent configuration changes in `newrelic.yml` and any JVM argument changes (like adding the agent) require a full JVM restart to take effect.
    - **WebSphere PMI/JMX Metrics**: Explain that to get rich JVM metrics (threads, data sources, etc.) in New Relic, the WebSphere Performance Monitoring Infrastructure (PMI) must be enabled for the target servers, as JMX is off by default.
    - **Sensitive SQL Handling**: Describe the `record_sql` setting in detail (`obfuscated`, `raw`, `off`). Strongly recommend `obfuscated` as the default for minimizing data exposure by stripping literals. Mention `raw` should be used with extreme caution.
- **Minimizing Overhead and Data Exposure**: Weave this theme throughout.
    - For SQL, mention using `stack_trace_threshold` and `explain_threshold` to limit deep collection to only slow queries.
    - Mention `insert_sql_max_length` as another control.
    - Frame the network rules (outbound-only, TLS) and SQL obfuscation as built-in security controls.

**Structure Plan:**

1.  **H2 Heading**: `## Security, network, and operational considerations`
2.  **Intro paragraph**: Briefly introduce the importance of these considerations for a secure and stable implementation in an enterprise environment like Sterling OMS.
3.  **Subheading**: `### Network Egress, TLS, and Proxy Configuration`
    *   Bulleted list of required domains (`infra-api`, `log-api`, etc.).
    *   Mention Port 443 and mandatory TLS encryption.
    *   Explain proxy settings in `newrelic.yml`.
4.  **Subheading**: `### WebSphere Security Policy Adjustments`
    *   Focus on Java 2 Security / Admin Security.
    *   Explain the `java.policy` file modification.
    *   Provide a code block example for the `grant` permission.
5.  **Subheading**: `### Operational Considerations and Gotchas`
    *   **JVM Restarts**: Clear statement on when they are required.
    *   **WebSphere PMI/JMX Metrics**: Explain the "why" and "what" (PMI must be enabled).
    *   **Controlling SQL Data Exposure**: Detail the `record_sql` modes. Use a table to compare `obfuscated`, `raw`, and `off`.
    *   **Managing Performance Overhead**: Discuss thresholds for stack traces and explain plans.

This structure covers all the user's requirements for the section, uses the research findings effectively, and organizes the information logically. It will produce a comprehensive and actionable section for the report. I will ensure the word count is between 600 and 800 words.
## Security, network, and operational considerations

Implementing New Relic within a production IBM Sterling Order Management System (OMS) environment requires careful planning around security policies, network configurations, and operational practices. These considerations are critical for ensuring a secure, low-overhead deployment that minimizes data exposure while maximizing observability. Key areas of focus include managing outbound network traffic, accommodating WebSphere's security model, and understanding the operational lifecycle of the agent, from restarts to data sensitivity controls.

### Network Egress, TLS, and Proxy Configuration

The New Relic Java and Infrastructure agents are designed to be secure by default, initiating all communication as outbound-only requests. No inbound firewall rules are required for normal agent operation, which simplifies network security management in on-premise or hybrid cloud data centers .

*   **Outbound Connectivity:** All Sterling OMS hosts running New Relic agents must have outbound access to New Relic's domains over TCP port 443  . All data is encrypted in transit using TLS, and the agent may fail to connect if the host's TLS protocol version is incompatible with New Relic's endpoints, requiring server-side TLS configuration updates . Key domains include:
    *   `infra-api.newrelic.com` (for the Infrastructure agent) 
    *   `log-api.newrelic.com` (for log forwarding) 
    *   `identity-api.newrelic.com` (for entity registration) 
    *   `collector.newrelic.com` (for the APM agent) 
*   **Proxy Server Support:** For environments where direct internet access is prohibited, both the Java and Infrastructure agents can be configured to route traffic through a proxy. This is configured in the `newrelic.yml` file or via environment variables, requiring properties like `proxy_host`, `proxy_port`, `proxy_user`, and `proxy_password`  .

### WebSphere Security Policy Adjustments

When running Sterling OMS on IBM WebSphere with **Java 2 Security** or **WebSphere Admin Security** enabled, the New Relic Java agent requires explicit permissions to be granted in the server's security policy. Without these adjustments, the agent will fail to initialize or report data due to security violations.

The necessary permissions must be added to the `java.policy` file, which is typically located in the WebSphere installation directory (e.g., `YOUR_WEBSPHERE_INSTALL_DIRECTORY/java/jre/lib/security/java.policy`) . A `grant` block must be appended to this file, specifying the location of the `newrelic.jar` file.

```java
// Grant permissions to the New Relic Java Agent
grant codeBase "file:/full/path/to/newrelic/" {
  permission java.security.AllPermission;
  permission java.net.NetPermission "specifyStreamHandler";
  permission java.net.SocketPermission "*.newrelic.com", "connect,accept,resolve";
};
```

**Crucially**, the `codeBase` path must use forward slashes (`/`) as directory separators, even on Windows systems. After modifying the policy file, the WebSphere application server must be restarted for the changes to take effect .

### Operational Considerations and Gotchas

Beyond initial setup, day-to-day operations with New Relic involve several key practices that every Sterling OMS administrator should be aware of to ensure stability and control.

#### **JVM Restarts are Mandatory**
A critical operational "gotcha" is that most configuration changes for the New Relic Java agent require a JVM restart. Any modification to the `newrelic.yml` file (such as changing the `app_name`, enabling or disabling features, or adjusting SQL capture settings) or updating the `-javaagent` JVM argument will not be applied until the Sterling OMS JVM is fully restarted  .

#### **Enabling WebSphere PMI/JMX Metrics**
By default, WebSphere Application Server disables local JMX support. This means that out-of-the-box, the New Relic Java agent cannot collect detailed JVM metrics from WebSphere's Performance Monitoring Infrastructure (PMI), such as thread pool usage, HTTP session counts, and data source connection details  . To populate the "JVMs" page in the New Relic UI with this rich data, administrators must explicitly enable PMI for each target server within the WebSphere admin console  .

#### **Controlling SQL Data Exposure and Overhead**
The New Relic Java agent provides granular control over the capture of SQL queries to balance visibility with security and performance. The `record_sql` setting in `newrelic.yml` is the primary control for this .

| `record_sql` Mode | Description | Security Implication |
| :--- | :--- | :--- |
| **`obfuscated`** | **(Default and Recommended)** Captures SQL queries but strips out all numeric and string literals. | **Low Risk.** Prevents sensitive data within queries (e.g., customer IDs, PII) from being sent to New Relic . |
| **`raw`** | Captures the full, unaltered SQL query text, including all literals. | **High Risk.** Exposes all data passed in SQL queries. Should only be used in non-production environments or with extreme caution . |
| **`off`** | Disables all SQL query capture. Only metrics about the query (e.g., execution time) are recorded. | **Lowest Risk.** Provides no visibility into the actual SQL text being executed. |

To further control overhead, the agent only captures stack traces and query plans for *slow* SQL queries, governed by the `stack_trace_threshold` and `explain_threshold` settings (both defaulting to 0.5 seconds)  . This ensures that the performance impact of deep instrumentation is limited to only the queries that warrant investigation.After deploying and configuring the New Relic agents, it is essential to validate that each telemetry stream is reporting correctly and to have a clear troubleshooting plan for common issues. This section provides targeted tests to confirm data flow from APM, distributed tracing, logs, and database monitoring, along with likely failure modes and areas to inspect.

### Validation Test Plan

Perform these checks in a non-production environment after completing the initial agent rollout.

#### **1. APM Transactions and JVM Metrics**
*   **Success State:** The Sterling OMS applications (e.g., `SterlingOMS-Liberty-PROD`) appear in the New Relic APM & Services UI, showing active transaction data (throughput, response time, error rate). The **JVMs** page for each application is populated with heap usage, CPU, and thread count metrics .
*   **How to Test:** Generate web traffic against the Sterling Business Center or trigger API calls that are handled by the Liberty application server. For agent and integration servers, ensure background jobs or messages are processing.
*   **Common Failure Modes & Troubleshooting:**
    *   **No Application Appears:**
        *   **Likely Cause:** The Java agent is not attached to the JVM.
        *   **Inspect:** Verify the `-javaagent:/path/to/newrelic.jar` argument is correctly specified in the server's JVM arguments and that the path is correct  . Check the agent log file (`newrelic_agent.log`) for startup errors.
    *   **Application Appears but No JVM Metrics:**
        *   **Likely Cause:** WebSphere PMI is not enabled, or there's a JMX configuration issue.
        *   **Inspect:** Confirm that PMI has been enabled for the target WebSphere servers, as local JMX is off by default . Review the agent logs for JMX connection errors.

#### **2. Distributed Tracing Propagation**
*   **Success State:** In the New Relic **Distributed tracing** UI, traces are visible that span multiple Sterling OMS services. For example, a single trace might start in the Liberty server, show a "Message" segment for a JMS queue, and continue in an Agent or Integration server.
*   **How to Test:** Execute a business process that involves both synchronous and asynchronous steps, such as an order submission that triggers a background fulfillment workflow.
*   **Common Failure Modes & Troubleshooting:**
    *   **Traces Appear but are Not Connected (Broken Traces):**
        *   **Likely Cause:** Distributed tracing is disabled on one of the services, or an unsupported communication protocol is breaking the context propagation.
        *   **Inspect:** Ensure `distributed_tracing.enabled: true` is set in the `newrelic.yml` file for *all* participating Java agents . Verify you are using a supported JMS provider and version. For custom protocols, manual instrumentation using the agent API may be required .

#### **3. Log Ingestion and Parsing**
*   **Success State:** Logs from Sterling OMS components (Liberty, agents, etc.) are visible and searchable in the New Relic **Logs** UI. Custom attributes defined in the forwarding configuration (e.g., `logtype: sterling-liberty`) are correctly attached to the log records.
*   **How to Test:** Generate log entries by performing application actions or by simply checking for routine log output. Use a NRQL query like `SELECT * FROM Log WHERE logtype = 'sterling-liberty' SINCE 15 minutes AGO`.
*   **Common Failure Modes & Troubleshooting:**
    *   **No Logs are Ingested:**
        *   **Likely Cause:** The Infrastructure agent's log forwarder has incorrect file paths, insufficient file permissions, or is blocked by network rules.
        *   **Inspect:** Verify the file paths in your `logging.d` configuration YAML are correct and that the `nri-agent` user has read permissions for the log files and their parent directories . Confirm outbound connectivity on port 443 to the regional `log-api` endpoint .

#### **4. Logs in Context (Trace-to-Log Correlation)**
*   **Success State:** When viewing a distributed trace in the APM UI, a **See logs** button appears, which, when clicked, takes you directly to the filtered log entries associated with that specific trace. The log entries themselves are enriched with `trace.id` and `span.id`.
*   **How to Test:** Find a distributed trace from the previous test and check for the "See logs" link.
*   **Common Failure Modes & Troubleshooting:**
    *   **Logs are Ingested but Not Correlated to Traces:**
        *   **Likely Cause:** The log decorator is disabled, or there is a conflict between APM and Infrastructure agent log forwarders.
        *   **Inspect:** Ensure `application_logging.local_decorating.enabled: true` is set in the Java agent's `newrelic.yml` file. Crucially, if you are using the Infrastructure agent to ship logs, you must set `application_logging.forwarding.enabled: false` in the Java agent's config to prevent conflicts and ensure only the decorator runs .

#### **5. JDBC and SQL Monitoring**
*   **Success State:** In an APM transaction trace, a **Database** tab is present, showing a list of SQL queries executed during that transaction. Queries should appear in the format specified by `record_sql` (e.g., obfuscated). For queries exceeding the `stack_trace_threshold`, a stack trace is available.
*   **How to Test:** Trigger a transaction that is known to perform database queries.
*   **Common Failure Modes & Troubleshooting:**
    *   **No SQL Data in Transaction Traces:**
        *   **Likely Cause:** The `record_sql` setting is `off`, or the transaction tracer is disabled.
        *   **Inspect:** In `newrelic.yml`, verify that `transaction_tracer.enabled` is `true` (the default) and that `transaction_tracer.record_sql` is set to `obfuscated` or `raw` .
    *   **No Stack Trace for a Slow Query:**
        *   **Likely Cause:** The query's execution time did not exceed the `stack_trace_threshold`.
        *   **Inspect:** Check the query's duration in the trace and compare it to the `stack_trace_threshold` value in your `newrelic.yml` (default is 0.5 seconds)  .