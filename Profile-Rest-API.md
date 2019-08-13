# URL Pages
Description | Method | URL | Body
----------- | ------ | --- | ----
Get Info | GET | {URL}/profile | -
Delete Profile | DELETE | {URL}/profile | -
Update Info | PUT | {URL}/profile | *Update body*

## Update Body
```json
{
    "id": 100,
    "name": "New Name",
    "email": "newEmail@gmail.com",
    "password": "easyPass",
    "registered": "2019-07-30T19:00",
    "enabled": true,
    "roles": ["ROLE_ADMIN"]
}
```