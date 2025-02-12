**If you dont want to use this feature you can comment the define at top of the library.php "USE_USERS" then you can remove the models/user and models/permission**

***

This framwork provide you with simple user service it can login, register, get current, ...

| Method  | Description |
| ------------- | ------------- |
| check(string $login, string $email): UserServiceCheck  | Check if the user with login or email exists  |
| register(string $login, string $password, string $email): db\User | UserServiceCheck  | Register new user  |
| isAuthentificated(): bool | Return true if user is loged in |
| login(string $login, string $password): UserServiceLogin | Login user with login and password |
| logout() | Logout current user |
| current(): ?Models\User | Return current loged in user |

## UserServiceCheck
The method `check` and `register` can return this enum `UserServiceCheck`  

| Enum  | Description |
| ------------- | ------------- |
| Ok | User doesen't exists in database |
| EmailExists | This email is alerady registered |
| EmailInvalid | This email address is not valid |
| LoginExists | This login is alerady registered |
| PasswordBad | Password is not usable |
| Unknown | This user exists but we don't know why |

## UserServiceLogin
The method `login` return this enum `UserServiceLogin`

| Enum  | Description |
| ------------- | ------------- |
| Ok | User was loged in |
| WrongPassword | The password is wrong |
| WrongLogin | The login is wrong |