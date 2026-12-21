# ADR 0001: Use a command-line interface

**Status:** Accepted

## Context

Conclave is mainly for coding agents and for developers building on it, such as someone making a web app for non-technical users. Both need to send Conclave a prompt and get the combined answer back in a form a program can read. It could be a CLI, an MCP server, a plugin for a specific coding agent such as Pi or Claude Code, an editor extension, a web or desktop app, a chat bot, a library, or a hosted API.

## Decision

Build Conclave as a CLI with machine-readable output. Keep the core logic separate from the command-line code, so a library or service can be added later without a rewrite.

## Why

Coding agents can already run shell commands, and any program can run the CLI and read its output, whatever language it's written in. Nothing needs to be hosted. An MCP server would only serve agents that support MCP. A coding agent plugin or editor extension would tie Conclave to one tool, though either could later wrap the CLI. A library would only serve Go programs and would need a stable API early. Apps, chat bots, and hosted APIs can be built on top of the CLI by others.
