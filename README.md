# N8N Email Classifier

Workflow n8n do przetwarzania poczty: klasyfikuje wiadomości, nadaje im priorytety i porządkuje skrzynkę odbiorczą.

## Email Cleaner

Węzeł początkowy całego procesu. Określa jego ogólną konfigurację:

- liczbę przebiegów,
- wysyłanie raportu po każdym przebiegu (tak/nie),
- liczbę wiadomości pobieranych w jednym przebiegu.

## Email Controller

Główny węzeł całego procesu. Pobiera pakiet wiadomości i przekazuje je pojedynczo do klasyfikatora. Wysyła również na kanał w Telegramie raport z liczbą wiadomości:

- sklasyfikowanych,
- oznaczonych etykietami,
- usuniętych.

## Email Classifier

Logika procesu klasyfikacji:

- wiadomości, które nie mają dla mnie wartości, są odsiewane,
- ważne wiadomości otrzymują etykietę,
- newslettery są kategoryzowane przez agenta AI i zapisywane w Notion, aby później można było je podsumować i wyciągnąć z nich esencję.

## Pozostałe węzły

Pozostałe węzły opakowują interakcje z serwisami zewnętrznymi. Ich celem jest odpowiednia obsługa wyjątków oraz możliwość niezależnego testowania małych części procesu. Obecna struktura nie oddaje jeszcze w pełni tego zamysłu, ale jest pierwszym krokiem w stronę czytelności i testowalności.

## Kolejny etap

Kolejnym etapem jest proces przetwarzania tematów technicznych zgromadzonych w bazie danych Notion.
