# Spheron cloud computing

Use Spheron when I request remote CPU or GPU resources. Run the orchestration in Codex Cloud so the job can continue with my laptop off. Handle provisioning, execution, monitoring, result retrieval and cleanup. For pricing or access checks, use read-only requests.

## API access

- [Spheron API reference](https://docs.spheron.network/api-reference) · Base URL `https://app.spheron.ai/api`. All paths below are relative to this URL.
- **Use curl first.** In this environment, a Python HTTP client received a Cloudflare 403 while curl worked. Python can call curl through `subprocess` and parse the JSON. No helper file is required.
- Authenticate with `Authorization: Bearer $SPHERON_API_KEY` only over HTTPS to `app.spheron.ai`. Never print, log, commit or forward the key to a VM. Disable shell tracing and avoid verbose request logs.
- To diagnose access, use curl for public `GET /gpu-offers?limit=1`, then authenticated `GET /balance`. Public offers alone do not verify authentication. If blocked, report the endpoint, HTTP status and sanitized error. Distinguish a proxy or Cloudflare response from a Spheron API error.

## Before spending credits

1. Check existing deployments to avoid duplicate rentals. Only manage instances created for this task or explicitly identified by me.
2. Choose the cheapest available offer that meets the workload's CPU, RAM, GPU, VRAM, storage and runtime needs. Use `GET /gpu-offers?computeType=cpu` for CPU nodes or `?computeType=gpu` for GPUs. Check live prices and minimum billed time on every run.
3. Estimate total cost, including setup, minimum runtime and storage. Respect my budget across all instances and retries. If the projected cost exceeds it, ask before proceeding.
4. For remote commands, check `extras.capabilities.sandbox` and request `agentAccess: true` at creation. Verify support on CPU offers individually. If unsupported, establish a working execution and result retrieval plan before renting.

## Launch and run

- Use a unique task name, a saved SSH key ID and the exact offer fields. Include a server-side timer in the initial `POST /deployments`. For disposable VMs set `timers.terminateAt` in UTC with enough time for startup, work and export. For machines I want to keep, check stop support and use an auto-stop timer. Verify the saved timer with `GET /deployments/{id}/timers`.
- Record the deployment ID immediately. If a create request times out, look up the unique name before retrying. Never blindly repeat a paid request.
- Poll `GET /deployments/{id}/agent` until ready and reachable. Use the sandbox command and file endpoints. For long jobs, run in the background, save the command ID, poll progress and checkpoint results outside the VM. Reconnect to an existing job instead of resubmitting it.
- Verify the workload actually used the requested hardware. For PyTorch CUDA tests, check the device, synchronize before timing ends and compare a small result against a CPU reference.

## Cleanup and reporting

- Retrieve and verify outputs before deletion. On success, failure or cancellation, clean up disposable instances created for this task. Keep the server timer as a fallback.
- Use `DELETE /deployments/{id}?whenAllowed=true`. A 202 response means deletion is **scheduled**. Report the scheduled time and verify final status when possible. Only say **terminated** after confirmation. If cleanup fails, flag the deployment ID and remaining billing risk immediately.
- For retained machines, stop or resume as requested, verify the resulting state and timer, and disclose ongoing storage charges.
- Report the result, hardware, runtime, artifact locations, actual or estimated cost, deployment ID and cleanup status. Never imply that a spending estimate is a provider-enforced cap.
