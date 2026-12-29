<h1 align="center">vault-unlock</h1>

<p align="center">Extract WeChat (WCDB / SQLCipher 4) database encryption keys on Linux, macOS, and Windows, for your own account on your own device.</p>

![stars](https://img.shields.io/github/stars/rajlad39/vault-unlock?style=social) ![last commit](https://img.shields.io/github/last-commit/rajlad39/vault-unlock) ![issues](https://img.shields.io/github/issues/rajlad39/vault-unlock) ![python](https://img.shields.io/badge/language-Python-3776AB)

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Windows runtime Config.Cipher scan](#windows-runtime-configcipher-scan)
- [How it works](#how-it-works)
- [Compatibility](#compatibility)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Security notes](#security-notes)
- [FAQ](#faq)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

This repository collects scripts that recover the database encryption key for WeChat's local
databases. WeChat stores its chat databases encrypted with WCDB, which uses SQLCipher 4 under
the hood. The tool reads the key material from the WeChat process on your own machine, derives
the per-database key, verifies it with HMAC, and decrypts the database pages into a standard
SQLite file.

The project's stated scope is narrow: it targets the user's own account on the user's own device,
and it does not do bulk collection or talk to any server.

## What it does

1. Obtains key material from the running WeChat process. Older WeChat 4.0.x builds keep the raw
   key and salt in memory, so a memory scan finds them. Newer 4.1+ builds keep only a passphrase,
   so the tool captures it at login time with a debugger or a runtime scan.
2. Derives each database's real key with PBKDF2-HMAC-SHA512 (256,000 iterations) using that
   database's 16-byte salt, producing a 32-byte AES-256 key.
3. Checks the derived key against the database's first page with HMAC-SHA512. A key is accepted
   only if the HMAC matches.
4. Decrypts the database page by page with AES-256-CBC, recovering a standard SQLite file.

## Features

| Area | Capability |
|------|------------|
| Platforms | Linux, macOS, Windows, each with its own script |
| WeChat 4.0.x | Memory scan for raw key and salt |
| WeChat 4.1+ on Linux | ELF static analysis, then GDB breakpoint capture |
| WeChat 4.1+ on macOS | LLDB breakpoint on the system `CCKeyDerivationPBKDF` call |
| WeChat 4.1+ on Windows | Read-only runtime scan of `Config.Cipher` objects |
| Verification | HMAC-SHA512 check of each derived key before use |
| Dependencies | No third-party pip packages; uses system crypto libraries |
| Shared logic | `wcdb_legacy_scan.py` is shared by all three platform scripts |

## Quick start / Installation

The tool is a set of single-file Python scripts. There is no `pip install` step.

Install the platform debugger, if you need it:

```bash
# Linux
sudo apt install gdb

# macOS (provides lldb)
xcode-select --install

# Windows
# Legacy memory scan and the runtime scan need no extra dependencies.
# capture-experimental needs cdb.exe, but only if you use that research path.
```

Clone the repository:

```bash
git clone https://github.com/rajlad39/vault-unlock.git
cd vault-unlock
```

## Usage

Run the command for your platform. Linux and macOS require `sudo` because the debugger must
attach to another process.

```bash
# Linux
sudo python3 wcdb_key_tool.py extract --decrypt

# macOS: first re-sign WeChat to remove Hardened Runtime (see the Prerequisite note in the script)
sudo codesign --force --deep --sign - /Applications/WeChat.app
sudo python3 wcdb_key_tool_macos.py extract --decrypt

# Windows: runtime scan first; WeChat 4.0.x falls back to memory scan automatically
python3 wcdb_key_tool_windows.py extract --decrypt

# Windows: research-only fallback path, not the main path
python3 wcdb_key_tool_windows.py capture-experimental
```

To run only the WeChat 4.0.x memory-scan path:

```bash
sudo python3 wcdb_key_tool.py extract --legacy-scan
sudo python3 wcdb_key_tool_macos.py extract --legacy-only
python3 wcdb_key_tool_windows.py extract --legacy-only
```

The first extraction on 4.1+ requires you to **log out of WeChat and log back in**. The key
derivation runs at login, so the breakpoint or scan can only catch it then. The captured
passphrase is cached, so you do not need to repeat this step later.

## Windows runtime Config.Cipher scan

The Windows 4.1+ main path is a read-only runtime scan. It does not depend on breakpoint
guessing. The script:

1. Locates `com.Tencent.WCDB.Config.Cipher` related objects in the WeChat process.
2. Decodes candidate `x'<key><salt>'` fragments.
3. Validates each candidate against the database HMAC.
4. If nothing validates, falls back to the WeChat 4.0.x memory scan.

`capture-experimental` is kept as an optional research command. It does not affect `extract`.

## How it works

All three platforms end in the same cryptographic steps. They differ only in how they obtain the
starting material from the WeChat process.

| Step | What happens |
|------|--------------|
| 1. Get key material | Memory scan (4.0.x), or a debugger or runtime scan that captures the 4.1+ passphrase |
| 2. Derive key | PBKDF2-HMAC-SHA512, 256,000 iterations, per-database 16-byte salt, 32-byte output |
| 3. Verify | HMAC-SHA512 over the first database page must match the stored HMAC |
| 4. Decrypt | AES-256-CBC page-by-page decryption into a standard SQLite file |

Why WeChat 4.1+ needs a capture step: the process no longer keeps the raw key in memory. It
keeps only a passphrase, and the real key has to be derived from it with a slow computation. The
passphrase is computed once at login and then stays resident, so the tool has to catch that moment.

- **Linux:** The WeChat binary exposes no usable system symbols. The tool uses ELF static
  analysis to find WCDB strings in `.rodata`, follows cross-references to the key-handling
  function, and sets a GDB breakpoint there.
- **macOS:** WeChat calls Apple's `CommonCrypto` for key derivation. Because that is a public
  system symbol, the tool sets an LLDB breakpoint on `CCKeyDerivationPBKDF` and does not need to
  reverse engineer the WeChat binary.
- **Windows:** The main path is the runtime `Config.Cipher` scan described above.

HMAC verification is the safety net for all platforms. A pattern hit is not proof that the value
is correct. Only a key that passes the HMAC check counts as a successful extraction.

## Compatibility

| Platform | WeChat 4.0.x (legacy) | WeChat 4.1+ (current) |
|----------|-----------------------|-----------------------|
| Linux | Memory scan | GDB breakpoint + PBKDF2 derivation |
| macOS | Memory scan | LLDB breakpoint + PBKDF2 derivation |
| Windows | Memory scan | Runtime `Config.Cipher` read-only scan + PBKDF2 |

Upstream reports that the Linux and macOS 4.1+ paths were verified on real machines. The macOS
verification is reported as 18/18 passing.

## Configuration

The only documented configuration is the cached passphrase location:

- Path: `~/.wcdb-key-tool/wechat-passphrase.json`
- Permissions: `600`, readable only by the current user
- The same path is used on all three platforms.

No other configuration files or environment variables are documented.

## Project structure

```text
vault-unlock/
├── .gitignore
├── LICENSE
├── README.md
├── wcdb_key_tool.py           # Linux entry point (also includes the legacy scan path)
├── wcdb_key_tool_macos.py     # macOS entry point
├── wcdb_key_tool_windows.py   # Windows entry point
└── wcdb_legacy_scan.py        # Shared WeChat 4.0.x scan, HMAC check, DB collection
```

`wcdb_legacy_scan.py` provides `verify_enc_key`, `collect_db_files`, and `scan_hex_material` to
the three platform scripts.

## Security notes

- The tool is for extracting keys from **your own account on your own device**.
- The debugger attaches only for the moment of key derivation, reads a value once, and detaches.
  According to upstream, it does not modify WeChat's behavior and does not touch network protocols.
- Upstream states that the tool does not trigger account bans. This is the author's claim and is
  not independently verified here.
- The cached passphrase is sensitive. Keep the file's `600` permissions and do not share it.

## FAQ

**Will this get my account banned?**
Upstream says no, because the tool reads memory or registers only once, briefly, and does not
alter program behavior or contact WeChat servers.

**Why does Linux or macOS need `sudo`?**
GDB and LLDB need `ptrace` (on macOS, `task_for_pid`) permission to attach to another process.
On Linux, you can relax the restriction until reboot with:

```bash
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
```

**Will it still work after a WeChat update?**
- Linux: Likely, according to upstream. ELF analysis locates functions through string
  cross-references, so it should keep working as long as WeChat still uses the
  `com.Tencent.WCDB.Config.Cipher` string.
- macOS: The breakpoint targets an Apple system function, so it does not depend on WeChat's own
  version. However, after a WeChat update you may need to re-sign the app again, because the
  system can restore Hardened Runtime and cause `task_for_pid` to fail.

## Development

There is no build manifest, package file, or test suite tracked in this repository. You can
syntax-check the scripts locally:

```bash
python3 -m py_compile wcdb_key_tool.py wcdb_key_tool_macos.py wcdb_key_tool_windows.py wcdb_legacy_scan.py
```

Helper modules named in upstream documentation (such as an ELF analyzer or GDB/LLDB capture
modules) are not part of this repository's tracked files. Do not assume they exist here.

## Contributing

Contributions are welcome through the normal GitHub flow:

```bash
git clone https://github.com/rajlad39/vault-unlock.git
cd vault-unlock
git checkout -b my-change
python3 -m py_compile wcdb_key_tool.py wcdb_key_tool_macos.py wcdb_key_tool_windows.py wcdb_legacy_scan.py
git commit -am "Describe your change"
git push origin my-change
```

Then open a pull request on GitHub. Keep changes focused, and keep the scope to the
own-account, local-only design described above.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.

## Provenance and credits

This project is derived from [TANGandXUE/wcdb-key-tool](https://github.com/TANGandXUE/wcdb-key-tool).
The git history in this repository has been re-authored to this owner, so commit authorship here
does not reflect the original contributors.

The upstream README credits the following work:

- Linux GDB breakpoint approach: kkocdko (blog post referenced upstream)
- Linux ELF static analysis method: [lopleec/wxchat-export](https://github.com/lopleec/wxchat-export)
- Memory scanning foundation: [ylytdeng/wechat-decrypt](https://github.com/ylytdeng/wechat-decrypt)
- PBKDF2 derivation method, macOS and Windows ports, and full integration: [TANGandXUE](https://github.com/TANGandXUE)

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/rajlad39/vault-unlock"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="rajlad39/vault-unlock star, fork and clone history" src="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/rajlad39/vault-unlock"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="rajlad39/vault-unlock sponsor" src="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/rajlad39/vault-unlock/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
