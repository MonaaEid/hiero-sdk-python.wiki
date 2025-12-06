# _Executable Class Crash Course

## Table of Contents

- [Introduction to _Executable](#introduction-to-_executable)
- [Execution Flow](#execution-flow)
- [Retry Logic](#retry-logic)
- [Exponential backoff](#exponential-backoff)
- [Error Handling](#error-handling)
- [Logging & Debugging](#logging-&-debugging)
- [Practical Examples](#practical-examples)

## Introduction to _Executable
* The Executable interface in the Hedera SDK is a base interface that both transactions and queries implement. It provides common methods for executing operations on the Hedera network.

## Execution Flow

-How _execute(client) works
execution flow in the Hedera SDK:

The typical execution flow for transactions and queries using the Executable interface follows these steps:

1. **Build** → Create the transaction/query with required parameters
2. **FreezeWith(client)** → Locks the transaction for signing
3. **Sign(privateKey)** → Add required signatures
4. **Execute(client)** → Submit to the network
5. **GetReceipt(client)** → Confirm success/failure


-Node selection, gRPC method execution, and request building

-How child classes plug in via _make_request, _get_method, _map_response, etc.

## Retry Logic
<img width="500" height="500" alt="retry logic" src="https://github.com/user-attachments/assets/90f686e2-8867-4daa-a83f-9b0bd613fb16" />


**_Retry logic = Try the operation, wait progressively longer between attempts, pick a different node if needed, and give up after max attempts. This makes the system resilient to temporary network hiccups._**

-Handling network failures, gRPC errors, and node rotation

## Exponential backoff
Key Steps:

 * First retry: wait `_min_backoff` ms
 * Second retry: wait 2× that
 * Third retry: wait 4× that (doubling each time)
 * Stops growing at `_max_backoff`

_Why? Gives the network time to recover between attempts without hammering it immediately._

_##_ Error Handling

-Mapping network errors to Python exceptions

-Retryable vs fatal errors

-MaxAttemptsError and other exception cases

## Logging & Debugging

-Request ID tracking

-Attempt numbers, node info, backoff logging

-Tips for debugging transaction/query failures

## Practical Examples

-Illustrate how a child class (Transaction or Query) implements _Executable abstract methods

Step-by-step example of a transaction execution

-How the response is mapped back to a usable SDK object

-Visual Diagram (Optional but Recommended)

-Show _Executable as the parent class

-Child classes inheriting and plugging into the execution flow

-Flow of request → execution → retry → response mapping

Requirements

-Written in clear, beginner-friendly Markdown

-Include code snippets to illustrate concepts

-Include diagrams if possible

-Use Hedera-specific terminology appropriately

-Make it easy to follow for developers new to Hedera SDK

Optional: example scripts illustrating

