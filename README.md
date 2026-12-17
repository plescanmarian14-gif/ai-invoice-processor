# AI Invoice Processor (Gmail → Drive → Gemini AI → Google Sheets)

Sistem automatizat care preia facturile PDF primite pe e-mail, le arhivează în Google Drive, extrage datele fiscale folosind **Google Gemini AI (OCR & JSON parsing)** și completează automat un tabel de evidență în Google Sheets.

## Cum funcționează fluxul
1. **Gmail Trigger:** Detectează automat e-mailurile noi care conțin atașamente PDF.
2. **Google Drive:** Salvează fișierul PDF într-un folder dedicat și generează link-ul direct de vizualizare.
3. **Google Gemini AI:** Citește factura și extrage datele într-un format JSON structurat (Furnizor, CUI, Număr factură, Dată, Bază impozabilă, TVA, Total).
4. **JSON Parser:** Transformă răspunsul AI în câmpuri individuale.
5. **Google Sheets:** Adaugă un rând nou în tabel cu toate datele extrase și link-ul către PDF-ul original.

## Tehnologii folosite
- Make.com (orchestrare flux & blueprint)
- Google Gemini API (AI OCR / structured output)
- Google Workspace APIs (Gmail, Drive, Sheets)

## Cum se instalează
1. Creează un scenariu nou în Make.com.
2. Mergi la meniul `⋮` (dreapta-sus) → **Import Blueprint** și încarcă `blueprint.json`.
3. Conectează contul tău de Gmail, Google Drive și Google Sheets.
4. Înlocuiește `YOUR_GEMINI_API_KEY` în modulul Gemini AI cu cheia ta gratuită din Google AI Studio.
