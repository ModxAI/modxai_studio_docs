# LAN Inference

> v1.2.2
> 2026-12

When your team or home setup includes a high-memory or dedicated-GPU host (such as a compute server or GPU workstation), you can load local models on that host via ModxAI CLI and share inference across laptops and other developer machines on the same local network.

## Step 1: Load a Model on the Compute Host (Machine A)

1. Load a registered local model on Machine A from the shell (or via `/model local` in the TUI):

   ```sh
   modx model load <model_name_or_id>
   ```

2. Once loaded, terminal output, `modx model status`, and the TUI status view display the LAN inference endpoint:

   ```text
   http://<LAN_IP>:<PORT>/v1
   ```

3. If your operating system firewall prompts on first load asking whether to allow incoming network connections, allow access so devices on your local network can reach the inference port.

### Restricting Inference to Loopback Only

By default, ModxAI CLI exposes **only the OpenAI-compatible inference data port** on LAN interfaces while keeping the background engine's administrative control plane strictly bound to `127.0.0.1` (loopback only). When working on untrusted networks where you do not want to expose the inference port either, set `MODXAI_INFERENCE_BIND_HOST=127.0.0.1` before starting the daemon:

```sh
export MODXAI_INFERENCE_BIND_HOST=127.0.0.1
modx daemon stop
modx daemon start
```

## Step 2: Connect from Client Devices (Machine B)

1. Run `modx` on Machine B and type `/model lan` to open the **LAN Models** manager.
2. Press `Enter` to add a new endpoint and enter the `http://<LAN_IP>:<PORT>/v1` URL displayed on Machine A (supply an optional API key if the remote gateway requires one; multiple LAN hosts can be managed simultaneously).
3. Highlight the entry and press `t` to probe connectivity. On success, ModxAI automatically detects and populates the currently loaded remote model name.
4. Press `Alt+M` to open the model switcher (or `/agent` to assign models to main and delegated sub-roles) and select the model badged `[LAN]`.

### Selecting LAN Models in Headless Scripts

In non-interactive scripts or automation runs, pass `--backend lan` to target a LAN inference endpoint explicitly:

```sh
# List registered LAN models
modx model list --backend lan

# Execute a one-shot task or direct chat using a LAN model (add --credential <ID> when multiple hosts have saved credentials)
modx exec --backend lan --model "<model_name>" "Summarize recent changes in this repository"
modx chat --backend lan --model "<model_name>" "Briefly summarize the error cause in this log"
```

## Operational Notes

- **Use on Trusted Local Networks Only**: LAN inference endpoints do not enforce API key authentication by default. Use LAN sharing only on trusted home or corporate networks—never expose the inference port directly to the public internet or open public Wi-Fi.
- **Connectivity Troubleshooting**: If probing fails from Machine B, verify that both machines are on the same LAN subnet, Machine A's OS firewall permits incoming connections, and the model remains loaded on Machine A (`modx model status`).
- **Idle Auto-Unload TTL**: Models loaded via `modx model load` carry an idle time-to-live (TTL) and unload automatically after prolonged inactivity to free memory. Pass `--ttl <seconds>` (`60–86400`, up to 24 hours) when loading if you want extended residency.

## Related Documentation

- [ModxAI CLI Overview & Installation](./overview.md)
- [Interactive Terminal (TUI)](./tui.md)
- [Command Reference](./commands.md)
- [External Agent Integration](./external-agents.md)
- [Model Management](../models/overview.md)
