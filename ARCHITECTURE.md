# Architecture

## Overview

This project was intended to use a two-agent architecture for the Forge 2 Qualifier.

### Planned Architecture

Human User
↓
Hermes Agent (Orchestrator)
↓
Google Gemini 2.5 Flash
↓
OpenClaw (Coding Agent)
↓
Application Development Tasks

## Components

### Hermes Agent

* Responsible for planning and orchestration.
* Configured with Google Gemini 2.5 Flash.

### OpenClaw

* Intended to act as the coding agent.
* Responsible for code generation and execution tasks.

### Google Gemini 2.5 Flash

* Selected as the language model provider for Hermes.

### Human User

* Provides instructions.
* Reviews outputs.
* Oversees the workflow.

## Current Status

Hermes installation and configuration were completed.

During testing, Hermes reported:

* Unknown provider 'gemini-provider'
* HTTP 400: model is not specified

Due to this provider issue, the complete multi-agent workflow could not be executed.
