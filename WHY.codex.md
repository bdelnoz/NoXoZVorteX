<!--
Document : WHY.codex.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.0.0
Date : 2026-05-04 04:30
-->

# Why this project exists

This repository exists to work with exported AI conversations as operational data rather than leaving them as raw JSON or ZIP archives.

The main script, `analyse_conversations_merged.py`, exists to turn conversation exports into structured reports about subjects and skills. The inspected documentation and help text repeatedly point to a practical use case: extracting knowledge and skills from AI conversations and organizing them into reusable outputs such as CSV and TXT reports.

The repository also contains supporting utilities for upstream preparation and side workflows:

- `extract_and_collect_json.py` exists to unpack ZIP archives and gather JSON files into one working location.
- `extraire_titres_conversations.py` exists to extract and optionally merge conversation titles.
- `testapi_lechat.sh` exists to test an API endpoint with a local token and optional custom payload.

---

## Main goals

- Extract conversation data from AI export files already stored as ZIP or JSON.
- Detect supported export formats from `ChatGPT`, `LeChat`, and `Claude`.
- Analyze conversation content locally or through the Mistral API.
- Produce structured reports for topics and skills.
- Support title-only extraction as a lighter reporting workflow.
- Keep operational logs for traceability.
- Provide prerequisite and installation helpers for the main workflows.

---

## Operational value

This repository has practical value in several concrete ways visible from the inspected files.

Repeatability:
- The scripts expose explicit CLI options for install, prerequisite checks, execution, simulation, and report generation.

Traceability:
- Multiple scripts write log files and include embedded version/date metadata.
- The main analysis script also prints a detailed execution summary and records generated file paths.

Automation:
- ZIP extraction, JSON collection, format detection, duplicate detection, conversation splitting, analysis, and report generation are automated.

Safety:
- Several scripts include simulation or dry-run behavior.
- Backup and restore paths exist for some delete operations.
- `extract_and_collect_json.py` documents validation against unsafe archive paths.

Local and system administration value:
- The repository reduces manual file collection and repetitive export handling.
- It automates environment setup through a local virtual environment for the Python analysis workflow.

Security and diagnostic value:
- The repository is not a security tool in the narrow sense, but it does handle API keys, package installation, logging, and file deletion paths that matter operationally.
- `testapi_lechat.sh` provides a direct API diagnostic workflow.

Documentation value:
- The repository includes English and French documentation under `doc/`, plus help and changelog text embedded directly in scripts.

---

## Design intent

The repository appears to be structured around a main operational script supported by focused helper modules and separate utility scripts.

Main scripts:
- `analyse_conversations_merged.py` is the central orchestrator.
- `extract_and_collect_json.py`, `extraire_titres_conversations.py`, and `testapi_lechat.sh` cover narrower workflows.

Separation between install, run, cleanup, and check modes:
- The main analysis script separates `--install`, `--prerequis`, `--exec`, `--remove`, `--delete`, `--undelete`, and `--changelog`.
- The title extraction script separates help, prerequisite check, installation, simulation, execution, merge, and filtering.
- The ZIP extraction script separates help, prerequisite check, installation, simulation, execution, and changelog display.

Logs, results, and output folders:
- Report files are generated with explicit filenames.
- Log files exist per workflow.
- `extraction_json/` is used as a working directory for collected JSON files.
- `outputs/` and `logs/` directories are present, although the inspected main scripts still generate visible outputs in the repository root.

Simulation and dry-run behavior:
- `analyse_conversations_merged.py` supports `--simulate`.
- `extract_and_collect_json.py` supports `--simulate`.
- `extraire_titres_conversations.py` supports `--simulate`.
- `testapi_lechat.sh` defaults to simulation mode unless changed.

Safety controls:
- The code includes prerequisite checks, log rotation, some backup logic, duplicate detection, and guarded execution paths.

---

## Safety rationale

- The main analysis workflow can call a remote API and can delete generated files.
- The installation workflow can create a virtual environment and install Python packages.
- The ZIP extraction workflow writes extracted content and collected JSON files to disk.
- The API test shell script can perform network calls, use a secret token, run `sudo apt-get update`, install packages, and create or restore backup archives.

These behaviors suggest the repository is meant for hands-on local operational use, not only for passive documentation.

---

## Current scope

The repository currently covers:

- ZIP-to-JSON preparation for conversation exports.
- Multi-format conversation analysis for `ChatGPT`, `LeChat`, and `Claude`.
- Topic and skill report generation.
- Title extraction from JSON conversation files.
- API endpoint testing for a Mistral / Le Chat workflow.
- Local helper modules for extraction, categorization, logging, reporting, prerequisite checks, and installation.

The repository is not empty or minimal. It already contains operational scripts, helper modules, documentation files, a populated `extraction_json/` directory, and generated reports in the repository root.

Some areas remain unclear from the current repository content:

- The exact role of the existing `outputs/` and `logs/` directories is unclear because the inspected scripts visibly write their main generated files in the repository root.
- The intended canonical repository version is unclear because script and configuration versions do not fully match.

---

## Non-goals

- No explicit non-goals were identified from the inspected repository content.
