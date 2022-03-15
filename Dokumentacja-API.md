# Dokumentacja API
- **local:** `http://localhost:9000/api`
- **remote:**

## UserController
### `GET {apiUrl}/user/data`
Pobiera dane zalogowanego użytkownika<br>
Response:
```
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

### `POST {apiUrl}/user/regster`

### `POST {apiUrl}/user/availability`
