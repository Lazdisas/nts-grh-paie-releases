# NTS GRH-Paie — Official Signed Releases Channel

القناة الرسمية للتحديثات الموقّعة رقمياً لنظام **NTS GRH-Paie** (تسيير الموارد البشرية والأجور للقطاع العمومي الجزائري).  
Canal officiel des mises à jour signées numériquement pour **NTS GRH-Paie** (Gestion des Ressources Humaines & Paie — Secteur Public Algérien).

---

## Security & Verification / الأمن والتحقق التشفيري

- **No source code** is hosted in this repository; it distributes only official release packages (`.ntsupdate`) and signed manifests (`latest-manifest.json`).
- Every update package and manifest is cryptographically signed with **Ed25519** and verified with **SHA-256** before staging or installation.
- Workstations on institutional LANs automatically synchronize their desktop client directly from the local central server without requiring internet access.

---

## Official OTA Manifest Endpoint

```text
https://github.com/Lazdisas/nts-grh-paie-releases/releases/latest/download/latest-manifest.json
```

© Numidia Technology Services (NTS) — All Rights Reserved.
