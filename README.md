# Distributed File Storage in Go

A decentralized, fully distributed, **content‑addressable file storage system** written in Go.

This project implements a peer‑to‑peer (P2P) network that can store and stream very large files by splitting them into chunks, addressing them by cryptographic hash, and replicating them across multiple nodes—removing single points of failure and enabling horizontal scale.


## Features

- **Decentralized architecture**  
  No central coordinator. Nodes discover each other and exchange file chunks directly over a P2P network.

- **Content‑addressable storage**  
  Files are split into chunks and addressed by their cryptographic hash, enabling deduplication, integrity checks, and efficient retrieval.

- **Large file support**  
  Designed to handle and stream multi‑GB files by processing data in chunks instead of loading entire files into memory.

- **Custom P2P protocol**  
  Lightweight protocol for node discovery, connection management, message framing, and chunk replication.

- **Integrity and security primitives**  
  Cryptographic hashing and key utilities to verify content integrity and support node identity.

- **Composable Go modules**  
  Clean separation between networking (`p2p`), storage (`store`), crypto utilities (`crypto.go`), and the HTTP/file server (`server.go`).

---

## Architecture overview

At a high level, the system consists of:

- **P2P layer (`p2p/`)**
  - Manages peer connections (dialing, accepting, reconnecting).
  - Defines message types for announcing, requesting, and sending file chunks.
  - Handles streaming of data over TCP connections.

- **Storage layer (`store.go`)**
  - Splits files into fixed‑size chunks.
  - Computes hashes for each chunk and the overall file.
  - Persists chunks locally and maintains an index from file hash → chunk hashes.

- **Crypto utilities (`crypto.go`)**
  - Hashing helpers for content addressing.
  - Key utilities for node identity and signing (depending on your implementation).

- **Server layer (`server.go`)**
  - Exposes APIs to upload and download files.
  - Streams file data in chunks to/from the P2P network.
  - Can be fronted by a reverse proxy or load balancer.

- **Entry point (`main.go`)**
  - Parses configuration (ports, data directory, bootstrap peers, etc.).
  - Initializes store, P2P node, and HTTP server.
  - Starts the node and joins the network.

---
