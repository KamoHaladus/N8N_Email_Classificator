# N8N_Email_Classificator

Workflow to process emails, assign them certain priorities and eventually clean up the inbox.

## Email Cleaner

Węzeł początkowy całego procesu. Służy do określenia ogólnej konfiguracji procesu, tj.:

- liczba przebiegów,
- czy wysłać raport po każdym przebiegu,
- ile wiadomości należy pobrać dla pojedynczego przebiegu.

## Email Controller

Główny węzeł całego procesu. Odpowiada za pobranie pakietu wiadomości i przekazanie ich pojedynczo do klasyfikatora. Kontroler wysyła również raport na kanał Telegrama z informacją, ile wiadomości zostało:

- sklasyfikowanych,
- oznaczonych etykietami,
- usuniętych.

## Email Classificator

Logika procesu klasyfikacji. Odsiewam wiadomości, które nie mają dla mnie wartości, a wiadomościom ważnym przypisuję etykietę. Newslettery kategoryzuję za pomocą agenta AI i ostatecznie zapisuję do Notion, aby później zrobić ich podsumowanie i wyciągnąć esencję.

## Pozostałe węzły

Inne węzły procesu służą do opakowania interakcji z serwisami zewnętrznymi. Celem jest odpowiednia obsługa wyjątków i możliwość niezależnego testowania małych części procesu. Nie odwzorowałem mojej intencji dostatecznie, ale podjąłem pierwsze kroki, aby zapewnić czytelność i testowalność.

## Kolejny etap

Kolejnym etapem jest proces do przetwarzania tematów technicznych zgromadzonych w bazie danych Notion.
