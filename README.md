# EU CRA (2024/2847) — BSI TR-03183-2 SHA-512 SBOM, DWARF VEX & Annex VII Reference Samples

Open reference artifacts, checklists, and empirical embedded compiler benchmarks maintained by [KernID](https://kernid.com) for hardware and embedded firmware OEMs preparing for:

- **ENISA Article 14 vulnerability & incident reporting** (legally active since September 11, 2026)
- **EU Machinery Regulation (EU) 2023/1230** (§1.1.9 & §1.2.1 — January 20, 2027)
- **Full EU Cyber Resilience Act (Regulation (EU) 2024/2847)** CE marking (December 11, 2027)

---

## Included Reference Samples

| File | Standard / Purpose |
| --- | --- |
| [`samples/cyclonedx-1.6-bsi-sha512.json`](samples/cyclonedx-1.6-bsi-sha512.json) | Valid **BSI TR-03183-2 v2.1.0** CycloneDX 1.6 SBOM with 128-hex SHA-512 hashes, creators, SPDX licences, dependency graph, and `bsi:component:*` enum properties |
| [`samples/vex-dwarf-not-affected.json`](samples/vex-dwarf-not-affected.json) | Fail-closed **DWARF/.map reachability VEX** sample demonstrating linker GC evidence with explicit engineer sign-off metadata |
| [`samples/annex-vii-structure.txt`](samples/annex-vii-structure.txt) | **CRA Annex VII** technical documentation folder layout showing how the software compliance dossier merges into an existing LVD/EMC/RED/Machinery CE file |

---

## Free Zero-Upload Browser-Local Engineering Tools

All three tools execute **100% locally inside your browser** (zero server upload, zero telemetry):

- **[SBOM Validator (BSI TR-03183-2 v2.1.0 & NTIA)](https://kernid.com/en/sbom-validator/)** — Audits CycloneDX 1.6+ and SPDX 3.0.1+ JSON against all 12 BSI TR-03183-2 v2.1.0 rules (SHA-512, creators, SPDX licences, `bsi:component:*`, dependency graph) and NTIA Minimum Elements.
- **[ENISA Article 14(7) Coordinator CSIRT & Deadline Calculator](https://kernid.com/en/tools/enisa-article-14-calculator/)** — Resolves the non-EU manufacturer highest-volume CSIRT cascade, computes exact 24h / 72h / 14d–1m CET/TRT deadlines, and exports `.ics` alarms + ENISA SRP JSON drafts.
- **[EU CRA & Hardware Readiness Report (25-Control Annex VII Checklist)](https://kernid.com/en/tools/cra-readiness-report/)** — Class assessment (Default / Class I / Class II / Critical under (EU) 2025/2392), 2027 compliance timeline, and printable A4 PDF/JSON output.

---

## Empirical Benchmark: 16 Compiled ARMv7-M ELF/DWARF Compiler Traps

Why naive `.symtab`-only binary scanners produce dangerous **false negatives** on embedded C/C++ builds (tested on `arm-none-eabi-gcc` ARMv7-M `ET_EXEC` fixtures for Mbed TLS 3.6.1 / `CVE-2024-45158` & `CVE-2025-27809`):

| Trap / Compiler Flag | Naive `.symtab`/`.text` Scanner | Fail-Closed DWARF/.map VEX |
| --- | --- | --- |
| `-Os -g` aggressively inlined routine | **FALSE NEGATIVE (missed)** | `REACHABLE` via `DW_TAG_inlined_subroutine` |
| C++ class inline method | **FALSE NEGATIVE (missed)** | `REACHABLE` via `DW_TAG_class_type` |
| Assembly `STT_NOTYPE` function | **FALSE NEGATIVE (`STT_FUNC` misses)** | `REACHABLE` via `SHF_EXECINSTR` |
| `.ramfunc` SRAM routine (`0x20000000`) | **FALSE NEGATIVE (`.text`-only misses)** | `REACHABLE` across all executable ranges |
| `-flto`, `-g0`, `-g1`, partial `-g`, split-DWARF without `.dwo`, renamed `-g0` archive | Unsafe auto-dismissal | Fail-closed `UNKNOWN` (`in_triage`) |
| `-Os -g --gc-sections` unused + consistent `.map` | Unverified auto-dismissal | `CANDIDATE_NOT_AFFECTED` (requires named TOTP 2FA engineer sign-off) |

Full 16-case methodology and breakdown:
- **[Static SBOM vs. Fail-Closed DWARF/.map Reachability VEX: 16 ARMv7-M Benchmarks](https://kernid.com/en/blog/embedded-firmware-static-sbom-vs-dwarf-reachability-vex-benchmark/)**
- **[EU CRA & Embedded SBOM/VEX Compliance Platforms Compared (2027)](https://kernid.com/en/blog/eu-cra-embedded-sbom-vex-compliance-platforms-comparison/)**

---

## License

Sample schemas and documentation in this repository are released under the [MIT License](LICENSE).
