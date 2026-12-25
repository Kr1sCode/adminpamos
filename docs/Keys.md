# Klucze wydań / Release keys

Każde wydanie jest podpisane dwoma kluczami. Porównaj odciski **zanim** zaufasz pobranym plikom.

| Klucz | Do czego | Odcisk |
|---|---|---|
| `updates.pub.gpg` (Ed25519, do 2031-12-16) | podpis `SHA256SUMS` wydań i paczek aktualizacji; wbudowany w system — appliance instaluje tylko aktualizacje nim podpisane | `9946 77F8 71E9 DAF9 CA22  CBC9 0026 7EC8 3D29 8475` |
| `secureboot.crt` (RSA-3072, do 2036-12-14) | podpis jądra/UKI (Secure Boot), podpis dm-verity `/usr` | SHA-256 `E5:97:AD:D5:42:E6:EA:61:78:7F:50:FE:DA:89:22:8F:B4:40:76:90:6F:E6:54:FD:CD:76:E0:7E:F7:09:36:CB`<br>SHA-1 `44:BB:52:E8:87:11:0D:4D:DB:2F:E4:03:B8:1B:F1:4F:83:72:53:03` (MokManager → View key w Hyper-V) |

```sh
gpg --show-keys --fingerprint updates.pub.gpg
openssl x509 -in secureboot.crt -noout -fingerprint -sha256
```

Klucze AdminPAMOS są wyłącznie dla tego produktu (nie są współdzielone z innymi).
Klucze prywatne przechowywane są offline; podpisywanie odbywa się w izolowanym procesie wydania.
