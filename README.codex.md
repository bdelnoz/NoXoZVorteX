<!--
Document : README.codex.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.0.0
Date : 2026-05-04 04:30
-->

# NoXoZVorteX

> **Version**: v2.7.5  
> **Date**: 2026-05-04  
> **Author**: Bruno DELNOZ <bruno.delnoz@protonmail.com>

---

## Description

This repository contains several local scripts centered on AI conversation exports and related utilities.

The main script is `analyse_conversations_merged.py`. It analyzes exported conversation JSON files, detects supported formats (`ChatGPT`, `LeChat`, `Claude`), removes apparent duplicates, extracts topics and skills, and writes CSV and TXT reports.

Other scripts present in the repository support adjacent tasks:

- `extract_and_collect_json.py`: scans the current directory tree, extracts `.zip` archives into `./extraction_zip/`, and collects extracted `.json` files into `./extraction_json/`.
- `extraire_titres_conversations.py`: extracts non-empty conversation titles from JSON files, optionally merges them into one TXT file, and supports filtering and exclusion.
- `testapi_lechat.sh`: tests a Mistral / Le Chat API endpoint and can send a message payload.
- `install.py`, `help.py`, `extractors.py`, `api_analyzer.py`, `analyzers.py`, `reporters.py`, `utils.py`, `categories.py`, and `config.py`: support modules for the main analysis workflow.

The inspected repository content suggests a practical purpose: collect AI-exported conversations, analyze them, and produce structured topic and skill reports.

---

## Main workflow

The normal workflow that can be identified from the current repository content is:

1. Optionally prepare source JSON files from ZIP archives with `extract_and_collect_json.py`.
2. Run `analyse_conversations_merged.py` on one or more JSON files, either in local mode or with the Mistral API.
3. Review generated CSV and TXT reports in the repository root.
4. Optionally run `extraire_titres_conversations.py` to extract only conversation titles.

Additional utility workflow:

- `testapi_lechat.sh` can be used separately to test an API endpoint with a local token file.

Only these modes were documented because they are directly visible in the repository files.

---

## Quick start

```bash
# Show the main script help
python3 analyse_conversations_merged.py --help

# Install the main script dependencies into its virtual environment
./analyse_conversations_merged.py --install

# Analyze JSON files locally with automatic format detection
python3 analyse_conversations_merged.py --exec --local --aiall --fichier "*.json"

# Prepare JSON files from ZIP archives
python3 extract_and_collect_json.py --exec

# Extract conversation titles from collected JSON files
python3 extraire_titres_conversations.py --exec --dir ./extraction_json

# Show the API test script help
./testapi_lechat.sh --help
```

---

## CLI arguments

| Argument | Short | Scope | Description | Default |
|---|---|---|---|---|
| `--help` | none | `analyse_conversations_merged.py` | Display help | off |
| `--exec` | none | `analyse_conversations_merged.py` | Run the analysis | off |
| `--install` | none | `analyse_conversations_merged.py` | Install dependencies | off |
| `--chatgpt` | none | `analyse_conversations_merged.py` | Force ChatGPT export format | off |
| `--lechat` | none | `analyse_conversations_merged.py` | Force LeChat export format | off |
| `--claude` | none | `analyse_conversations_merged.py` | Force Claude export format | off |
| `--aiall` | none | `analyse_conversations_merged.py` | Auto-detect all supported formats | off |
| `--auto` | none | `analyse_conversations_merged.py` | Alias for `--aiall` | off |
| `--local` | none | `analyse_conversations_merged.py` | Run local analysis without API calls | off |
| `--avec-contexte` | none | `analyse_conversations_merged.py` | Add context to detected subjects | off |
| `--merge-comp` | none | `analyse_conversations_merged.py` | Generate the merged skills report | off |
| `--simulate` | none | `analyse_conversations_merged.py` | Simulate API analysis | off |
| `--only-split` | none | `analyse_conversations_merged.py` | Analyze only conversations above the token split threshold | off |
| `--not-split` | none | `analyse_conversations_merged.py` | Analyze only conversations at or below the split threshold | off |
| `--cnbr` | none | `analyse_conversations_merged.py` | Analyze only one conversation number | none |
| `--fichier` | `-F` | `analyse_conversations_merged.py` | Input JSON file list or glob pattern | `AI_exportation_bruno.delnoz_protonmail.com_conversations.json` |
| `--model` | `-m` | `analyse_conversations_merged.py` | Mistral model name | `pixtral-large-latest` |
| `--workers` | `-w` | `analyse_conversations_merged.py` | Parallel worker count | `5` |
| `--delay` | `-d` | `analyse_conversations_merged.py` | Delay between API requests | `0.5` |
| `--remove` | none | `analyse_conversations_merged.py` | Remove generated CSV and log files | off |
| `--delete` | none | `analyse_conversations_merged.py` | Remove generated files with backup | off |
| `--undelete` | none | `analyse_conversations_merged.py` | Restore from the newest backup | off |
| `--prerequis` | none | `analyse_conversations_merged.py` | Check prerequisites | off |
| `--changelog` | none | `analyse_conversations_merged.py` | Show changelog | off |
| `--recursive` | none | `analyse_conversations_merged.py` | Search JSON files recursively | off |
| `--help` | `-h` | `extract_and_collect_json.py` | Display detailed help | off |
| `--exec` | `-exe` | `extract_and_collect_json.py` | Run ZIP extraction and JSON collection | off |
| `--prerequis` | `-pr` | `extract_and_collect_json.py` | Check prerequisites | off |
| `--install` | `-i` | `extract_and_collect_json.py` | Install prerequisites if needed | off |
| `--simulate` | `-s` | `extract_and_collect_json.py` | Dry-run mode | off |
| `--changelog` | `-ch` | `extract_and_collect_json.py` | Show changelog | off |
| `--help` | `-h` | `extraire_titres_conversations.py` | Display help | off |
| `--exec` | `-e` | `extraire_titres_conversations.py` | Run title extraction | off |
| `--prerequis` | `-pr` | `extraire_titres_conversations.py` | Check prerequisites | off |
| `--install` | `-i` | `extraire_titres_conversations.py` | Install prerequisites | off |
| `--simulate` | `-s` | `extraire_titres_conversations.py` | Dry-run mode | off |
| `--changelog` | `-ch` | `extraire_titres_conversations.py` | Show changelog | off |
| `--filter` | `-f` | `extraire_titres_conversations.py` | Filter JSON filenames by substring | empty string |
| `--merge` | `-m` | `extraire_titres_conversations.py` | Merge all extracted titles into one TXT file | off |
| `--exclude` | `-E` | `extraire_titres_conversations.py` | Exclude titles containing a given string | none |
| `--dir` | `-d` | `extraire_titres_conversations.py` | Directory containing JSON files | current directory |
| `--files` | none | `extraire_titres_conversations.py` | Explicit JSON file list | empty list |
| `--help` | none | `testapi_lechat.sh` | Display help | off |
| `--exec` | none | `testapi_lechat.sh` | Run the API test request | off |
| `--endpoint` | none | `testapi_lechat.sh` | Override API endpoint path | `/chat/completions` |
| `--create-chat` | none | `testapi_lechat.sh` | Set the chat name used by the script | `testing` |
| `--payload-content` | none | `testapi_lechat.sh` | Set the message content | `Quelle est la date aujourd'hui ?` |
| `--remove` | none | `testapi_lechat.sh` | Mark log removal | unclear in current script flow |
| `--delete` | none | `testapi_lechat.sh` | Delete generated files with backup support | off |
| `--undelete` | none | `testapi_lechat.sh` | Restore from the latest backup | off |
| `--prerequis` | none | `testapi_lechat.sh` | Check prerequisites | off |
| `--install` | none | `testapi_lechat.sh` | Install prerequisites with `apt-get` | off |
| `--simulate` | none | `testapi_lechat.sh` | Toggle simulation mode | `true` |
| `--changelog` | none | `testapi_lechat.sh` | Show changelog | off |

---

## Generated files

| Artifact | Pattern / Location |
|---|---|
| Main analysis CSV report | `resultat_analyse_sujets_*.csv` |
| Main analysis topics report | `resultat_sujets_par_domaines_*.txt` |
| Main merged skills report | `resultat_analyse_sujets_*_competences_par_domaines_*.txt` |
| Main analysis log | `log.analyse_chatgpt.v2.7.0.log` and `log.analyse_chatgpt*.log` |
| Rotated main analysis log | `log.analyse_chatgpt.v2.7.0.log.old` when rotation occurs |
| ZIP extraction log | `log.extract_and_collect_json.py.v1.7.log` |
| ZIP extraction directory | `./extraction_zip/` |
| Collected JSON directory | `./extraction_json/` |
| Title extraction log | `log.extraire_titres_conversations.v3.2.log` |
| Per-file title reports | `titres_<json_name>.extraire_titres_conversations.v3.2.txt` |
| Merged titles report | `titres_fusionnes.extraire_titres_conversations.v3.2.txt` |
| API test log | `log.testapi_lechat.vv2.11.log` |
| API test backup archive | `./backups/backup_testapi_lechat.vv2.11_*.tar.gz` |

Already present in the inspected repository root:

- `resultat_analyse_sujets_multi_local_20251231_004343.csv`
- `resultat_analyse_sujets_multi_local_20251231_005514.csv`
- `resultat_analyse_sujets_multi_local_20251231_005524.csv`
- `resultat_sujets_par_domaines_multi_20251231_004345.txt`
- `resultat_sujets_par_domaines_multi_20251231_005517.txt`
- `resultat_sujets_par_domaines_multi_20251231_005526.txt`
- `log.analyse_chatgpt.v2.7.0.log`

---

## Repository files

Important files and directories actually present in the repository:

- `analyse_conversations_merged.py`
- `extract_and_collect_json.py`
- `extraire_titres_conversations.py`
- `testapi_lechat.sh`
- `config.py`
- `install.py`
- `help.py`
- `extractors.py`
- `api_analyzer.py`
- `analyzers.py`
- `reporters.py`
- `utils.py`
- `categories.py`
- `README.md`
- `LICENSE`
- `doc/`
- `extraction_json/`
- `logs/`
- `outputs/`

---

## Safety notes

- `analyse_conversations_merged.py` can call the Mistral API through `https://api.mistral.ai/v1/chat/completions` when not using `--local` or `--simulate`.
- `analyse_conversations_merged.py` can remove generated CSV and log files through `--remove` and `--delete`, and can restore backups through `--undelete`.
- `install.py` creates a local virtual environment and installs Python packages with `pip`.
- `extract_and_collect_json.py` writes extracted archive content into `./extraction_zip/` and copies JSON files into `./extraction_json/`.
- `testapi_lechat.sh` performs network requests, reads a local token file (`.lechat`), can run `sudo apt-get update`, can install packages (`curl`, `jq`), and can delete or restore generated files.

---

## Current limitations

- The repository contains multiple scripts with different versions and scopes, so the repository-level entry point is clear, but the version story is not fully consistent.
- `analyse_conversations_merged.py` declares `v2.7.5`, while `config.py` still declares `v2.7.0`; generated file names and log names still reference `v2.7.0`.
- `testapi_lechat.sh` constructs `LOG_FILE` and backup names with `vv2.11`, because `SCRIPT_VERSION` already includes the `v` prefix and the file name template adds another `v`.
- Several script headers reference paths outside this repository, which suggests host-specific origin paths rather than repository-relative paths.
- `README.md` at the repository root contains only the repository name, so most descriptive context comes from code comments and files under `doc/`.
- The `outputs/` and `logs/` directories exist, but the inspected main scripts write visible report files directly in the repository root.
- No automated test suite or explicit validation command was identified from the current repository content.

---

## Author

Bruno DELNOZ  
bruno.delnoz@protonmail.com
