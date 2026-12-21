# ADR 0001: Use a command-line interface

**Status:** Accepted

## Context

Conclave is mainly for coding agents and for developers building on it, such as someone making a web app for non-technical users. Both need to send Conclave a prompt and get the combined answer back in a form a program can read. It could be a CLI, an MCP server, a plugin for a coding agent (such as Pi or Claude Code), a library, or a hosted API.

## Decision

Build Conclave as a CLI with machine-readable output. Keep the core logic (which runs the models and builds the result) separate from the CLI (which handles flags, output, and exit codes). That way an MCP server, library, or hosted API can reuse the core later.

## Why

Coding agents can already run shell commands, and any program can run the CLI and read its output, regardless of the language it's written in. The CLI runs on the user's machine, so it uses their own API keys and can reach models they host themselves, such as Llama through Ollama. A hosted API would need to hold their keys and couldn't reach models on their own machine or network. An MCP server would suit agents, but other programs would need an MCP client to use it. A plugin would tie Conclave to one coding agent, though it could later wrap the CLI. A library would only serve programs written in the same language as Conclave.

The cost is that agents without shell access can't use the CLI, and a busy application would have to start a new process for every request. If either becomes a problem, consider adding an MCP server, library, or hosted API.
