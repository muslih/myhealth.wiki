## Routes
```
               signup_users POST   /users/signup(.:format)                                              users#create
               appointments POST   /appointments(.:format)                                              appointments#create
        appointments_doctor GET    /doctors/:id/appointments(.:format)                                  doctors#appointments
                    doctors GET    /doctors(.:format)                                                   doctors#index
                            POST   /doctors(.:format)                                                   doctors#create
                   hospital GET    /hospitals/:id(.:format)                                             hospitals#show
                      login POST   /login(.:format)                                                     users#login
```

## User
### Create User
```
curl -X POST \
  http://localhost:3000/users/signup \
  -H 'Accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "name": "user tamvan",
  "email": "tamvan@tamvan.com",
  "username": "tamvan",
  "password": "12345",
  "password_confirmation": "12345"
}'
```
### Login
```
curl -X POST \
  http://localhost:3000/login \
  -H 'Accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "email": "tamvan@tamvan.com",
  "password": "12345"
}'
```

## Hospitals
### Show Hospitals
```
curl -X GET \
  http://localhost:3000/hospitals \
  -H 'Accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "name": "Doctor jelek",
  "start_time": "08:00",
  "end_time": "19:00",
  "hospital": 1
}'
```

## Doctor
### Add Doctor
```
curl -X POST \
  http://localhost:3000/doctors \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{
  "name": "Doctor jelek",
  "start_time": "08:00",
  "end_time": "19:00",
  "hospital": 1
}'
```
### Show Doctor

## Schedule
### Add Schedule
```
curl -X POST \
  http://localhost:3000/appointments \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{
  "user_id": 1,
  "doctor_id": 1,
  "book_time": "2020-06-22 08:00:00"
}'
```
### Show Schedule
curl -X GET \
  http://localhost:3000/doctors/:id/appointments \
  -H 'Accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "name": "Doctor jelek",
  "start_time": "08:00",
  "end_time": "19:00",
  "hospital": 1
}'

