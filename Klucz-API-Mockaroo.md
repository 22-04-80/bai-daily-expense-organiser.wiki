Żeby lokalnie uzyskać dostęp do klucza API mockaroo, należy w roocie katalogu dodać plik `.env.local` o treści
```
VUE_APP_MOCKAROO_API_KEY=<klucz>

```
Gdzie `<klucz>` należy zastąpić odpowiednią wartością. Plik `.env.local` nie powinien być commitowany do repozytorium i jest domyślnie ignorowany w `.gitignore`.

W kodzie wartość można wtedy uzyskać poprzez zmienną `process.env.VUE_APP_MOCKAROO_API_KEY` reprezentującą tą zmienną środowiskową.

Klucz trzeba dołączyć do każdego zapytania wysyłanego do zamockowanego backendu, więcej informacji tutaj: [Dostępne endpointy](https://github.com/22-04-80/bai-daily-expense-organiser/wiki/Dost%C4%99pne-endpointy).