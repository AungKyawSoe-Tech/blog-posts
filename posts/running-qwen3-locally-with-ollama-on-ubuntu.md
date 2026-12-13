# Running Qwen3 Locally on an Ubuntu Laptop with Ollama

I wanted to run a large language model on my Ubuntu laptop without relying on a hosted chat service for inference. I used Ollama to run `qwen3:14b` and wrote a Bash script to automate the installation, configuration, and checks.

The script finished successfully, and I could then start an interactive conversation with the model. Here is what the setup does and what I learned from the result.

## What the script does

The script runs as a normal desktop user and requests `sudo` access when needed. It:

1. Checks for required commands, reports available RAM and disk space, and checks for at least 15 GiB of free space in the home filesystem.
2. Installs Ollama using the official Linux installer if the `ollama` command is not already available.
3. Enables or starts the Ollama systemd service and waits for its local API to respond.
4. Pulls `qwen3:14b`, retrying failed downloads, and checks that its metadata is available.
5. Runs a proof prompt, configures the service, restarts it, and runs another proof prompt.
6. Reports the service and model status and saves a log and success status file under `~/local-ai-logs/` by default.

The proof prompts look for an expected marker in the model's output. They check that inference responds before and after the service restart; they do not measure model quality or verify that the response contains only the marker.

## Before running it

This setup targets Ubuntu with systemd. It needs internet access to install Ollama and download the model, plus `sudo` access to configure the service. A 14-billion-parameter model can be demanding: available RAM, model size, context length, hardware acceleration, and other running applications all affect whether it runs comfortably and how fast it responds.

The script checks free space on the home filesystem, but Ollama's model storage may be elsewhere. Check that the actual storage location has enough space too. The script prints available RAM; it does not determine whether the laptop has enough memory for the model.

Review the script before running it. It downloads and executes Ollama's official installer when Ollama is absent, may install Ubuntu's native `curl` if the detected version is from Snap, and writes a system-wide systemd drop-in. It can replace an existing `/etc/systemd/system/ollama.service.d/20-local-ai.conf` and restart the Ollama service, interrupting active sessions.

## Run the installer

Save the script as `install_and_test_ollama_qwen.sh`, then run:

```bash
chmod +x install_and_test_ollama_qwen.sh
./install_and_test_ollama_qwen.sh --dry-run
./install_and_test_ollama_qwen.sh
```

The dry run checks requirements and prints the plan without installing or changing system configuration. It still creates the log directory and a log file. The actual run may ask for your `sudo` password.

The defaults are `qwen3:14b`, an 8,192-token context setting, three pull attempts, and a 600-second timeout for each proof prompt. For example, to choose a different context setting:

```bash
./install_and_test_ollama_qwen.sh --context 4096
```

Run `./install_and_test_ollama_qwen.sh --help` for the other options and environment overrides.

## Understanding the service settings

The script writes this systemd drop-in using its default values:

```ini
[Service]
Environment="OLLAMA_CONTEXT_LENGTH=8192"
Environment="OLLAMA_MAX_LOADED_MODELS=1"
```

It then reloads systemd and restarts Ollama. The context setting controls the configured context workload; it is **not a hard total-RAM ceiling**. The second setting limits how many models Ollama keeps loaded. A client or model configuration can also affect the context used for an individual request.

If something fails, check the script's output and the log path it reports. You can also inspect the service with:

```bash
systemctl status ollama
journalctl -u ollama -n 100 --no-pager
```

## Chat with the model

After the script reported success, I started a session with:

```bash
ollama run qwen3:14b
```

I asked whether it was Qwen3. It displayed a thinking phase and replied that it was Qwen3. That was a useful interactive sanity check, although a model's self-description alone is not proof of its identity. The selected model tag and Ollama's model information are more useful for checking what was launched:

```bash
ollama list
ollama show qwen3:14b
```

The result is a convenient local starting point for experimentation. Inference runs on the laptop, but installation and model downloads use the network, so local inference should not be confused with a guarantee that every part of the setup is offline.
