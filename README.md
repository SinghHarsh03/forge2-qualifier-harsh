# Forge 2 Qualifier Submission

## Candidate
Harsh Vardhan Singh

## Objective
Set up the Hermes Agent environment and explore the multi-agent workflow required for the Forge 2 qualifier.

## Work Completed

### 1. Environment Setup
- Installed Hermes Agent on Windows.
- Configured Python virtual environment.
- Verified Hermes CLI startup.
- Explored available tools, plugins, and commands.

### 2. Model Configuration
- Generated and configured a Google Gemini API key.
- Updated Hermes configuration file with Gemini settings.
- Set model configuration to Gemini 2.5 Flash.

### 3. Plugin Exploration
- Inspected installed model provider plugins.
- Verified Gemini provider files.
- Reviewed available Hermes plugins and toolsets.

### 4. Testing
- Successfully launched the Hermes CLI interface.
- Verified that configuration files were being loaded correctly.
- Checked environment variables and API key availability.

## Issues Encountered

During testing, Hermes continuously returned the following provider error:

```text
Unknown provider 'gemini-provider'
```

and

```text
HTTP 400
model is not specified
```

Despite:
- API key being configured
- Gemini model being specified
- Hermes CLI launching successfully
- Provider plugin files being present

the model provider was not being recognized by the current Hermes installation.

## Troubleshooting Performed

- Verified config.yaml multiple times.
- Verified Gemini plugin files.
- Checked environment variables.
- Restarted Hermes sessions.
- Tested different Hermes commands.
- Reviewed plugin directories and provider configuration.

## Current Status

- Hermes installation completed.
- Configuration completed.
- CLI launches successfully.
- Provider recognition issue remains unresolved.
- Multi-agent workflow could not be executed due to provider initialization failure.

## Evidence Included

- Setup screenshots
- Configuration screenshots
- Error screenshots
- Screen recording demonstrating setup and troubleshooting process

## Learning Outcome

This exercise provided hands-on experience with:
- Hermes Agent installation
- LLM provider configuration
- Plugin management
- Environment setup
- Troubleshooting AI agent workflows