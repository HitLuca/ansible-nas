---
title: "Chromaplate"
---

Homepage: [https://github.com/HitLuca/chromaplate](https://github.com/HitLuca/chromaplate)

Turn flat, few-colour artwork into multi-material 3D-print plates: one watertight STL per colour, all in a shared coordinate system.

## Usage

Set `chromaplate_enabled: true` in your `inventories/<your_inventory>/group_vars/nas.yml` file.

The web interface is available at `http://ansible_nas_host_or_ip:8100`.

If you want to access Chromaplate externally, set `chromaplate_available_externally: true`.

## Specific Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `chromaplate_data_directory` | `{{ docker_home }}/chromaplate` | Storage for traced SVGs, STLs and job logs |
| `chromaplate_port` | `8100` | Web UI port |
| `chromaplate_hostname` | `chromaplate` | Container hostname |
| `chromaplate_container_name` | `chromaplate` | Container name |
| `chromaplate_image_name` | `hitluca94/chromaplate` | Docker image |
| `chromaplate_image_version` | `0.2.0` | Pinned image version |
| `chromaplate_memory` | `2g` | Memory limit |
| `chromaplate_available_externally` | `false` | Expose via Traefik |
| `chromaplate_uptime_kuma_monitor` | `"{{ uptime_kuma_monitor_all_services \| default(false) }}"` | Enable Uptime Kuma monitor |
