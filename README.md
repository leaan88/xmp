# XMP - eXtensible Messaging Protocol

A high-performance, low-latency messaging protocol designed for modern distributed systems. XMP provides reliable, ordered message delivery with support for pub/sub, request/response, and streaming patterns.

## Features

- **High-Performance**: Sub-millisecond latency, throughput of 1M+ messages/sec
- - **Multiple Patterns**: Support for Pub/Sub, Request/Response, and Streaming
  - - **Ordered Delivery**: Guaranteed message ordering within partitions
    - - **At-Least-Once Semantics**: Reliable message delivery guarantees
      - - **Compression Support**: Built-in compression (Gzip, Snappy, Zstandard)
        - - **Authentication & Authorization**: TLS/mTLS support with ACL policies
          - - **Clustering**: Distributed message broker with automatic failover
            - - **Monitoring**: Comprehensive metrics and health checks
              - - **Schema Registry**: Integrated schema versioning and validation
                - - **Language Bindings**: Native clients for Go, Python, Java, Node.js, Rust
                 
                  - ## Quick Start
                 
                  - ### Installation
                 
                  - ```bash
                    npm install xmp
                    ```

                    ### Basic Usage

                    ```typescript
                    import { Client } from 'xmp';

                    // Create a client
                    const client = new Client({
                      brokers: ['localhost:9092'],
                      clientId: 'my-app'
                    });

                    // Producer
                    await client.produce({
                      topic: 'events',
                      messages: [
                        { key: 'user-123', value: { action: 'login', timestamp: Date.now() } }
                      ]
                    });

                    // Consumer
                    const consumer = await client.subscribe({
                      topic: 'events',
                      group: 'my-group'
                    });

                    for await (const message of consumer) {
                      console.log('Received:', message.value);
                      await consumer.commitOffsets();
                    }
                    ```

                    ## Topics & Partitions

                    XMP uses topics divided into partitions for parallel processing:

                    ```typescript
                    // Create topic with 3 partitions
                    await client.admin().createTopic({
                      topic: 'events',
                      numPartitions: 3,
                      replicationFactor: 2
                    });

                    // Produce to specific partition
                    await client.produce({
                      topic: 'events',
                      partition: 1,
                      messages: [{ key: 'event-1', value: data }]
                    });
                    ```

                    ## Consumer Groups

                    Coordinate message consumption across multiple consumers:

                    ```typescript
                    // Two consumers in same group process messages in parallel
                    const consumer1 = await client.subscribe({
                      topic: 'events',
                      group: 'event-processors',
                      fromBeginning: false
                    });

                    const consumer2 = await client.subscribe({
                      topic: 'events',
                      group: 'event-processors',
                      fromBeginning: false
                    });
                    ```

                    ## Advanced Patterns

                    ### Pub/Sub Pattern

                    ```typescript
                    // Publisher
                    const publisher = await client.publisher({
                      idempotent: true
                    });

                    await publisher.send({
                      topic: 'notifications',
                      messages: [{ value: 'Important update' }]
                    });

                    // Subscriber
                    const subscriber = await client.subscriber({
                      topic: 'notifications',
                      fromBeginning: true
                    });
                    ```

                    ### Request/Response Pattern

                    ```typescript
                    // Server
                    await client.subscribe({
                      topic: 'requests',
                      group: 'rpc-server'
                    });

                    for await (const message of consumer) {
                      const response = processRequest(message.value);
                      await client.produce({
                        topic: message.value.replyTo,
                        messages: [{ value: response }]
                      });
                    }

                    // Client
                    const requestId = crypto.randomUUID();
                    await client.produce({
                      topic: 'requests',
                      messages: [{
                        value: { requestId, operation: 'calculate', args: [2, 3] },
                        replyTo: `response-${requestId}`
                      }]
                    });
                    ```

                    ## Configuration

                    ```typescript
                    const client = new Client({
                      // Broker connection
                      brokers: ['broker1:9092', 'broker2:9092'],
                      clientId: 'my-app-v1',

                      // Performance
                      batchSize: 16384,
                      lingerMs: 10,
                      compression: 'snappy',

                      // Reliability
                      retries: 3,
                      requestTimeoutMs: 30000,
                      idempotent: true,

                      // Security
                      ssl: true,
                      sasl: {
                        mechanism: 'plain',
                        username: process.env.KAFKA_USER,
                        password: process.env.KAFKA_PASS
                      }
                    });
                    ```

                    ## Performance

                    - **Throughput**: 1,000,000+ messages/second per broker
                    - - **Latency**: 5-10ms p99 end-to-end latency
                      - - **Storage**: Persistent, scalable message storage
                        - - **Replication**: Synchronous and asynchronous replication options
                         
                          - ## Contributing
                         
                          - Contributions are welcome! Please see CONTRIBUTING.md for guidelines.
                         
                          - ## License
                         
                          - Apache License 2.0 - See LICENSE file for details
                         
                          - ## Support
                         
                          - For issues and questions, please use the GitHub issues tracker or community Slack channel.
