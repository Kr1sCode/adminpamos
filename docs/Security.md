# Bezpieczeństwo

## Zgłaszanie podatności
Podatności zgłaszaj prywatnie przez **GitHub Security Advisories** tego repozytorium
(zakładka *Security → Report a vulnerability*). Nie publikuj szczegółów w zgłoszeniach publicznych.

## Model bezpieczeństwa appliance (skrót)
- podpisany rozruch (Secure Boot, jedno podpisane UKI), `/usr` tylko do odczytu z dm-verity i podpisem;
- dane (konfiguracja, sejf haseł, audyt, nagrania) na LUKS2 odblokowywanym przez TPM 2.0;
- brak powłoki i logowania hasłem; menu konsoli z walidacją każdej zmiany;
- zapora: tylko porty bastionu; SSH systemu tylko awaryjnie, czasowo, dla jednego adresu i klucza;
- aktualizacje wyłącznie podpisane kluczem wydań, A/B z automatycznym wycofaniem;
- każde wydanie przechodzi automatyczny test systemowy (instalacja, Secure Boot, TPM, powierzchnia
  ataku, odrzucanie zmodyfikowanych i obco podpisanych aktualizacji, utrata zasilania, aktualizacja,
  wycofanie, reset fabryczny).
