# Lélekóra – firmware-kiadások

Ebben a tárban a **Lélekóra** asztali óra (ESP32-C3) lefordított firmware-kiadásai vannak. Forráskód nincs benne.

Az órák naponta egyszer, éjjel maguktól megnézik a legutóbbi kiadást (**Releases**), és ha újabb verziót
találnak, letöltik és telepítik. Minden kiadásban két fájl van:

- `lelekora-X.Y.Z.bin` – a firmware;
- `lelekora-manifest.json` – a leíró: verzió, letöltési cím, méret és SHA-256 ellenőrzőösszeg.

Az óra csak ebből a tárból fogad el frissítést. A letöltés HTTPS-en, tanúsítvány-ellenőrzéssel történik, és az
óra a fájl méretét és ellenőrzőösszegét is összeveti a leíróval. Ha egy új verzió nem indul el rendesen, az óra
magától visszaáll az előzőre.

A frissítés a készülék beállítóoldalán (http://lelekora.local) kikapcsolható, és ott kézzel is elindítható.
