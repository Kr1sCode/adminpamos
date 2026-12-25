# AdminPAMOS

**AdminPAMOS** to appliance bastionu dostępu uprzywilejowanego **AdminPAM**: zamknięty system
(Debian 13) dla Proxmox VE i Hyper-V z niezmienialnym `/usr` (dm-verity), podpisanym rozruchem (Secure Boot), danymi
szyfrowanymi przez TPM 2.0, aktualizacjami A/B z automatycznym wycofaniem i menu konsoli zamiast
powłoki.

AdminPAM: bastion SSH i RDP z MFA (TOTP, klucze FIDO2 w portalu), integracją z Active Directory i Microsoft Entra ID,
dostępem na wniosek z zasadą czterech oczu, wstrzykiwaniem i rotacją haseł, nagrywaniem sesji,
łańcuchem audytu odpornym na manipulację i eksportem do SIEM.

To repozytorium zawiera wyłącznie **wydania** (instalator ISO dla Proxmox VE i Hyper-V, paczki aktualizacji)
i **dokumentację**. Kod źródłowy jest prywatny.

## Pobranie i weryfikacja
1. Pobierz z [Releases](../../releases) plik `.iso` oraz `SHA256SUMS`,
   `SHA256SUMS.gpg` i `updates.pub.gpg`.
2. Sprawdź odcisk klucza z [docs/Keys.md](docs/Keys.md), potem:
   ```sh
   gpg --import updates.pub.gpg
   gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
   ```

## Dokumentacja
- [Wiki — pomoc dla administratora](../../wiki)
- [Instalacja i pierwszy start](docs/Instalacja.md)
- [Klucze i weryfikacja](docs/Keys.md)
- [Bezpieczeństwo i zgłaszanie podatności](docs/Security.md)
- [Licencja](docs/License.md), [ParticleOS (LGPL-2.1+)](docs/License-ParticleOS.md)

---
*English:* AdminPAMOS is the appliance of the AdminPAM privileged-access bastion (SSH/RDP, MFA,
Active Directory, just-in-time access, password rotation, session recording, tamper-evident audit,
SIEM export). This repository holds only releases and documentation; verify downloads with the
keys listed in [docs/Keys.md](docs/Keys.md).
