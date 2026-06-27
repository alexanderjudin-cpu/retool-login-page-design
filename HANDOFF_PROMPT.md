# HD Direkt – Login oldal · Átadó prompt (ChatGPT-hez)

> Másold be ezt a ChatGPT-nek, és csatold a teljes projekt zip-et (vagy legalább a
> `HD Direkt Login.dc.html` fájlt). A cél: a meglévő, kész login oldalt bekötni a
> **Retool + Supabase** alapú appba, és tovább fejleszteni.

---

## 1) Mit kapsz (jelenlegi állapot – KÉSZ)

Egy önálló, animált bejelentkező oldal a **HD Direkt** márkához.

**Fájlok:**
- `HD Direkt Login.dc.html` – a teljes oldal (markup + logika egy fájlban).
- `assets/logo-icon.png` – kör ikon (mérnök + fogaskerék, narancs).
- `assets/logo-wordmark.png` – „HD Direkt" felirat (narancs).
- `support.js` – a renderelő futtatókörnyezet (NE módosítsd).

**Mit csinál:**
1. Betöltéskor egy teljes képernyős `<canvas>`-on **narancs „digitális porszemek"**
   szétszórtan, hullámzó/áramló mozgással beúsznak és **3D-s forgással
   összeállnak a HD Direkt logóvá** (kör ikon felül, felirat alatta). A fehér
   mérnök-figura a logón **negatív térként** jelenik meg (oda nem kerül porszem).
2. Az összeállás után (~2,45 mp) **beúszik egy üveghatású (glass) login kártya**:
   - E-mail mező (boríték ikon)
   - Jelszó mező (lakat ikon) + **szem ikon** a jelszó megjelenítéséhez
   - „Elfelejtettem a jelszavam" link
   - „Bejelentkezés" gomb (loading spinnerrel)
   - státusz-chip: „Rendszer inicializálása" → „Hozzáférés engedélyezve"
3. Egér mozgására a logó finoman **3D-ben dől** (parallax).

**Design rendszer (tartsd meg!):**
- Brand narancs: `#F9951A` (világosabb `#FFB454`, sötétebb `#E8780C` / `#EE810C`)
- Háttér: fehér `#FFFFFF` + halvány pontrács textúra (techy)
- Szöveg: `#0F172A` (cím), `#64748B` (másodlagos)
- Betűk: **Space Grotesk** (címek, gombok, techy feliratok) + **Manrope** (törzs, inputok)
- Sarkok: input 13px, kártya 24px; fókusz: narancs keret + `rgba(249,149,26,.16)` ring

---

## 2) FONTOS: a fájl formátuma (Design Component)

Ez NEM sima HTML. Egy „Design Component" (`.dc.html`), ami böngészőben közvetlenül
megnyílik. A markup a `<x-dc>…</x-dc>` között van, a logika pedig egy
`class Component extends DCLogic { … }` JS-osztály ugyanabban a fájlban
(`<script data-dc-script>` tagben). A `support.js` adja a futtatókörnyezetet.

**Ha sima React/HTML appba akarod átültetni:** a logikát (canvas particle-rendszer +
form state) 1:1 átmásolhatod egy normál React komponensbe. A canvas-rajzolás teljesen
keretrendszer-független vanilla JS (lásd a `loop()`, `build()`, `resize()` metódusokat).
Az egyetlen DC-specifikum: a `renderVals()` adja vissza a template-nek a változókat és
handlereket. Egy React komponensben ezek sima state/handlerek lesznek.

---

## 3) Retool + Supabase bekötés (EZT KELL FOLYTATNI)

A login már **fel van készítve Retool-beágyazásra `postMessage`-en keresztül**.
A komponens NEM tárol jelszót és NEM hív közvetlenül Supabase-t – csak eseményt küld
a szülő (Retool) ablaknak, és várja a választ. Így a titkok a Retool oldalon maradnak.

### Kimenő üzenetek (a login → Retool felé)

```js
// Bejelentkezés gomb megnyomásakor:
window.parent.postMessage({ type: 'HD_LOGIN_SUBMIT', email, password }, '*');

// „Elfelejtettem a jelszavam" linkre:
window.parent.postMessage({ type: 'HD_FORGOT_PASSWORD', email }, '*');
```

### Bejövő üzenet (Retool → login felé)

A login erre vár, és ennek megfelelően kikapcsolja a loadingot / hibát mutat:

```js
// siker:
{ type: 'HD_LOGIN_RESULT', success: true }
// hiba:
{ type: 'HD_LOGIN_RESULT', success: false, error: 'Hibás e-mail vagy jelszó' }
```

### Retool oldali teendők (amit meg kell csinálni)

1. **Custom Component / iframe** Retoolban, ami betölti ezt a login oldalt.
2. A Retool app figyeljen a `window` `message` eseményeire (a custom component
   `model`/`onMessage` API-ján vagy egy iframe message listenerrel).
3. `HD_LOGIN_SUBMIT` esetén futtasson egy **Supabase query-t**:
   - REST/SDK: `supabase.auth.signInWithPassword({ email, password })`
   - vagy Retool Supabase resource + RPC.
4. A query eredménye alapján küldjön vissza `HD_LOGIN_RESULT`-ot a login iframe-be:
   ```js
   iframe.contentWindow.postMessage(
     { type:'HD_LOGIN_RESULT', success: !error, error: error?.message }, '*'
   );
   ```
5. Siker esetén a Retool app navigáljon a fő appra / állítsa be a session-t
   (Supabase access_token + refresh_token tárolása Retool state-ben vagy localStorage-ban).
6. `HD_FORGOT_PASSWORD` esetén: `supabase.auth.resetPasswordForEmail(email)`.

> **Biztonság:** éles környezetben a `'*'` targetOrigin helyett a konkrét origin-t add meg
> mindkét oldalon (pl. `'https://<retool-app>.retool.com'`), és validáld `event.origin`-t a
> message listenerben.

### Hol van ez a kódban?

A `HD Direkt Login.dc.html` logika-osztályában:
- `onSubmit` → `HD_LOGIN_SUBMIT` küldése
- `onForgot` → `HD_FORGOT_PASSWORD` küldése
- `componentDidMount` `this._onMsg` → `HD_LOGIN_RESULT` fogadása
Mindegyik `// ---- RETOOL HOOK ----` kommenttel van jelölve.

---

## 4) Beállítható paraméterek (tweaks)

A komponensnek van 3 propja (a `data-props` JSON-ban):
- `particleDensity` (0.5–1.6) – porszemek sűrűsége
- `animationStyle` (`organic` | `stream`) – lágy hullámzó VS gyors data-stream beúszás
- `showGlow` (bool) – háttér narancs fény-foltok

---

## 5) Lehetséges következő lépések (kérd meg ChatGPT-t ezekre)

- Retool custom component wrapper kód megírása (message híd + Supabase query).
- Session kezelés és átirányítás siker után.
- „Maradj bejelentkezve" (remember me) + Supabase session persist.
- Hibaüzenetek lokalizálása a Supabase hibakódokból.
- Reszponzív finomhangolás mobilra (a kártya `min(412px,92vw)`, a logó-slot `min(420px,86vw)`).
- Opcionális: SSO/Google gomb hozzáadása (jelenleg nincs, szándékosan).

---

## 6) Megjegyzés az animációhoz

A `<canvas>` `requestAnimationFrame`-et használ, amit a böngésző **felfüggeszt, ha a
tab/iframe nem látható** – ezért a beúszás akkor indul/folytatódik, amikor a felhasználó
ténylegesen az oldalra néz (van rá `visibilitychange` kezelő). Ez normális, éles
környezetben helyesen játszódik le.
