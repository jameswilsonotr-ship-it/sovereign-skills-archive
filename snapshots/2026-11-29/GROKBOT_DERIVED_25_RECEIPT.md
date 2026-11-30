# Grok Bot derived skills receipt — 2026-11-30 (t6774u)

**Recorded:** 2026-11-30 12:04:29 AM ET (America/New_York)

Twenty-five Awesome-Gemini derived skills were added to the private skills vault.

- What was added: 25 derived skills (one `SKILL.md` each) plus pack sidecars `MANIFEST_SHA256.txt` and `DEDUPE_REPORT.md`. No skill file contents are stored in this public archive receipt.
- Destination: private skills vault (visibility remained private; no sharing or collaborator changes).
- Vault pull request: https://github.com/jameswilsonotr-ship-it/sovereign-skills-vault-private/pull/3
- Vault merge commit: `7f3f7cb1cdb51a2a90da2254aea92607d7d9589c`
- Vault merge time: 2026-11-30 12:04:29 AM ET (America/New_York)
- Authority: Bunny t6774u via Olette (confirmed): private vault only; this public archive receives receipt lines only.

## Source and verification

- Willow drop path on the fleet computer: `/workspace/skills_doc_20261129/derived/` (25 skill directories, each with `SKILL.md`).
- `skills-lock.json` Drive id `1RK-7MxDzZNwljy1Z5FS6S_ON16AFhiLL`, sha256 `a77664ca4f95174fc0358f9fcf1495bee3064132e6f4a41e82258b7bc79013ff` (matched the local lock byte-for-byte). All 25 lock names match the drop. The lock does not list per-file hashes.
- Source tar Drive id `1uqKZTx3p_p6YBQqd0NLKTwW9ViX7woJ6`. Local tar sha256 `e050feff35e91def59437efa887e865baa338fb225aa8211fb38392084a5af3b`, size 27380 (matches the Drive file size). All 25 skill file hashes match the tar.
- `MANIFEST_SHA256.txt` self-sha256 `100a91e2356136c131d9cddce9227df900a29cb10780d91bcf01615fe21664e8` — matched the expected digest.
- `sha256sum -c MANIFEST_SHA256.txt`: 25/25 OK in `derived/`; 25/25 OK again in the vault clone after copy.
- `DEDUPE_REPORT.md` sha256 `e405962e593e4fc935ae5aa274f07c1bedb46f5ac6f583f16b0a34fe4a7e6347`.
- Secret grep: no live token/key values. One documentation false positive on `obsidian-surgical-vault-mcp/SKILL.md` (`api_key=` matching the slot name `OBSIDIAN_API_KEY` in a CLI example with a placeholder). File not excluded. Sidecar files: 0 hits.

## Skills (name and sha256 only)

| skill | sha256 of SKILL.md |
|---|---|
| agentic-awesome-skills-catalog | `8ef33225f7f7a71051c1f018f16d35491d7fb97cf71bb94284fed7b329faf220` |
| asitis-steering-skill-linter | `8ea4a41e08126abe4865d468709367595864d45f97c1589713dcad7a5582066b` |
| bernstein-policy-governor | `ba6366feefd65125c2639ac927f10734dc49844fa8cfc243f5ce101b6a862fd0` |
| bulkhead-multi-agent-guard | `a3528b1e67f004f81ab597c7b84f7777b696cdbde38af3e9f64ff654976e4076` |
| chisle-token-mcp-compressor | `6fa48182406b91d4b97c48caf685a3a23c2e351f1f20de0dd134bc8387ac5093` |
| cloudflare-agents-sdk-workers | `d9a66d0a83bb25ef40bda34088d4f23f1dd8beb40c302c9f0fcfabcb4a1709c7` |
| cloudflare-api-codemode-mcp | `aad20a9d28d903692cbd7b2ccbc864905fd40a5ced784a71aedd471ffb52084a` |
| cloudflare-product-remote-mcp | `2bc31ee771ad9c312f49e7c7288076b5c9aefea1b9179a826cf75b42d28bd5f7` |
| dex-pii-firewalled-analytics | `3c8aacf1e25ed50da9422fdb4d4f60bbc283b9f57d4c34e61016ee38ff9fe050` |
| dsh-skills-anywhere-router | `9168a61bb0cc1b66fd68ce537844e8ef909056a574a3bcc2dfa1c8839ec88787` |
| duckdb-motherduck-lake-mcp | `8536ec1831fce79db13c3541a5d28b2ec64c98d44dc28bd9beafeab597d3975d` |
| google-official-agent-skills | `2be594ad66e040761198d157bbff595c49974cafd6e0e3c6ff94bc0fc5f10b1a` |
| grokbot-dev-directory-mcp | `3fc5ec97f7c56e06a27852e8d2df1e49744add0d4bd286be1d66e86b07db033c` |
| hyperframes-html-to-mp4 | `ce07822677724bc20f145bc8a7722b590c8621882c20dee84f4464dcad2d8240` |
| jupyter-gpu-sandbox-mcp | `d6c6ccf5b951066d81861c5f4b4ad2d0e3b801e272229ba9439a5dc99f9381b5` |
| last30days-live-signal-recon | `c988a59938bb96634d60e11acdf1bd8a9d1e93073edaf46a538077d74c8b55b2` |
| magents-cross-agent-bus | `f7ae90e56ea5b38df34494157cadea5bf67d044c030f36c6523c3dc39a2a9d30` |
| mcpvault-daemonless-obsidian | `ad8d69d3d676ece0fc89f7c696097c47685dee07989071f7e1808c2076df7391` |
| obsidian-surgical-vault-mcp | `07f4763cb45d911bf18717d23743e990c3f0ffec95eee5ab7dc4473e41076367` |
| ponder-coverage-deliberation | `1ba54fe0d2f8feb89b19875b0b9b005dc9212600c6791b32e3f2119b6af85899` |
| recall-wikilink-memory-mcp | `9e91941ecdace179318526c546b38d1b45d0de6b0480bfa7c33b86b76b9226c7` |
| sqlite-sidecar-mcp | `3446e219cb3378fbb321c13a46e713bd92b94357936dda9ce48f043ab3fc2bb1` |
| superpowers-tdd-spec-workflow | `2caecf282d89f4e98e5a41e2d8a5fca22250ccc1a9dad356d898270443c4db84` |
| vercel-open-skills-cli | `9b7bd443b9153367f973ad90ee32aad8b5a10ef39749fd5bac5a5265f5178d16` |
| vicem-context-baton-diet | `d479653770e70f7009fd6a5c9cfe8882175b11b7ed3eb1368ec7af3e7adf2e61` |

## Note on prior public-archive skill trees

Vesper previously merged skill contents under `snapshots/2026-11-29/awesome-gemini-derived-skills/` in archive pull requests #430 and #431 (merge commits `ca083dc298c92af68bcee1b1c97f1c232b370c88` at 2026-11-29 11:54:55 PM ET and `528b33ecfdd89afd493b5ae0f31fbac438ebcdfa` at 2026-11-29 11:56:57 PM ET, America/New_York). This receipt PR does not touch, revert, or delete those files.
