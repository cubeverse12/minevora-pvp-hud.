# MINEVORA PvP HUD 2.0.15 — Fabric 1.21.1

Oficjalny kod źródłowy moda PvP HUD dla launchera MINEVORA.

- Minecraft Java: **1.21.1** (nie obsługuje Vanilla ani 1.21.7 / 1.21.11).
- Loader: **Fabric** (minimum 0.16.10).
- Fabric API: wymagane.
- Java: **21+**.
- Sterowanie: prawy Shift / P — menu, H — widoczność HUD.

## GitHub Releases

Proces [Build and publish MINEVORA PvP HUD](.github/workflows/build-mod.yml) buduje JAR z tego repozytorium
i publikuje niezmienne wydanie pod tagiem `v2.0.15-fabric-1.21.1`.
Wydanie powinno zawierać dokładnie:
`MINEVORA-PVP-HUD-2.0.15-FABRIC-1.21.1.jar`
oraz jego `.jar.sha256`.

Launcher RC32 HF34 ma zintegrowane pobieranie z oficjalnego GitHub Releases, weryfikację SHA-256,
sprawdzenie manifestu `fabric.mod.json`, przycisk **POBIERZ Z GITHUBA** i **POBIERZ PONOWNIE**.

Przycisk instalacji jest aktywny wyłącznie dla wybranej paczki Minecraft Java **Fabric 1.21.1**.
Nie wykonuje samowolnej aktualizacji innej wersji moda ani nie modyfikuje światów użytkownika.

Jeżeli GitHub Release jeszcze nie istnieje lub build zakończył się błędem, launcher zgłosi jasny błąd,
zamiast pobierać niezweryfikowany JAR lub zgłaszać fałszywe „gotowe”.

## Kompilacja lokalna

JDK 21, Gradle 8.12, `gradle clean build`.
