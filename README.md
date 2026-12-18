# N8N_Email_Classificator
Workflow to process email, assign them certain priorities and eventually cleanup the inbox

##Email Cleaner
Węzeł początkowy całego procesu. Służy do określenie ogólnej konfiguracji proces tj.: liczba przebiegów, czy wysłąć raport po każdym przebiegu, ile wiadomości należy pobrać dla pojedynczego przebiegu.

##Email Controller 
Główny węzeł całego procesu. Odpowiada za pobranie pakietu wiadomości i przekazanie ich pojedynczo do klasifikatora. Kontroler równie wysyłą raport na kanał telegrama z określeniem ile wiadomości sklasyfikowanych, ile oznaczonych etykietami a ile usuniętych.

##Email classificator
Logika procesu klasyfikacji. Odsiewam wiadomości, które nie mają dla mnie wartości, przypisuję etykietę widomością ważnym. Newslettery kategoryzuję poprzez użycie genta AI i ostatecznie zapisuję do notion, aby poźniej zrobić ich podsumowanie i wyciągnąć esencje.

##Pozostałe węły
Inne węzły procesu służą do opakowania interkacji z serwisami zewnętrznymi. Celem jest odpowiednia obsługa wyjątków i możliwość niezależnego testowania małych części procesu. Nie odwzorowałem mojej intencji dostatecznie, ale pierwsz kroki podjąłem, aby zapewnić czytelność i testowalność.
kolejnym etapem jest proces do przetważania zgromadzonych w Notion datatable tematów technicznych.
