# Mobile Security Projects — Digital Learning Hub (DLH) Luxembourg

Android application security projects from the **Cybersecurity program at Digital Learning Hub, Belval (Luxembourg)**, completed in **October 2026** by **Lucas Hillesheim**.

- Main repository with all other projects: [dlh-cyber_security](https://github.com/lucas-hillesheim-dlh/dlh-cyber_security)
- Related: [dlh-reverse_engineering](https://github.com/lucas-hillesheim-dlh/dlh-reverse_engineering)

> All applications were analysed in lab environments provided by the school.

---

## Highlights

- **Native library reversing:** decompiled an APK with jadx, found a secret loaded from `libnative-lib.so`, disassembled the library in Ghidra and rebuilt its decoding routine (a Fibonacci-based offset cipher) in Python to recover the hidden value.
- **Breaking custom encryption:** reconstructed an app's XOR decryption, whose key is the 150th Fibonacci number. The app computed it with deliberately slow recursion, so I calculated the key directly instead and decrypted the secret with CyberChef and Python.
- **Reversing an obfuscated routine:** ported a multi-step decoding routine (XOR, bit rotation, modular arithmetic) from decompiled code to Python.

Each solution is documented step by step in the `*-report.md` files.

## Projects

| Project | Folder |
|---|---|
| Static Analysis in Mobile Security | [static_analysis_in_mobile_security](static_analysis_in_mobile_security/) |
| Dynamic Analysis in Mobile Security | [dynamic_analysis_in_mobile_security](dynamic_analysis_in_mobile_security/) |

## Tools & techniques used

jadx, apktool, Ghidra, adb, MobSF, CyberChef, Python — APK decompilation, native (JNI) library analysis, deobfuscation, cryptographic routine reconstruction.

## Contact

**Lucas Hillesheim** · lucashillesheim@proton.me
