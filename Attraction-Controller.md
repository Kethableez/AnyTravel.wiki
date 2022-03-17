## `GET {baseUrl}/attraction/all`
Pobiera listę wszystkich atrakcji<br>
Wymagania: Zalogowany użytkownik<br>

## `GET {baseUrl}/attraction/get/:attractionId`
Pobiera atrkację o podanym ID<br>
Wymagania: Zalogowany użytkownik<br>

## `POST {baseUrl}/attraction/create`
Tworzy nową atrakcję<br>
Wymagania: Zalogowany użytkownik<br>
Request:
```
{
  name: string;
  description: string;
  cover: string;
  address: {
    country: string;
    zipCode: string;
    city: string;
    street: string;
    apartment: string;
    lat: number;
    lng: number;
  };
  additionalInfo: any[];
}
```
Response:
```
{
  message: string
}
```

## `POST {baseUrl}/attraction/approve/:attractionId`
Zatwierdza atrakcję o podanym ID<br>
Wymagania: Zalogowany użytkownik z rolą moderator<br>
Response:
```
{
  message: string
}
```

## `POST {baseUrl}/attraction/delete/:attractionId`
Usuwa atrakcję o podanym ID<br>
Wymagania: Zalogowany użytkownik z rolą moderator<br>
Response:
```
{
  message: string
}
```

## `POST {baseUrl}/attraction/review/:attractionId`
Dodaje ocenę do atrakcji o podanym ID<br>
Wymagania: Zalogowany użytkownik<br>
Request:
```
{
  review: number
}
```
Response:
```
{
  message: string
}
```