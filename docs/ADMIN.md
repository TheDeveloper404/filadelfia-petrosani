# Ghid de administrare — filadelfia-petrosani.ro

## Accesarea panoului de administrare

Mergi la `https://filadelfia-petrosani.ro/admin` și introdu codul PIN.

> Codul PIN se setează în variabila `ADMIN_PIN` din `.env` pe server (VPS) și nu este stocat în cod.

---

## Evenimente

### Adaugă un eveniment
1. În panoul Admin, secțiunea **Evenimente**, apasă **Adaugă**
2. Completează:
   - **Titlu** — obligatoriu, numele evenimentului (ex. „Conferință de tineret")
   - **Data de început** — obligatoriu, ziua / luna / anul
   - **Data de sfârșit** — opțional, pentru evenimente multi-zi
   - **Ora** — opțional (ex. „18:00")
   - **Locație** — opțional (ex. „Sala principală")
   - **Descriere** — obligatoriu, pe scurt
   - **Transmis live pe YouTube** — bifat dacă evenimentul se transmite live
3. Apasă **Salvează evenimentul**

### Șterge un eveniment
- Apasă iconița de ștergere (🗑) de lângă eveniment
- Confirmă în dialogul apărut
- Ai la dispoziție **5 secunde** să anulezi ștergerea din banner-ul care apare

### Evenimentele pe site
- Apar în secțiunea **Evenimente** de pe pagina principală
- Se afișează doar evenimentele viitoare, ordonate cronologic
- Se pot scrola dacă sunt mai multe

---

## Program săptămânal

Programul serviciilor (duminică dimineață, duminică seara, joi) se gestionează din panoul Admin, secțiunea **Program**.

Fiecare serviciu are:
- **Titlu** — numele serviciului
- **Zi** — ziua săptămânii (pentru un serviciu care se repetă săptămânal)
- **Dată specifică** — opțional, pentru un serviciu care are loc o singură dată; înlocuiește alegerea zilei
- **Ora început** (obligatoriu) / **Ora sfârșit** (opțional)
- **Transmis live pe YouTube** — bifat dacă se transmite live

Ștergerea unui serviciu funcționează la fel ca la evenimente (confirmare + 5 secunde pentru anulare).

> Modificările se salvează automat pe server (baza de date SQLite a site-ului) și apar pe site imediat.

---

## Live

Site-ul întreabă YouTube (prin serverul de pe VPS, `/api/live-status`) dacă pe canalul bisericii rulează acum o transmisie live. Dacă da, afișează player-ul cu transmisia respectivă. Nu depinde de ora din program: o transmisie pornită mai devreme sau mai târziu este detectată la fel.

Dacă live-ul nu apare, verifică în secțiunea **Status servicii** că „Server API (VPS)" funcționează, apoi că transmisia este pornită și publică pe YouTube.

---

## Mod mentenanță

Afișează o pagină completă de mentenanță în locul site-ului. Adminul are acces în continuare la `/admin`.
1. Pornește comutatorul din secțiunea **Mod mentenanță**
2. Scrie mesajul afișat vizitatorilor și apasă **Salvează**
3. Oprește comutatorul ca site-ul să revină la normal

---

## Banner anunț

Un banner discret în partea de sus a site-ului — live căzut, anunț urgent, informație temporară.
1. Pornește comutatorul din secțiunea **Banner anunț**
2. Scrie mesajul și apasă **Salvează**
3. Oprește comutatorul când anunțul nu mai e valabil

---

## Status servicii

Secțiunea **Status servicii** arată dacă merg cele două componente de pe VPS:
- **Bază de date (VPS)** — stochează evenimentele și programul
- **Server API (VPS)** — detectarea live YouTube, formularul de contact, login-ul de admin

Verde = funcționează, roșu = nu răspunde. Dacă una e roșie, anunță persoana tehnică.

---

## Versetul zilei

Versetele se rotesc automat din fișierul `src/data/verses.json`. Nu necesită intervenție manuală — se schimbă zilnic în funcție de data curentă.

Pentru a adăuga sau modifica versete, editează fișierul JSON (necesită acces tehnic).

---

## Planul de citire

Planul anual de citire biblică este definit în `src/data/reading-plan.json`. Se avansează automat zilnic.

Pentru a schimba planul, înlocuiește fișierul JSON cu noul plan (necesită acces tehnic).

---

## Întrebări frecvente

**Site-ul nu arată evenimentele noi imediat.**
La deschidere, site-ul arată întâi copia salvată în browser, apoi o înlocuiește cu datele de pe server după ce acestea se încarcă. Dacă evenimentul tot nu apare, fă un refresh (`Cmd+Shift+R` pe Mac, `Ctrl+Shift+R` pe Windows) și verifică în **Status servicii** că baza de date funcționează.

**Playerul Live nu pornește automat.**
Intenționat — userul trebuie să apese Play pentru a evita problemele cu sunetul pe mobile.

**Meniul burger nu se închide.**
Apasă în afara meniului sau apasă butonul X. Pe mobil, tap în afara meniului îl închide automat.
