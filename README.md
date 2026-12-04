<p align="center">
  <img src="logo.png" alt="KarPC logó" width="140">
</p>

<h1 align="center">KarPC – Számítógép adatai</h1>

<p align="center">
  Hordozható Windows program, amely egy helyen mutatja a számítógép összes adatát (hardver,
  rendszer, hálózat, biztonság, telepített programok), és teljesítménytesztet, driver- és
  programfrissítést, valamint rendszertisztítást is végez.
</p>

## Letöltés

A legfrissebb verzió: **[Releases → Latest](../../releases/latest)**

| Fájl | Mikor válaszd |
|---|---|
| `KarPC-Setup-x.y.z.exe` | Telepítő: Program Files mappa, Start menü parancsikon, eltávolítás a Beállításokban. Internet nélkül is telepíthető. |
| `KarPC.exe` | Hordozható: egyetlen fájl, nem kell telepíteni, letöltés után (akár pendrive-ról) azonnal indítható. |

A .NET futtatókörnyezet mindkettőben benne van.

## Frissítés

A KarPC indításkor magától ellenőrzi, van-e új verzió ebben a repóban. Ha van, felugró
ablakban mutatja az újdonságokat, és a **Frissítés** gombbal azonnal frissíthető (SHA-256
ellenőrzéssel): a telepített változat az új telepítőt futtatja csendes módban, a hordozható
lecseréli magát az új `KarPC.exe`-re. Kézzel a címsor verziógombjával, parancssorból a
`KarPC.exe --update` paranccsal lehet frissíteni.

## Rendszerkövetelmények

- Windows 11 vagy Windows 10, x64
- Egyes adatokhoz és műveletekhez rendszergazdai engedély kell

---

Ez a repó csak a kiadásokat tartalmazza.

MIT licenc © 2026 Karika Renátó
