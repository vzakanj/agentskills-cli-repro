# agentskills-cli-repro

Reproduction for [agentskills-cli](https://github.com/mysticmind/agentskills-cli) recording a
**local** skill's source as an **absolute path** in `skills-lock.json`.

`skills-lock.json` is meant to be committed, so an absolute path
breaks `agentskills-cli restore` on every other machine or checkout.
The source should be stored relative to the project root (`./agent-skills/dummy-skill`).

## Contents

| Path                                | Purpose                                                |
| ----------------------------------- | ------------------------------------------------------ |
| `mise.toml`                         | Pins .NET SDK `11.0.100` and `agentskills-cli` `1.1.0` |
| `agent-skills/dummy-skill/SKILL.md` | Minimal local skill to install                         |

## Prerequisites

Clone the repo first:

```bash
git clone <this-repo> agentskills-cli-repro
cd agentskills-cli-repro
```

Then set up the tools using one of the two options below.

### Option A: with mise

1. Install [mise](https://mise.jdx.dev/getting-started.html):

   ```bash
   curl https://mise.run | sh      # or: brew install mise
   ```

2. Activate mise in your shell so the tools in `mise.toml` are on `PATH` inside this directory
   (use `bash` or `fish` instead of `zsh` as appropriate), then restart the shell:

   ```bash
   echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc
   ```

3. Trust this repo's `mise.toml` and install the pinned .NET SDK and `agentskills-cli`:

   ```bash
   mise trust && mise install
   ```

> If you skip shell activation, prefix the commands below with `mise exec --`,
> e.g. `mise exec -- agentskills-cli --version`.

### Option B: without mise

1. Download and install the .NET SDK 11.0.100 (the version pinned in `mise.toml`) from
   <https://dotnet.microsoft.com/download/dotnet/11.0>.

2. Install `agentskills-cli` 1.1.0 as a global tool:

   ```bash
   dotnet tool install --global agentskills-cli --version 1.1.0
   ```

   Make sure `~/.dotnet/tools` is on your `PATH`.

## Steps to reproduce

```bash
agentskills-cli --version   # 1.1.0

# Install the local dummy skill into the project
agentskills-cli add ./agent-skills/dummy-skill -a claude-code -y

# Inspect the project lock file
cat skills-lock.json
```

## Actual result

The `source` of the local skill is the absolute path on this machine:

```json
{
  "version": 1,
  "skills": {
    "dummy-skill": {
      "source": "<absolute-path-to-repo>/agent-skills/dummy-skill",
      "sourceType": "local",
      "computedHash": "c016a7eb417bc3586e7205aafece152a7081428b2bc5b878db0b780fe9d1ca5f"
    }
  }
}
```

## Expected result

The `source` is relative to the project root, so the lock file works in any checkout:

```json
{
  "version": 1,
  "skills": {
    "dummy-skill": {
      "source": "./agent-skills/dummy-skill",
      "sourceType": "local",
      "computedHash": "c016a7eb417bc3586e7205aafece152a7081428b2bc5b878db0b780fe9d1ca5f"
    }
  }
}
```

## Status

Not fixed. Reproduces with the latest release (`1.1.0`) and on upstream `main`.

## Clean up

```bash
rm -rf .agents skills-lock.json
```
