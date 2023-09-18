# **User Registration**
Endpoint : https://devscale-mockapi.fly.dev/api/collections/users/records

Method : POST

Headers : { "Content-Type": "application/json" }

Body : { name, username, email, password, passwordConfirm }

Reference : https://github.com/indrazm/eventmakers/wiki/Backend-Documentation-(-Auth-)

# **User Login**
Endpoint : https://devscale-mockapi.fly.dev/api/collections/users/auth-with-password

Method : POST

Headers : { "Content-Type": "application/json" }

Body : { identity: email, password }

Reference : https://github.com/indrazm/eventmakers/wiki/Backend-Documentation-(-Auth-)