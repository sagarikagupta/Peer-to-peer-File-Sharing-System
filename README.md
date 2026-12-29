# Peer-to-Peer File Sharing System

A Python peer-to-peer file sharing prototype using TCP sockets. Files are split into chunks, sent to connected peers, and reassembled on the receiving side.

## How It Works
- `file_chunker.py` splits a file into chunks
- `p2p_node.py` represents a node that can upload/download chunks and track peers
- `network_manager.py` handles the socket server, receiving chunks and reassembling files
- `start_node.py` starts a node, connects to a peer and shares a file

## Tech Stack
Python, TCP sockets, threading

## Run Locally
Edit the local/peer IP addresses, ports and filename in `start_node.py` for your network, then run on each machine:
```bash
python start_node.py
```
Received chunks are reassembled into `reassembled_file.txt`.
