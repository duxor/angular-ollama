# Detaljan Audit Aplikacije - NexusChat (Angular + Ollama)

## 1. PREGLED ARHITEKTURE

**Tehnologije:** Angular 20, TypeScript 5.8, TailwindCSS 4.1, Ollama API, RxJS 7.8, Zoneless Change Detection

**Struktura:** Dobro organizovana feature-based arhitektura sa jasnim razdvajanjem odgovornosti:
- `core/` - Ollama API integracija i storage
- `features/chat/` - Kompletna chat funkcionalnost (components, models, services, pages)

**Pozitivne strane arhitekture:**
- Standalone komponente (Angular 20 best practice)
- Lazy loading za ChatPage rutu
- Facade pattern za Ollama integraciju (OllamaApi -> OllamaFacade -> OllamaStore)
- Angular Signals za state management (moderno, bez Zone.js)
- Cista separacija modela (Message, Session)

---

## 2. SIGURNOSNI PROBLEMI

### 2.1 KRITICNO: Hardkodirana API URL adresa
**Fajl:** `ollama-api.ts:9`
```typescript
private readonly ollamaBaseUrl = 'http://localhost:11434/api';
```
- URL je hardkodiran, nema environment konfiguracije
- Koristi HTTP (ne HTTPS) - ranjivo na MITM napade u produkciji
- **Preporuka:** Koristiti environment konfiguraciju ili Angular `APP_INITIALIZER`

### 2.2 SREDNJE: XSS rizik kroz Markdown rendering
**Fajl:** `message-card.html:37-40`
```html
<markdown class="markdown-body whitespace-break-spaces" [data]="message().content" />
```
- AI odgovori se renderuju kao Markdown, sto moze ukljuciti HTML
- `ngx-markdown` koristi `marked` biblioteku koja po defaultu sanitizira HTML, ali treba eksplicitno verifikovati da je sanitizacija aktivna
- **Preporuka:** Dodati eksplicitnu sanitizaciju ili konfiguraciju `marked` za strogi rezim

### 2.3 NISKO: Nema validacije korisnickog inputa
**Fajl:** `message-form.ts:37-50`
- Jedina validacija je provera praznog stringa (`!this.$message().trim()`)
- Nema limita na duzinu poruke
- Korisnik moze poslati ekstremno dugacke poruke koje mogu preopteretiti Ollama API
- **Preporuka:** Dodati maxlength validaciju

### 2.4 NISKO: localStorage bez enkripcije
**Fajl:** `storage-facade.ts`
- Svi podaci (sesije, poruke, model) cuvaju se u localStorage kao plain text
- Osetljivi razgovori su dostupni kroz DevTools
- **Preporuka:** Za osetljive podatke razmotriti IndexedDB sa enkripcijom

---

## 3. BAGOVI I FUNKCIONALNI PROBLEMI

### 3.1 BUG: Mrtav kod - `prepareConversationPrompt` se nikad ne koristi
**Fajl:** `chat-store.ts:181-206`
- Metoda `prepareConversationPrompt()` je definisana ali se nigde ne poziva
- `sendMessage()` direktno formatira poruke inline umesto da koristi ovu metodu
- Postoje dva razlicita system prompta - jedan u `sendMessage()` (linija 130-134) i drugi u ovoj mrtvoj metodi
- **Preporuka:** Obrisati mrtav kod ili ga integrisati

### 3.2 BUG: Nedostatak error handling-a za HTTP pozive
**Fajl:** `chat-page.ts:39,47`
```typescript
this.ollamaFacade.loadAvailableModels().subscribe();
this.chatService.sendMessage(content).subscribe();
```
- Subscriptions bez error handlera - ako Ollama nije pokrenut, greska se gubi
- Korisnik ne dobija nikakav feedback ako API poziv ne uspe
- **Preporuka:** Dodati `error` callback ili `catchError` operator sa UI feedbackom

### 3.3 BUG: Memory leak - neunsubscribed Observables
**Fajl:** `chat-page.ts:39,47`
- Subscriptions u `ngOnInit()` i `sendMessage()` nikad se ne unsubscribe-uju
- Nema `DestroyRef`, `takeUntilDestroyed()`, niti rucnog cleanup-a
- **Preporuka:** Koristiti `takeUntilDestroyed()` ili `DestroyRef`

### 3.4 BUG: Race condition u `sendMessage`
**Fajl:** `chat-store.ts:88-171`
- Ako korisnik poslje drugu poruku dok se prva obradjuje, `updatedSession` referenca u `tap()` callbacku referira na staru sesiju
- `$isLoading` signal se dijeli globalno - ne po sesiji
- **Preporuka:** Koristiti `switchMap`/`concatMap` i per-session loading state

### 3.5 BUG: Duplirani signal alias
**Fajl:** `chat-store.ts:18-19`
```typescript
readonly sessions = signal<Session[]>(this.loadSessions());
readonly $sessions = this.sessions;
```
- `$sessions` je alias za `sessions` - zbunjujuce i nepotrebno
- **Preporuka:** Koristiti jednu konzistentnu konvenciju

### 3.6 BUG: Timestamp deserijalizacija
**Fajl:** `chat-store.ts:173-174` / `message-card.ts:22`
- Sesije se cuvaju/citaju iz localStorage, ali `Date` objekti se serijalizuju kao stringovi
- `new Date(this.message().timestamp)` u `message-card.ts` funkcionise jer prima string, ali tip sugerise `Date` objekat
- Ovo moze izazvati neocekivano ponasanje kod poredjenja datuma
- **Preporuka:** Dodati deserijalizaciju datuma pri ucitavanju iz localStorage

### 3.7 PROBLEM: `responseType` type casting hack
**Fajl:** `ollama-api.ts:29`
```typescript
responseType: 'text' as unknown as 'json',
```
- Double casting (`as unknown as`) je code smell - zaobilazi TypeScript type system
- **Preporuka:** Koristiti odvojeni HTTP poziv sa `responseType: 'text'` i pravilnim tipovima

---

## 4. PERFORMANSE

### 4.1 Nema streaming podrske za chat
**Fajl:** `ollama-api.ts:21-46`
- API odgovor se ceka kompletno pre prikaza (NDJSON se parsira tek na kraju)
- Ollama podrzava streaming - korisnik ceka dugo bez feedbacka
- **Preporuka:** Implementirati SSE/streaming za progresivni prikaz odgovora

### 4.2 Cela istorija poruka se salje sa svakim requestom
**Fajl:** `chat-store.ts:137-143`
- Sve poruke iz sesije se salju Ollama API-ju sa svakim requestom
- Za dugacke konverzacije ovo moze biti problematicno
- **Preporuka:** Razmotriti window/truncation strategiju za duge konverzacije

### 4.3 localStorage se pise previse cesto
**Fajl:** `chat-store.ts`
- `saveSessions()` se poziva u `sendMessage()` dva puta - jednom za korisnicku poruku, jednom za AI odgovor
- Svaka operacija serijalizuje SVE sesije
- **Preporuka:** Debounce-ovati localStorage upise ili koristiti IndexedDB

### 4.4 `ngOnChanges` scrolling bez optimizacije
**Fajl:** `message-feed.ts:27-31`
- `ngOnChanges()` se okida na SVAKU promenu inputa (i `messages` i `isLoading`)
- Scroll bi trebao biti samo za nove poruke
- **Preporuka:** Koristiti specificnu `SimpleChanges` proveru

---

## 5. KVALITET KODA

### 5.1 Nekonzistentno imenovanje signala
- Neki signali imaju `$` prefix (`$activeSessionId`, `$isLoading`, `$selectedModel`)
- Drugi nemaju (`sessions`, `message`)
- `$sessions` je alias za `sessions`
- **Preporuka:** Uspostaviti jednu konvenciju i pridrzavati se

### 5.2 `CommonModule` nepotreban import
**Fajlovi:** Vecina komponenti importuje `CommonModule`
- Angular 20 standalone komponente sa novom control flow sintaksom (`@if`, `@for`) ne trebaju `CommonModule`
- `CommonModule` dodaje nepotrebne direktive (`NgIf`, `NgFor`, `NgSwitch`, itd.)
- **Preporuka:** Ukloniti `CommonModule` iz svih komponenti koje ne koriste njegove direktive

### 5.3 `provideMarkdown()` u komponenti
**Fajl:** `message-card.ts:10`
```typescript
providers: [provideMarkdown()],
```
- Svaka instanca `MessageCard` kreira novi `MarkdownService` provider
- **Preporuka:** Premestiti `provideMarkdown()` u `app.config.ts`

### 5.4 Sidebar nije responsive (mobilni uredjaji)
**Fajl:** `chat-sidebar.html:1`
```html
<div class="h-full w-64 md:w-72 lg:w-80 xl:w-96 ...">
```
- Sidebar ima fiksnu sirinu cak i na mobilnim ekranima
- Na malim ekranima zauzima previse prostora
- **Preporuka:** Dodati hamburger meni ili overlay za mobilne uredjaje

### 5.5 Nedostaje potvrda za brisanje sesije
**Fajl:** `conversation-card.html:21`
- Klik na delete dugme odmah brise sesiju bez potvrde
- **Preporuka:** Dodati confirmation dialog

---

## 6. TESTOVI

### 6.1 Spec fajlovi postoje
- Svaka komponenta i servis ima `.spec.ts` fajl (dobro!)
- Trebalo bi verifikovati pokrivenost testovima

### 6.2 Nedostaje E2E testiranje
- Nema Cypress, Playwright, ili Protractor konfiguracije
- **Preporuka:** Dodati E2E testove za kriticne korisnicke putanje

---

## 7. PRISTUPACNOST (a11y)

### 7.1 Dobro:
- `tabindex` atributi na interaktivnim elementima
- `keydown.enter` i `keydown.space` handleri za tastaturnu navigaciju
- Semanticki HTML elementi

### 7.2 Nedostaje:
- ARIA labele na SVG ikonama i dugmadima
- `aria-live` region za AI odgovore (screen reader podrska)
- `role` atributi na custom komponentama
- Skip navigation link
- Delete dugme nema `aria-label` - screen reader ne zna sta dugme radi
- **Preporuka:** Dodati `aria-label="Delete conversation"` na delete dugme

---

## 8. BUILD I KONFIGURACIJA

### 8.1 Budget limiti su razumni
- Initial: 500kB warning, 1MB error - adekvatno za SPA

### 8.2 Nedostaje:
- Environment fajlovi (`environment.ts`, `environment.prod.ts`)
- CSP (Content Security Policy) konfiguracija
- Service Worker / PWA podrska
- Docker konfiguracija za deployment
- CI/CD pipeline (GitHub Actions, itd.)

---

## 9. SUMARNI PRIORITETI

| Prioritet | Problem | Fajl |
|-----------|---------|------|
| **KRITICAN** | Hardkodiran API URL bez environment config | `ollama-api.ts:9` |
| **VISOK** | Nema error handling za HTTP pozive | `chat-page.ts:39,47` |
| **VISOK** | Memory leak - unsubscribed observables | `chat-page.ts` |
| **VISOK** | Race condition u sendMessage | `chat-store.ts:88` |
| **SREDNJI** | XSS rizik - markdown rendering | `message-card.html:37` |
| **SREDNJI** | Nema streaming podrske | `ollama-api.ts:21` |
| **SREDNJI** | Mrtav kod `prepareConversationPrompt` | `chat-store.ts:181` |
| **SREDNJI** | `CommonModule` nepotrebni importi | Vise fajlova |
| **NIZAK** | Nekonzistentno imenovanje signala | Vise fajlova |
| **NIZAK** | a11y nedostaci | Vise fajlova |
| **NIZAK** | Nedostaje mobilni responsive sidebar | `chat-sidebar.html` |
| **NIZAK** | Nedostaje delete confirmation | `conversation-card.html` |
