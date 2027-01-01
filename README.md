<img src="./assets/img/toji/dev101x.webp" width="100%" alt="DEV101X — Toji Fushiguro · cursed_energy = 0" />

<div align="center">

**[Microsoft MSRC Special Mention (2027)](https://msrc.microsoft.com/special-mention)** · **[OWASP WSTG Author](https://wstg.owasp.org/latest/01-About/)** · [35 merged pull requests across 12 featured projects](#upstream-contributions--recognition)


<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=18&pause=1200&color=EF4444&center=true&vCenter=true&width=900&lines=Detection+Engineering+%26+Applied+AI+Security;OWASP+%C2%B7+Elastic+%C2%B7+LOLBAS+%C2%B7+Nuclei+%C2%B7+libzip+%C2%B7+Kraken+%C2%B7+Kev+%C2%B7+Sentinel+%C2%B7+Atomic;Penetration+Tester+%40+Henkel+%C2%B7+M.Sc.+AI+(UB)" alt="Detection Engineering &amp; Applied AI Security · Penetration Tester at Henkel · M.Sc. AI (UB)"/>

</div>

```bash
dev101x@kali:~$ whoami
```

**Yared Henriquez (`DevCop95` / `Dev101x`)** — Security Researcher specializing in **Detection Engineering (Offense-to-Defense)** and **Applied AI Security**, based in **Cartagena, Colombia** 🇨🇴. Currently a Penetration Tester at **Henkel** (Switzerland · Remote) and M.Sc. in Artificial Intelligence candidate at **Universitat de Barcelona**.

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-dev101x.online-b9271b?style=flat-square&labelColor=17171b&logo=googlechrome&logoColor=white)](https://dev101x.online/)
[![Research Deep Dives](https://img.shields.io/badge/Research-Deep_Dives-b9271b?style=flat-square&labelColor=17171b&logo=gitbook&logoColor=white)](https://dev101x.online/research/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yared--dev-343033?style=flat-square&labelColor=17171b&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yared-dev)
[![X](https://img.shields.io/badge/@Devcop101-343033?style=flat-square&labelColor=17171b&logo=x&logoColor=white)](https://x.com/Devcop101)
[![Email](https://img.shields.io/badge/Email-yared.henriquezb-343033?style=flat-square&labelColor=17171b&logo=gmail&logoColor=white)](mailto:yared.henriquezb@gmail.com)
[![Profile views](https://komarev.com/ghpvc/?username=DevCop95&style=flat-square&labelColor=17171b&color=ef4444&label=views&v=1798761600)](https://github.com/DevCop95)

</div>

```bash
dev101x@kali:~$ cat focus.txt
```

- 🛡️ **Detection Engineering & Threat Emulation:** Full *Offense → Emulation → Detection* lifecycle across Windows LOLBins and RMM tooling (**LOLBAS**, **LOLRMM**, **Red Canary Atomic Red Team**, **SigmaHQ**, **Elastic Security**, **Microsoft Sentinel**) and endpoint kernel-handle correlation (**[`BDB-Guardian`](https://github.com/DevCop95/BDB-Guardian)**, cited by **[CUHK ITSC](https://www.itsc.cuhk.edu.hk/en/all-it/information-security/information-security-alerts/microsoft-denial-of-service-vulnerability-bigdiskbuster-cve-unknown/)**).
- 🤖 **Applied AI Security:** I fixed duplicate attachments in [NVIDIA garak #2357](https://github.com/NVIDIA/garak/pull/2357) and added request limits, asynchronous tokenization and a cleaner shutdown to kev ([#312](https://github.com/jaredpalmer/kev/pull/312), [#316](https://github.com/jaredpalmer/kev/pull/316), [#321](https://github.com/jaredpalmer/kev/pull/321)). I released [RenegadeSec-4B](https://github.com/renegadecrew/RenegadeSec-4B), a fine-tuned model for detection engineering. I also build [security review skills for coding agents](https://github.com/DevCop95/cyhber-deploy) and [evaluate LLM guardrails](https://github.com/DevCop95/promt).
- 🎯 **Offensive Security, Systems & Automation:** Listed author of the **[OWASP Web Security Testing Guide](https://wstg.owasp.org/latest/01-About/)** (`#1900`, `#1901`, `#1907`, [`#1911`](https://wstg.owasp.org/latest/16-API_Testing/13-JSON-RPC_and_MCP/)), core Go matcher & auth-provider fixes merged upstream in **ProjectDiscovery Nuclei** (`#8378`, `#8379`, `#8880`), C integer-overflow/seek hardening merged in **`nih-at/libzip`** (`#678`), x64 AVX-512/Intel SDE fuzzing & AT&T printer fixes merged in **`AeneasVerif/kraken`** (`#372`, `#373`), authorized corporate penetration testing, **HackerOne** private programs, and scope-enforced recon/post-exploitation auditing (**[`bugbounty-lab101`](https://github.com/DevCop95/bugbounty-lab101)**, **[`pullgoscript`](https://github.com/DevCop95/pullgoscript)**, **[`shodan_reconsx`](https://github.com/DevCop95/shodan_reconsx)**).
- 🤝 Open to **Detection Engineering**, **Threat Research**, and **Applied AI Security** collaborations — 📫 [yared.henriquezb@gmail.com](mailto:yared.henriquezb@gmail.com).

> ⚠️ **Authorized use only.** Every offensive/security tool linked below is built for use in scoped engagements, CTFs, bug bounty programs and environments the operator owns or is authorized to test. None of it is intended for use against systems without explicit permission.

<img src="./assets/img/toji/restriction.svg" width="100%" alt="01 — Heavenly Restriction" />

## Featured Research (Deep Dives)

1. **[Abusing Windows OpenSSH (`KnownHostsCommand` & `PermitLocalCommand`) and Closing First-Match-Wins Detection Bypasses in KQL & Sigma](https://dev101x.online/research/windows-openssh-indirect-execution/)**  
   `LOLBAS #539/#532` (Merged) → `Azure/Azure-Sentinel #15693` (Merged) → `SigmaHQ #6585` · Covers pre-auth vs. post-auth `ssh.exe` vectors, `-F`/`.ssh/config` child-process lineage, pure-RE2 automaton closing OpenSSH first-match-wins evasion, and 21-case Azure Data Explorer validation (`12/12` TP, `0/9` FP).
2. **[From Disk-Exhaustion DoS against Windows Defender (`fsutil.exe` / BigDiskBuster) to Multi-SIEM & Kernel-Handle Detection](https://dev101x.online/research/bigdiskbuster-fsutil-defense-evasion/)**  
   `BDB-Guardian` ([CUHK ITSC cited](https://www.itsc.cuhk.edu.hk/en/all-it/information-security/information-security-alerts/microsoft-denial-of-service-vulnerability-bigdiskbuster-cve-unknown/)) → `LOLBAS #525` (Merged) → `Atomic Red Team #3439` (Merged, `T1685`) → `Elastic #6946` (Merged) → `SigmaHQ #6310` (Approved) · Covers native NT vs. LOLBin disk exhaustion, fixing `0xC0000374` (`RM_PROCESS_INFO`) and pipe deadlocks in Win32 handle correlation, safe emulation, and multi-SIEM detection.

## Upstream Contributions & Recognition

<div align="center">

[![OWASP WSTG Author](https://img.shields.io/badge/OWASP_WSTG-Author_%C2%B7_4_PRs_Merged-b9271b?style=flat-square&labelColor=17171b&logo=owasp&logoColor=white)](https://wstg.owasp.org/latest/01-About/)
[![LOLBAS Contributor](https://img.shields.io/badge/LOLBAS-4_PRs_Merged-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/LOLBAS-Project/LOLBAS/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged)
[![ProjectDiscovery Nuclei Contributor](https://img.shields.io/badge/ProjectDiscovery_Nuclei-3_PRs_Merged-b9271b?style=flat-square&labelColor=17171b&logo=go&logoColor=white)](https://github.com/projectdiscovery/nuclei/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged)
[![Elastic Security Contributor](https://img.shields.io/badge/Elastic_Security-PR_%236946_Merged-b9271b?style=flat-square&labelColor=17171b&logo=elastic&logoColor=white)](https://github.com/elastic/detection-rules/pull/6946)
[![libzip Contributor](https://img.shields.io/badge/libzip-PR_%23678_Merged-b9271b?style=flat-square&labelColor=17171b&logo=c&logoColor=white)](https://github.com/nih-at/libzip/pull/678)
[![AeneasVerif Kraken Contributor](https://img.shields.io/badge/AeneasVerif_Kraken-2_PRs_Merged-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/AeneasVerif/kraken/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged)
[![Kev Contributor](https://img.shields.io/badge/Kev-3_PRs_Merged-b9271b?style=flat-square&labelColor=17171b&logo=python&logoColor=white)](https://github.com/jaredpalmer/kev/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged)
[![NVIDIA garak Contributor](https://img.shields.io/badge/NVIDIA_garak-PR_%232357_Merged-b9271b?style=flat-square&labelColor=17171b&logo=nvidia&logoColor=white)](https://github.com/NVIDIA/garak/pull/2357)
[![Atomic Red Team Contributor](https://img.shields.io/badge/Atomic_Red_Team-2_PRs_Merged-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/redcanaryco/atomic-red-team/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged)
[![Microsoft Sentinel Contributor](https://img.shields.io/badge/Microsoft_Sentinel-PR_%2315693_Merged-b9271b?style=flat-square&labelColor=17171b&logo=microsoftazure&logoColor=white)](https://github.com/Azure/Azure-Sentinel/pull/15693)
[![LOLRMM Contributor](https://img.shields.io/badge/LOLRMM-PR_%23253_Merged-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/magicsword-io/LOLRMM/pull/253)
[![Maigret Contributor](https://img.shields.io/badge/Maigret-12_PRs_Merged-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/soxoj/maigret/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged)

</div>

> 🏆 **Microsoft Security Response Center (MSRC) Recognition:** Listed in [**MSRC Special Mentions (2027 · Jul '26 – Jun '27)**](https://msrc.microsoft.com/special-mention) under the **Microsoft Researcher Recognition Program** (*Yared Henriquez*).

### [**OWASP · Web Security Testing Guide**](https://github.com/OWASP/wstg)

Listed as an [author](https://wstg.owasp.org/latest/01-About/) of the guide. I authored the [`WSTG-APIT-13`](https://wstg.owasp.org/latest/16-API_Testing/13-JSON-RPC_and_MCP/) test case for JSON-RPC 2.0 and HTTP-based MCP endpoints ([#1911](https://github.com/OWASP/wstg/pull/1911)), expanded the SSRF filter-bypass section with IPv6, URL parser differentials, redirects and DNS rebinding ([#1900](https://github.com/OWASP/wstg/pull/1900)), and documented how soft 404s, SPA fallbacks and HTTP 200 bot challenges cause false positives in account enumeration ([#1901](https://github.com/OWASP/wstg/pull/1901)).

[![4 PRs Merged](https://img.shields.io/badge/4_PRs-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=owasp&logoColor=white)](https://github.com/OWASP/wstg/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged) · WSTG-APIT-13 · WSTG-INJT-23 · WSTG-IDNT-04

### [**LOLBAS Project · LOLBAS**](https://github.com/LOLBAS-Project/LOLBAS)

<div align="center">
  <a href="https://github.com/LOLBAS-Project/LOLBAS/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged">
    <img src="./assets/stats/lolbas-contributions.svg" alt="DevCop95 · LOLBAS Project — 4 merged pull requests (#525, #532, #539, #558)" width="640" />
  </a>
</div>

`Fsutil.exe` (`file createnew` Defender disk exhaustion), `Ssh.exe` (`KnownHostsCommand` pre-auth / `PermitLocalCommand` post-auth), `Scp.exe` (`KnownHostsCommand` pre-auth) & `Sftp.exe` (`KnownHostsCommand` pre-auth / `-S` direct spawn)

[![4 PRs Merged](https://img.shields.io/badge/4_PRs-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/LOLBAS-Project/LOLBAS/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged) · [T1685](https://attack.mitre.org/techniques/T1685/) · [T1202](https://attack.mitre.org/techniques/T1202/)

### [**Microsoft · Azure-Sentinel**](https://github.com/Azure/Azure-Sentinel)

`SshIndirectCommandExecution.yaml` M365 Defender KQL hunting query for Windows OpenSSH (`KnownHostsCommand`, `PermitLocalCommand`/`LocalCommand`, `ProxyCommand`, `-F`/`.ssh/config` child lineage & pure-RE2 first-match-wins defense; 21-case ADX `12/12` TP, `0/9` FP)

[![PR #15693 Merged](https://img.shields.io/badge/PR_%2315693-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/Azure/Azure-Sentinel/pull/15693) · [T1202](https://attack.mitre.org/techniques/T1202/) · [T1059](https://attack.mitre.org/techniques/T1059/)

### [**Elastic · detection-rules**](https://github.com/elastic/detection-rules)

Official Elastic Security EQL rule (`Suspicious File Creation with Fsutil`) detecting LOLBin `fsutil.exe file createnew` / `seteof` abuse for Windows Defender disk-exhaustion DoS, resilient to renamed binaries via `?process.pe.original_file_name`

[![PR #6946 Merged](https://img.shields.io/badge/PR_%236946-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=elastic&logoColor=white)](https://github.com/elastic/detection-rules/pull/6946) · Elastic EQL · [T1685](https://attack.mitre.org/techniques/T1685/) · [T1562.001](https://attack.mitre.org/techniques/T1562/001/)

### [**ProjectDiscovery · nuclei**](https://github.com/projectdiscovery/nuclei)

Core Go scanner & auth-provider fixes: scope multi-secret dynamic auth strategies to each secret's target domains (`#8880`), preserve template markers/DSL expressions in `case-insensitive` word matchers (`#8378`), and fix `AND`/`OR` semantics on non-boolean results and marker errors in `MatchDSLWithOptions` (`#8379`)

[![3 PRs Merged](https://img.shields.io/badge/3_PRs-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/projectdiscovery/nuclei/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged) · Go · Scanner Engine & Auth Provider

### [**nih-at · libzip**](https://github.com/nih-at/libzip)

C integer-overflow/underflow hardening: enforce cap in `UNSIGNED_PLUS_SIGNED_FITS_CAPPED`, fix window seek/offset overflows (`zip_source_window.c`) & add `UINT64_MAX` regression tests verified under ASan/UBSan

[![PR #678 Merged](https://img.shields.io/badge/PR_%23678-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/nih-at/libzip/pull/678) · C · Integer / Memory Safety

### [**AeneasVerif · kraken**](https://github.com/AeneasVerif/kraken)

Formal x64 verification & differential testing: added AVX-512 & Intel SDE support to the differential fuzzer (`#373`) and fixed nested `ConstExpr` sum/difference parenthesization in the AT&T assembly printer (`#372`)

[![2 PRs Merged](https://img.shields.io/badge/2_PRs-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/AeneasVerif/kraken/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged) · Lean 4 · x64 / Differential Fuzzing

### [**jaredpalmer · kev**](https://github.com/jaredpalmer/kev)

I added an HTTP body limit so the server rejects oversized requests before parsing JSON ([#312](https://github.com/jaredpalmer/kev/pull/312)). I then bounded the number of requests waiting for or running tokenization and moved that work off the event loop ([#316](https://github.com/jaredpalmer/kev/pull/316)). I also fixed shutdown so queued requests that have not started fail with a 503 instead of running after the server begins to close ([#321](https://github.com/jaredpalmer/kev/pull/321)).

[![3 PRs Merged](https://img.shields.io/badge/3_PRs-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=python&logoColor=white)](https://github.com/jaredpalmer/kev/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged) · Python · ASGI / LLM Serving Security

### [**NVIDIA · garak**](https://github.com/NVIDIA/garak)

I fixed a bug in `NVMultimodal` that sent an image or audio file twice when `embed_data=True`, once inline and again as a separate attachment.

[![PR #2357 Merged](https://img.shields.io/badge/PR_%232357-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=python&logoColor=white)](https://github.com/NVIDIA/garak/pull/2357) · Python · Multimodal LLM evaluation

### [**Red Canary · Atomic Red Team**](https://github.com/redcanaryco/atomic-red-team)

Multi-platform KeePass credential discovery/staging (`KeePass.config.xml`) & Windows Defender `%TEMP%` disk-exhaustion emulation

[![2 PRs Merged](https://img.shields.io/badge/2_PRs-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/redcanaryco/atomic-red-team/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged) · [T1555.005](https://attack.mitre.org/techniques/T1555/005/) · [T1685](https://attack.mitre.org/techniques/T1685/)

### [**magicsword-io · LOLRMM**](https://github.com/magicsword-io/LOLRMM)

AnyDesk custom per-org client coverage (`ad_*`), service normalization, EventLog 7045 telemetry & Sigma detection rules

[![PR #253 Merged](https://img.shields.io/badge/PR_%23253-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/magicsword-io/LOLRMM/pull/253) · [T1219](https://attack.mitre.org/techniques/T1219/)

### [**soxoj · maigret**](https://github.com/soxoj/maigret)

OSINT false-positive elimination (`Freelance.habr`, `Rlocman`, `Starsonice`/`Terminatorium`, `sanatorii`/`RussianFI`, `Dota2`, `Discord`, `Diveforum`, `ChaturBate`, `numer.ai`, `mstdn.business`), Imunify360/Stile HTTP-200 bot-challenge detection & `soupsieve ^4.0` security upgrade

[![12 PRs Merged](https://img.shields.io/badge/12_PRs-MERGED-b9271b?style=flat-square&labelColor=17171b&logo=github&logoColor=white)](https://github.com/soxoj/maigret/pulls?q=is%3Apr+author%3ADevCop95+is%3Amerged) · OSINT · Signal Integrity

**Active Upstream Review Pipeline:** [`OWASP/wstg #1908`](https://github.com/OWASP/wstg/pull/1908) (API rate limiting, `APPROVED` ×2 by Core Team) · [`AeneasVerif/kraken #437`](https://github.com/AeneasVerif/kraken/pull/437) · [`projectdiscovery/nuclei-templates #18421`](https://github.com/projectdiscovery/nuclei-templates/pull/18421) · [`AOMediaCodec/libavif #3518`](https://github.com/AOMediaCodec/libavif/pull/3518) & [`#3520`](https://github.com/AOMediaCodec/libavif/pull/3520) (C memory safety, ASan/UBSan) · [`SigmaHQ/sigma #6310`](https://github.com/SigmaHQ/sigma/pull/6310) & [`#6323`](https://github.com/SigmaHQ/sigma/pull/6323) (`APPROVED`, awaiting 2nd review) + [`#6585`](https://github.com/SigmaHQ/sigma/pull/6585) · [`redcanaryco/atomic-red-team #3504`](https://github.com/redcanaryco/atomic-red-team/pull/3504) (`T1202`, `validate-atomics` 3/3) · [`brave/brave-core #42214`](https://github.com/brave/brave-core/pull/42214).

<img src="./assets/img/toji/curse.svg" width="100%" alt="02 — Inventory Curse" />

## Security & AI Engineering Arsenal

<p><img src="./assets/img/toji/arsenal.webp" width="100%" alt="Toji Fushiguro at sunset with a sword on his back, alongside the symbols of Microsoft Sentinel, Atomic Red Team and Sigma" /></p>

<div align="center">

[![bugbounty-lab101](./assets/stats/pin-bugbounty-lab101.svg)](https://github.com/DevCop95/bugbounty-lab101)
[![shodan_reconsx](./assets/stats/pin-shodan_reconsx.svg)](https://github.com/DevCop95/shodan_reconsx)

</div>

| Project | Stack | Description |
|---|---|---|
| 🏹 [**bugbounty-lab101**](https://github.com/DevCop95/bugbounty-lab101) | `Shell` · `Recon` | Scope-enforced bug bounty workspace: automated recon/vuln pipeline, read-only MCP endpoint probe, AI/agent tool catalog, report templates, CVE/CWE watchlists |
| 🛡️ [**BDB-Guardian**](https://github.com/DevCop95/BDB-Guardian) | `PowerShell` · `Win32/C#` | Windows Defender DoS defensive monitor correlating `MRT.exe` + volume handles (cited by CUHK ITSC, LOLBAS #525 & Atomic #3439) |
| 🔒 [**pullgoscript**](https://github.com/DevCop95/pullgoscript) | `Go` · `Assembly` | Windows credential-exposure audit toolkit & hardened `127.0.0.1` console with fuzzing & `gosec` (`T1003`/`T1555`/`T1547`/`T1055`) |
| 🤖 [**cyhber-deploy**](https://github.com/DevCop95/cyhber-deploy) | `Python` · `AI Sec` | Multi-layer security review skill for AI coding agents (`Grade A` on SkillsDirectory; packaged in `agents.nix`) |
| 🧠 [**RenegadeSec-4B**](https://github.com/renegadecrew/RenegadeSec-4B) | `Python` · `LoRA` | Bilingual (EN/ES) detection engineering & CTI fine-tune of Qwen3.5-4B, with [GGUF builds](https://huggingface.co/dev101x/RenegadeSec-4B-GGUF) for Ollama |
| 🔍 [**shodan_reconsx**](https://github.com/DevCop95/shodan_reconsx) | `Python` · `OSINT` | Zero-dependency passive hostname reconnaissance via `ctl.shodan.io` (`unittest` + CI) |
| 🧪 [**dev101x-pentest-lab**](https://github.com/DevCop95/dev101x-pentest-lab) | `Docker` · `Python` | Self-contained Pro Lab box: blind SQLi → internal network pivot → SUID privesc, with live flag engine |

## Tech Stack

<div align="center">

**Detection & Threat Engineering**

![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-a5241d?style=for-the-badge)
![Sigma](https://img.shields.io/badge/Sigma_Rules-a5241d?style=for-the-badge)
![KQL](https://img.shields.io/badge/KQL_Sentinel_%2F_MDE-a5241d?style=for-the-badge)
![Elastic EQL](https://img.shields.io/badge/Elastic_EQL-a5241d?style=for-the-badge&logo=elastic&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-a5241d?style=for-the-badge)

**Systems, Offensive & Applied AI**

![Python](https://img.shields.io/badge/Python-302e31?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-302e31?style=for-the-badge&logo=go&logoColor=white)
![C](https://img.shields.io/badge/C-302e31?style=for-the-badge&logo=c&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-302e31?style=for-the-badge&logo=gnubash&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-302e31?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-302e31?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-302e31?style=for-the-badge&logo=linux&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-302e31?style=for-the-badge&logo=langchain&logoColor=white)

</div>

## Experience

| Period | Role | Company |
|---|---|---|
| 2026 — present | 🛡️ Penetration Tester | Henkel · Switzerland (Remote · Part-time) |
| 2022 — 2025 | 🏢 Chief Technology Officer | EXIA S.A.S — Cartagena, CO |
| 2021 — 2024 | 💻 Associate Software Developer (QA & Testing) | Google (Affiliate / Extended Workforce) |
| 2020 — present | 🚀 Freelance · Offensive Security & AI | Independent |

## Education

| Period | Degree | Institution |
|---|---|---|
| 2024 — present | 🤖 Master's in Artificial Intelligence | Universitat de Barcelona |
| 2017 — 2021 | 🎓 Systems & Computer Engineering | Universidad Tecnológica de Bolívar |
| 2013 — 2017 | 💡 Systems & Computer Technology | Universidad Tecnológica de Bolívar |

<img src="./assets/img/toji/zero.svg" width="100%" alt="03 — Zero Cursed Energy" />

## GitHub Stats

<a href="https://github.com/DevCop95?tab=repositories"><img src="./assets/img/toji/git.svg" width="100%" alt="Git · Browse my repositories" /></a>

<div align="center">

<img src="./assets/stats/github-stats.svg" alt="DevCop95's GitHub stats" />
&nbsp;
<img src="./assets/stats/top-langs.svg" alt="Languages by bytes in public repositories, excluding forks, HTML and CSS" />

</div>

## Hack The Box

<div align="center">

<a href="https://profile.hackthebox.com/profile/019f8d0f-a8d2-73bb-8f12-d863b7261aa3">
  <img src="assets/stats/htb-profile.svg" alt="dev101x · Hack The Box XP rank — Master · Colombia" width="640" />
</a>

<p><sub>HTB Labs · November 2026</sub></p>

[![HTB Labs rank — Pro Hacker](https://img.shields.io/badge/Labs_Rank-Pro_Hacker-b9271b?style=for-the-badge&logo=hackthebox&logoColor=white&labelColor=0d1117)](https://profile.hackthebox.com/profile/019f8d0f-a8d2-73bb-8f12-d863b7261aa3)
[![HTB Country Ranking](https://img.shields.io/badge/Colombia-Top_2-b9271b?style=for-the-badge&labelColor=0d1117)](https://profile.hackthebox.com/profile/019f8d0f-a8d2-73bb-8f12-d863b7261aa3)
[![HTB Profile](https://img.shields.io/badge/View_live_profile-dev101x-b9271b?style=for-the-badge&logo=hackthebox&logoColor=white&labelColor=0d1117)](https://profile.hackthebox.com/profile/019f8d0f-a8d2-73bb-8f12-d863b7261aa3)

</div>

<p><img src="./assets/img/toji/epilogue.webp" width="100%" alt="Toji Fushiguro · A rooftop at dusk, a glance and a half smile" /></p>

<details>
<summary><strong>Why Toji?</strong></summary>

If you only look for cursed energy, the room seems empty.

```python
cursed_energy = 0
toji_present = True
```

That’s what I love about detection engineering. What else would you look for?

</details>

<div align="center">

<sub><a href="https://github.com/DevCop95">DevCop95</a> · Detection Engineering &amp; Applied AI Security · Cartagena, Colombia 🇨🇴</sub>

</div>
