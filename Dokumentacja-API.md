# Dokumentacja API
- **local:** `http://localhost:9000/api`
- **remote:**

## UserController
### `GET {apiUrl}/user/data`
Pobiera dane zalogowanego użytkownika<br>
Response:
```
{
  _id: string;
  username: string;
  email: string;
  firstName: string;
  lastName: string;
  avatar: string;
  role: string;
  birthdate: Date;
  isActive: boolean;
  isSubscribed: boolean;
}
```

### `GET {apiUrl}/user/all`
Pobiera listę wszystkich użytkowników<br>
Wymagania: `Role: Admin`<br>
Response:
```
[
 {
  _id: string;
  username: string;
  email: string;
  firstName: string;
  lastName: string;
  avatar: string;
  role: string;
  birthdate: Date;
  isActive: boolean;
  isSubscribed: boolean;
 }
]
```

### `POST {apiUrl}/user/login`
Logowanie użytkownika do aplikacji<br>
Payload:
```
{
  username: string;
  password: string;
}
```
Response: 
```
{
  id: string;
  token: string;
}
```

### `POST {apiUrl}/user/register`
Tworzy nowego użytkownika<br>
Payload:
```
{
  username: string;
  email: string;
  password: string;
  firstName: string;
  lastName: string;
  birthdate: Date;
  isSubscribed: boolean;
}
```
Response:
```
{
  message: string;
}
```

### `POST {apiUrl}/user/availability`
Sprawdza dostępność nazwy użytkownika lub adresu email<br>
Payload:
```
{
  selector: string;
  value: string;
}
```
Respone:
```
{
  availabile: boolean;
}
```

### `POST {apiUrl}/user/edit`
Edytuje dane zalogowanego użytkownika<br>
Wymagania: Zalogowany użytkownik<br>
Payload:
```
{
  oldPassword: string;
  password: string;
  firstName: string;
  lastName: string;
  birthdate: string;
  avatar: string;
  isSubscribed: boolean;
}
```
Response:
```
{
  message: string;
}
```

### `POST {apiUrl}/user/delete`
Usuwa konto zalogowanego użytkownika<br>
Wymagania: Zalogowany użytkownik<br>
Payload:
```
{
  password: string;
}
```
Response:
```
{
  message: string;
}
```

***

## GroupController

### `POST {apiUrl}/group/create`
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

### `POST {apiUrl}/group/edit/:groupId`


### `POST {apiUrl}/group/delete/:groupId`

### `POST {apiUrl}/group/add/:groupId`

### `POST {apiUrl}/group/remove/:groupId`

### `POST {apiUrl}/group/join/:groupId`

### `POST {apiUrl}/group/leave/:groupId`



