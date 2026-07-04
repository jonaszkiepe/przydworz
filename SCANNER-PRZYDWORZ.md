# Skaner do kasy fiskalnej — Sklep Przydworz
## Kasa: DATECS WP-25

---

## Obecna sytuacja

Sklep posiada tylko kasę fiskalną DATECS WP-25. Każdy produkt wpisywany ręcznie przy sprzedaży. Brak skanera, brak systemu magazynowego, brak bazy produktów z kodami.

**Liczba produktów: ~200 SKU**

## Decyzja

Przy 200 produktach system POS nie jest potrzebny. Wystarczy czytnik 1D + darmowe Datecs OKE do zaprogramowania PLU w kasie. Etap 2 (POS) odłożony jako opcja na przyszłość.

---

## 1D vs 2D — jaki czytnik wybrać?

| Cecha | 1D (laserowy) | 2D (imager) |
|---|---|---|
| Czyta | Paski kreskowe (EAN-8, EAN-13) | Kody kreskowe + QR, DataMatrix |
| Typowe zastosowanie | Sklep spożywczy, detal | Logistyka, kody z telefonu, magazyn |
| Cena | Niższa (150–400 zł) | Wyższa (300–800 zł) |
| Szybkość przy kasie | Bardzo szybka | Szybka |
| Potrzebny w tym sklepie? | **TAK — wystarczy 1D** | Tylko jeśli planujesz kody QR |

**Wniosek:** Do kasy fiskalnej w sklepie detalicznym (EAN na produktach) wystarczy czytnik **1D**. Produkty w sklepach mają kody EAN-13 — czytnik 1D obsługuje je w 100%.

---

## Rekomendowany sprzęt do DATECS WP-25

### Czytnik: ZEBEX Z-3100
- Interfejs: **RS232** (podłącza się bezpośrednio do portu skanera w WP-25)
- Zasilany z kasy (5V z portu) — **bez dodatkowego zasilacza**
- Cena: ~150–250 zł
- Gdzie kupić: [datecs-polska.pl](https://www.datecs-polska.pl/oferta/czytniki-kodow-kreskowych/reczne-diodowe/22-zebex-3100) | [kasy-shop.pl](https://kasy-shop.pl/datecs-wp-25-i-skaner-zebex,3,206,226)

---

## Jak działa skaner podłączony do kasy fiskalnej (bez dodatkowego systemu)

### Co trzeba zrobić raz (konfiguracja):
1. Podłączyć skaner do portu RS232 kasy WP-25
2. W kasie zaprogramować bazę PLU (produkty) — każdy produkt ma: nazwę, cenę, stawkę VAT, kod EAN
3. Przypisać kod EAN do każdego produktu w bazie PLU

### Jak wygląda sprzedaż po skonfigurowaniu:
1. Kasjer skanuje produkt → kasa sama wyszukuje produkt po EAN
2. Kasa wyświetla nazwę i cenę — bez ręcznego wpisywania
3. Kasjer potwierdza → kasa drukuje paragon

### Ograniczenia kasy bez systemu:
- Baza PLU w WP-25 mieści **~3000–5000 produktów** (zależnie od wersji)
- Programowanie PLU odbywa się **ręcznie na kasie** lub przez PC z dedykowanym oprogramowaniem (np. Datecs OKE)
- Brak podglądu stanów magazynowych
- Brak raportów sprzedaży per produkt w wygodnej formie
- Brak obsługi zamówień/dostaw

---

## Co daje dodatkowy system (oprogramowanie POS/magazynowe)?

System to osobne oprogramowanie na PC/tablet połączone z kasą fiskalną. Kasa fiskalna nadal drukuje paragony fiskalnie, ale system zarządza całą resztą.

### Przykłady systemów dla małego sklepu w Polsce:
| System | Model płatności | Dokładna cena (2026) |
|---|---|---|
| **PC-POS 7** | Licencja jednorazowa | **950 zł netto / 1168 zł brutto** |
| **Subiekt nexo PRO** | Licencja jednorazowa | **~280–450 zł** (1 stanowisko, zależy od sprzedawcy) |
| **POS-UP** | Abonament lub licencja | ~50–150 zł/mies. |
| **Wapro Mag** | Licencja | ~800–2000 zł |

> Subiekt nexo to system handlowo-magazynowy (szerszy niż sam POS). PC-POS 7 to typowy program kasowy — prostszy, tańszy, wystarczy do większości małych sklepów.

### Co konkretnie zyskujesz z systemem:

**Zarządzanie produktami:**
- Centralna baza produktów z cenami, EAN, kategoriami
- Masowy import produktów z pliku CSV/Excel
- Automatyczna synchronizacja z kasą fiskalną

**Magazyn:**
- Stany magazynowe w czasie rzeczywistym
- Przyjęcie towaru (PZ) — skanujesz dostawę, system aktualizuje stany
- Alerty o niskich stanach
- Inwentaryzacja ze skanerem

**Sprzedaż:**
- Raport dzienny/miesięczny per produkt
- Które produkty się sprzedają, które nie
- Historia transakcji

**Ceny i promocje:**
- Zmiany cen hurtowo dla wielu produktów naraz
- Rabaty, promocje, grupy cenowe

---

## Plan wdrożenia krok po kroku

### Etap 1 — Sam skaner przy kasie (najtaniej, od razu)
**Koszt: ~150–250 zł**
1. Kup ZEBEX Z-3100 (RS232)
2. Podłącz do portu skanera w WP-25
3. Zaprogramuj produkty w kasie (PLU) — ręcznie lub przez serwisanta
4. Efekt: kasjer skanuje zamiast wpisywać ręcznie

### Etap 2 — Dodanie systemu POS (pełna kontrola)
**Koszt dodatkowy: ~500–2000 zł (licencja) + PC/tablet**
1. Wybierz system (np. PC-POS 7, Subiekt nexo)
2. Połącz z kasą WP-25 przez USB/RS232
3. Zaimportuj produkty do systemu
4. System zarządza magazynem, kasa drukuje paragony

---

## Podsumowanie kosztów

| Element | Koszt |
|---|---|
| Czytnik ZEBEX Z-3100 (RS232) | ~150–250 zł |
| Oprogramowanie do programowania kasy (opcja) | ~0 zł (Datecs OKE — darmowe od producenta) |
| System POS (opcja, etap 2) | ~500–2000 zł jednorazowo lub ~50–150 zł/mies. |
| PC/tablet do systemu (opcja) | ~800–2000 zł (jeśli brak) |

**Minimalny koszt wdrożenia skanera: ~150–250 zł**

---

## Źródła

- [kasy-shop.pl — DATECS WP-25 i skaner ZEBEX](https://kasy-shop.pl/datecs-wp-25-i-skaner-zebex,3,206,226)
- [datecs-polska.pl — czytniki kodów](https://www.datecs-polska.pl/oferta/czytniki-kodow-kreskowych/reczne)
- [datecs-polska.pl — instrukcja WP-25](https://www.datecs-polska.pl/files/dla_klienta/instrukcje/kasy/WP-25/SIO%20WP-25%20V%201.2.0.pdf)
- [hprt.com — 1D vs 2D skanery](https://pl.hprt.com/blog/1D-vs-2D-Barcode-Scanners-How-to-Choose.html)
- [prokas.com.pl — PC-POS 7](https://www.prokas.com.pl/pc-pos-7-program-kasowy.html)
- [centrumkas.pl — POS-UP](https://www.centrumkas.pl/produkt/system-sprzedazy-pos-up/)
