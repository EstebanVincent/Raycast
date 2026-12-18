# Raycast Scripts

Personal [Raycast](https://raycast.com) script collection.

## Structure

```
scripts/   # Raycast script commands
envs/      # Per-script .env files (gitignored)
utils.zsh   # Shared helper: load_env
```

## Scripts

| Script                                     | Icon | Arguments                                   | Description                                                                                       |
| ------------------------------------------ | ---- | ------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `azure-firewall-add-ip-eloquentia-uat.zsh` | 🔥   | IPv4 (optional, default: public IP)         | Add an IPv4 to the Storage, Cosmos Mongo vCore, Document Intelligence and Key Vault firewalls (Eloquentia UAT); runs `az login` if needed |
| `base64.zsh`                               | 🔡   | `encode \| decode`, text/file path (optional) | Encode/decode base64 — text, file path, or clipboard                                              |
| `get_graph_user.zsh`                       | 👤   | User ID or UPN                              | Fetch MS Graph user info by ID or UPN                                                             |
| `get_graph_user_id.zsh`                    | 👤   | Email or UPN                                | Look up Graph user ID by email or UPN, copy it (uses `get_graph_user.env`)                        |
| `imgflip-meme.zsh`                         | 🖼️   | Meme query                                  | Generate a meme via imgflip webhook, copy to clipboard                                            |
| `ipv4-get.zsh`                             | 🌐   | —                                           | Copy public IPv4 to clipboard                                                                     |
| `no-as-a-service.zsh`                      | ❌   | —                                           | Random rejection reason from No-as-a-Service, copied to clipboard                                 |
| `open-repo.zsh`                            | 📁   | Repo name                                   | Fuzzy search repos (`fzf`) and open the best match in Finder                                      |
| `x.zsh`                                    | 🤖   | —                                           | Copy Bruno ✕ character to clipboard                                                               |

## Environment files

Scripts that need secrets use `load_env` from `utils.zsh`. Each script auto-loads `envs/<script-name>.env` at runtime.

**Example** — `envs/get_graph_user.env`:

```env
AZURE_TENANT_ID="..."
AZURE_CLIENT_ID="..."
AZURE_CLIENT_SECRET="..."
```

**Example** — `envs/imgflip-meme.env`:

```env
N8N_WEBHOOK_BASE_URL="..."
N8N_WEBHOOK_IMGFLIP_API_KEY="..."
```

**Example** — `envs/open-repo.env` (numbered from 1; roots are searched up to `REPO_DEPTH` levels, paths are added as-is):

```env
REPO_ROOT_1="/path/to/repos"
REPO_PATH_1="/path/to/single/repo"
REPO_DEPTH=3
```

**Example** — `envs/azure-firewall-add-ip-eloquentia-uat.env`:

```env
TENANT="..."
SUBSCRIPTION="..."
RESOURCE_GROUP="..."
STORAGE_ACCOUNT="..."
MONGO_CLUSTER="..."
COGNITIVE_ACCOUNT="..."
KEY_VAULT="..."
```

> **Keep `envs/` out of version control.**

## Adding a new script

1. Create `scripts/my-script.zsh` with Raycast metadata headers.
2. Source the helper and call `load_env`:
   ```bash
   source "$HOME/Raycast/utils.zsh"
   load_env VAR1 VAR2 || exit 1
   ```
3. Create the matching `envs/my-script.env` with the required variables.
