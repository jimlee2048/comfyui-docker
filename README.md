# ComfyUI Docker Image

> [!IMPORTANT]
>
> **This project has reached its end of life and is no longer maintained.**
>
> - Automated image builds have been discontinued.
> - No further releases, bug fixes, or security updates are planned.
> - Existing images remain available on [Docker Hub](https://hub.docker.com/r/jimlee2048/comfyui-docker), but the `latest` and `nightly` tags will no longer be updated.

## Build your own ComfyUI image

As the ComfyUI ecosystem evolves, a single prebuilt image can hardly meet everyone's needs.

I've shifted my focus to [**ComfyUI Docker Helper**](https://github.com/jimlee2048/comfyui-docker-helper) (`cdh`), a tool I developed to make building customized ComfyUI Docker images easier.

- Choose your own ComfyUI and PyTorch versions.
- Customize Python packages, custom nodes, and model downloads.
- Lock dependency versions for more reproducible builds.

**Get started** · [English](https://github.com/jimlee2048/comfyui-docker-helper#quick-start) · [简体中文](https://github.com/jimlee2048/comfyui-docker-helper/blob/main/README.zh-CN.md#快速开始)

Please note that `cdh` is still in early development and uses a different configuration format. Existing configurations will need to be adapted.

Thank you to everyone who has used and supported this project!

---

## Legacy documentation

These instructions apply only to the prebuilt [`jimlee2048/comfyui-docker`](https://hub.docker.com/r/jimlee2048/comfyui-docker) images. They were designed for personal use with the ComfyUI web interface. Avoid using them on production servers.

### Features

- CUDA environment with PyTorch, Nunchaku, SageAttention, xFormers, and other [preinstalled packages](https://github.com/jimlee2048/comfyui-docker/blob/main/Dockerfile.cuda).
- Startup configuration for custom nodes and models, with script hooks and file filters.
- Support for Git and Comfy Registry nodes, aria2 downloads, and optional mirrors for mainland China.

### Image tags

| [Tag](https://hub.docker.com/r/jimlee2048/comfyui-docker/tags) | Contents |
| --- | --- |
| `vX.Y.Z` | A specific ComfyUI release |
| `latest` | The last successful release build |
| `nightly` | The last successful build from the ComfyUI development branch |

### Environment variables

| Variable | Purpose | Default |
| --- | --- | --- |
| `INIT_NODE` | Install or remove custom nodes at startup | `true` |
| `UPDATE_NODE` | Update custom nodes at startup | `false` |
| `INIT_MODEL` | Download or remove models at startup | `true` |
| `BOOT_CONFIG_INCLUDE` | Regex for boot config files to include | Unset |
| `BOOT_CONFIG_EXCLUDE` | Regex for boot config files to exclude | Unset |
| `COMFYUI_EXTRA_ARGS` | Additional ComfyUI launch arguments | Unset |
| `HF_API_TOKEN` | [Hugging Face token](https://huggingface.co/settings/tokens) for restricted models | Unset |
| `CIVITAI_API_TOKEN` | Civitai token for restricted models | Unset |
| `CN_NETWORK` | Use mirror endpoints for mainland China | `false` |
| `HF_ENDPOINT` | Hugging Face endpoint | `https://huggingface.co` or `https://hf-mirror.com` with `CN_NETWORK=true` |
| `CIVITAI_ENDPOINT` | Civitai endpoint | `https://civitai.com` or `https://civitai.work` with `CN_NETWORK=true` |

### Run a legacy image

1. Clone the [legacy repository](https://github.com/jimlee2048/comfyui-docker) and enter the Compose directory.

   ```bash
   git clone https://github.com/jimlee2048/comfyui-docker
   cd comfyui-docker/docker
   ```

2. Copy the [environment](https://github.com/jimlee2048/comfyui-docker/blob/main/docker/example.env) and [Compose](https://github.com/jimlee2048/comfyui-docker/blob/main/docker/compose.example.yml) examples. Review the settings and volume mounts before starting.

   ```bash
   cp example.env .env
   cp compose.example.yml compose.yml
   ```

3. Optionally, configure nodes and models in `config/`. Use [example.toml](https://github.com/jimlee2048/comfyui-docker/blob/main/docker/config/example.toml) as a template. The sample `.env` excludes files with `example` or `debug` in their names.

4. Start ComfyUI and open [http://localhost:8188](http://localhost:8188) once startup finishes. The first run may take longer while nodes and models download.

   ```bash
   docker compose up
   ```

   Use `docker compose up -d` to run in the background and `docker compose down` to stop.

### Apply configuration changes

After editing boot configs or environment variables, recreate the container from the Compose directory. Restarting ComfyUI from the web interface skips the container startup scripts.

```bash
docker compose down
docker compose up -d
```
