# Setup Notes

## System Information

* Operating System: Windows
* Python Version: 3.14
* Model Provider: Google Gemini
* Model: Gemini 2.5 Flash

## Installation Steps

1. Installed Python and verified installation.

2. Installed Hermes Agent.

3. Created Python virtual environment.

4. Installed required dependencies:

   * pyyaml
   * python-dotenv
   * requests
   * httpx
   * websockets
   * cryptography
   * fire
   * concurrent-log-handler
   * openai

5. Configured Gemini API key.

6. Created and modified config.yaml.

7. Verified environment variables.

8. Started Hermes CLI.

## Configuration Used

```yaml
provider: gemini-provider
model: gemini-2.5-flash
```

## Observed Issue

Hermes CLI starts successfully but fails during provider initialization.

Errors observed:

* Unknown provider 'gemini-provider'
* HTTP 400: model is not specified

## Evidence

Refer to the screenshots folder for:

* Installation screenshots
* Configuration screenshots
* Error screenshots
* CLI screenshots

## Outcome

Installation and configuration were completed successfully.

The remaining issue was related to provider recognition during runtime execution.
