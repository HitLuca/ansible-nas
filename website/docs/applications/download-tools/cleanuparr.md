---
title: "Cleanuparr"
---

Homepage: [https://github.com/Cleanuparr/Cleanuparr](https://github.com/Cleanuparr/Cleanuparr)

Automated cleanup and maintenance for your *arr download queue: removes stalled or unwanted downloads, deletes unmanaged files and fixes imports.

## Usage

Set `cleanuparr_enabled: true` in your `inventories/<your_inventory>/group_vars/nas.yml` file.

The web interface is available at `http://ansible_nas_host_or_ip:11011`.

If you want to access Cleanuparr externally, set `cleanuparr_available_externally: true`.

## Specific Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `cleanuparr_data_directory` | `{{ docker_home }}/cleanuparr` | Configuration storage |
| `cleanuparr_download_directory` | `{{ downloads_root }}` | Downloads share, mounted at `/downloads` for orphaned-file cleanup |
| `cleanuparr_port` | `11011` | Web UI port |
| `cleanuparr_hostname` | `cleanuparr` | Container hostname |
| `cleanuparr_user_id` | `"0"` | Host user ID the container runs as |
| `cleanuparr_group_id` | `"0"` | Host group ID the container runs as |
| `cleanuparr_container_name` | `cleanuparr` | Container name |
| `cleanuparr_image_name` | `ghcr.io/cleanuparr/cleanuparr` | Docker image |
| `cleanuparr_image_version` | `2.11.5` | Pinned image version |
| `cleanuparr_memory` | `1g` | Memory limit |
| `cleanuparr_available_externally` | `false` | Expose via Traefik |
| `cleanuparr_uptime_kuma_monitor` | `"{{ uptime_kuma_monitor_all_services \| default(false) }}"` | Enable Uptime Kuma monitor |
