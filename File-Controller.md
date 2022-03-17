## `GET {apiUrl}/file/download/:selector/:filename`
Pobiera plik o podanym selektorze oraz nazwie<br>

## `POST {apiUrl}/file/upload/:selector`
Przesyła plik<br>
Wymagania: Zalogowany użytkownik<br>
Response:
```
{
  message: string,
  filename: string
}
```

## `POST {apiUrl}/file/delete/:selector/:filename`
Usuwa plik o podanym selektorze oraz nazwie<br>
Wymagania: Zalogowany użytkownik<br>
Response:
```
{
  message: string,
}
```