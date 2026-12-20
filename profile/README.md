## [onitok.com](https://onitok.com) — Lokalna infrastruktura Zero-Trust dla autonomicznych agentów AI

**Onitok** dostarcza spakowaną, audytowalną infrastrukturę tożsamości, sekretów i autoryzacji MCP dla jednej lub wielu organizacji — wpinaną za istniejący router firmy bez otwierania portów i bez wysyłania haseł do chmury.

### Mapa repozytoriów (`project-ssot`)

| Repozytorium | Odpowiedzialność (SSOT) | Zaadoptowane standardy (`wellmanifest/*`) |
| --- | --- | --- |
| [onitok-com/onitok-com](https://github.com/onitok-com/onitok-com) | Publiczna witryna ofertowa ([onitok.com](https://onitok.com)), strony prawne `/legal/*`, publikacja Plesk oraz katalog komercyjny | `legal-lifecycle`, `product-lifecycle`, `saas-lifecycle`, `project-ssot`, `new-project` |
| [onitok-com/user](https://github.com/onitok-com/user) | Panel klienta ([user.onitok.com](https://user.onitok.com)) — logowanie PersonAuth, synchronizacja oferty na żywo, VAT B2B, zamówienia i poświadczenia `onitok.entitlement/v1` | `saas-lifecycle`, `auth-lifecycle`, `project-ssot`, `new-project`, `docs`, `logs` |
| [onitok-com/pay](https://github.com/onitok-com/pay) | Niezależny portal płatności ([pay.onitok.com](https://pay.onitok.com)) — protokół HMAC, B2B Proforma, tryb Sandbox oraz adaptery Stripe / Przelewy24 / PayU / Tpay | `saas-lifecycle`, `project-ssot`, `new-project`, `docs`, `logs` |
| [onitok-com/local-box](https://github.com/onitok-com/local-box) | Czysty produkcyjny stos On-Premise (`compose.yml`: Caddy, PersonAuth, Lockerless, SubAuth) | `auth-lifecycle`, `authority-lifecycle`, `data-plane`, `data-gateway`, `project-ssot`, `new-project`, `poa` |
| [onitok-com/net-twin](https://github.com/onitok-com/net-twin) | Cyfrowy Bliźniak Sieci Firmowej (CoreDNS dual-stack, Mailpit, overlay `compose.twin.yml`, testy E2E `443` & `8443`) | `poa`, `project-ssot`, `new-project` |
| [onitok-com/cli](https://github.com/onitok-com/cli) | Bezależnościowy operator CLI (`onitok init`, `doctor`, `tenant`, `cert export`, `line`) | `data-gateway`, `poa`, `secrets`, `project-ssot`, `new-project` |
| [onitok-com/docs](https://github.com/onitok-com/docs) | Dokumentacja operatora i działu IT ([docs.onitok.com](https://docs.onitok.com/)) — DNS, TLS/CA, porty, CLI | `docs`, `plesk`, `project-ssot`, `new-project` |
| [onitok-com/.github](https://github.com/onitok-com/.github) | Profil organizacji i kanoniczna mapa SSOT ekosystemu | `project-ssot`, `new-project` |

### Komponenty bazowe ekosystemu (ADOPT, bez duplikacji)
- **Tożsamość (AuthN):** [personauth](https://github.com/personauth) (`wellmanifest/auth-lifecycle` — `otp-email`, OIDC + PKCE, RFC 8628, `tenant`)
- **Kustodia sekretów i dzierżaw (AuthZ):** [lockerless](https://github.com/lockerless) + [personauth/subauth](https://github.com/personauth/subauth) (`wellmanifest/authority-lifecycle` — `scope://`, leases)
- **Warstwa danych i bramy:** `wellmanifest/data-plane` (`sqlite-embedded-es-v1` / `low-ram-v1`) + `wellmanifest/data-gateway` (`data-plane.line/v1`)
- **Platforma autonomicznych botów:** [subactor.com](https://subactor.com)
