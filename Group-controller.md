## `GET {apiUrl}/group/all`
Pobiera listę wszystkich grup<br>
Wymagania: Zalogowany użytkownik z rolą Admin<br>

## `GET {apiUrl}/group/get/:groupId`
Pobiera grupę o podanym ID<br>
Wymagania: Zalogowany użytkownik<br>

## `GET {apiUrl}/group/user-groups`
Pobiera wszystkie grupy zalogowanego użytkownika<br>
Wymagania: Zalogowany użytkownik<br>


## `POST {apiUrl}/group/create`
Tworzy nową grupę wycieczkową<br>
Wymagania: Zalogowany użytkownik<br>
Payload:
```
{
  name: string;
  cover: string;
}
```
Response:
```
{
  message: string;
}
```

## `POST {apiUrl}/group/edit/:groupId`
Edytuje istniejącą grupę wycieczkową<br>
Wymagania: Zalogowany użytkownik który jest założycielem grupy<br>
Payload:
```
{
  name: string;
  cover: string;
}
```
Response:
```
{
  message: string;
}
```

## `POST {apiUrl}/group/delete/:groupId`
Usuwa istniejącą grupę wycieczkową<br>
Wymagania: Zalogowany użytkownik który jest założycielem grupy<br>
Response:
```
{
  message: string;
}
```

## `POST {apiUrl}/group/add/:groupId`
Dodaje do grupy użytkownika o podanym adresie email<br>
Wymagania: Zalogowany użytkownik który jest założycielem grupy<br>
Payload:
```
{
  memberEmail: string;
}
```
Response:
```
{
  message: string;
}
```

## `POST {apiUrl}/group/remove/:groupId`
Usuwa z grupy użytkownika o podanym id<br>
Wymagania: Zalogowany użytkownik który jest założycielem grupy<br>
Payload:
```
{
  memberId: string;
}
```
Response:
```
{
  message: string;
}
```

## `POST {apiUrl}/group/join/:groupId`
Dodaje do grupy zalogowanego użytkownika<br>
Wymagania: Zalogowany użytkownik<br>
Payload:
```
{
  invitationCode: string;
}
```
Response:
```
{
  message: string;
}
```

## `POST {apiUrl}/group/leave/:groupId`
Usuwa z grupy zalogowanego użytkownika<br>
Wymagania: Zalogowany użytkownik<br>
Response:
```
{
  message: string;
}
```