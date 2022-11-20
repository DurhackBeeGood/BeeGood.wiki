{"members": [{

    "id": INTEGER,

    "username": STRING,

    "name": STRING,

    "email": STRING,

    "age": Integer,

    "location": STRING,

    "availability": STRING,

    "buzz": INTEGER,

    "donationHistory": [DONATION OBJECTS?]
  }
  ]
"charities":[{

    "id": INTEGER

    "charity": STRING

    "email": STRING

    "number": STRING

    "activeOpps": true/false

    "volHoursPerWeek": INTEGER

    "type": STRING (Heritage,Family Support, Social Support, Housing, Health, Environment, Women's Support, Young people)

    "latitude": FLOAT

    "longitude": FLOAT

}],

"matches":[{

     "user": STRING

     "charity": INT

}],

"userCount": INT,

"charityCount": INT


}
