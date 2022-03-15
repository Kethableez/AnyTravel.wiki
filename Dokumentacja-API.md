# Dokumentacja API
- **local:** `http://localhost:9000/api`
- **remote:**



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



