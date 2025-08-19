
# Chat MVP Starter (Next.js + Supabase, bez Tailwind)

## Szybki start (lokalnie)
1) Zainstaluj Node 18+.
2) `npm install`
3) Utwórz plik `.env.local` (w katalogu głównym) i wklej:
```
NEXT_PUBLIC_SUPABASE_URL=PASTE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY=PASTE_ANON_KEY
```
4) `npm run dev` → otwórz http://localhost:3000
5) Otwórz dwie karty przeglądarki, wpisz różne nicki → kliknij **Start**.

## Deploy (Vercel)
- Wypchnij repo na GitHub.
- Na vercel.com → **New Project** → import repo → dodaj zmienne środowiskowe (jak wyżej) → Deploy.

## Co jest w środku
- Prosty czat 1:1 bez serwera, na Supabase Realtime (Presence + Broadcast).
- „Lobby” do parowania + prywatny kanał dla rozmowy.
- Avatar jako URL (DiceBear), brak uploadów, brak bazy — czysta prostota.
