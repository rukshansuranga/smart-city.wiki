create keycloak server - using docker

crate a realm (smartcity)

create client for apps
mobile - smartcity-mobile
fronend - smartcity-frontend
backend - smartcity-backend

enable userregistration 

select realm
click realmsettings
click userprofile
json editor

{
  "attributes": [
    {
      "name": "username",
      "displayName": "${username}",
      "validations": {
        "length": {
          "min": 3,
          "max": 255
        },
        "username-prohibited-characters": {},
        "up-username-not-idn-homograph": {}
      },
      "permissions": {
        "view": [
          "admin",
          "user"
        ],
        "edit": [
          "admin",
          "user"
        ]
      },
      "multivalued": false
    },
    {
      "name": "email",
      "displayName": "${email}",
      "validations": {
        "email": {},
        "length": {
          "max": 255
        }
      },
      "permissions": {
        "view": [
          "admin",
          "user"
        ],
        "edit": [
          "admin",
          "user"
        ]
      },
      "multivalued": false
    },
    {
      "name": "firstName",
      "displayName": "${firstName}",
      "validations": {
        "length": {
          "max": 255
        },
        "person-name-prohibited-characters": {}
      },
      "permissions": {
        "view": [
          "admin",
          "user"
        ],
        "edit": [
          "admin",
          "user"
        ]
      },
      "multivalued": false
    },
    {
      "name": "lastName",
      "displayName": "${lastName}",
      "validations": {
        "length": {
          "max": 255
        },
        "person-name-prohibited-characters": {}
      },
      "permissions": {
        "view": [
          "admin",
          "user"
        ],
        "edit": [
          "admin",
          "user"
        ]
      },
      "multivalued": false
    },
    {
      "name": "project_roles",
      "displayName": "Project Roles",
      "validations": {
        "options": {
          "options": [
            "developer",
            "tester"
          ]
        }
      },
      "annotations": {
        "options": [
          {
            "value": "developer",
            "label": "Developer"
          },
          {
            "value": "tester",
            "label": "Tester"
          }
        ],
        "inputType": "multiselect"
      },
      "permissions": {
        "view": [
          "admin",
          "user"
        ],
        "edit": [
          "admin",
          "user"
        ]
      },
      "multivalued": true
    }
  ],
  "groups": [
    {
      "name": "user-metadata",
      "displayHeader": "User metadata",
      "displayDescription": "Attributes, which refer to user metadata"
    }
  ]
}

when you add new attribute it is not include for the token or userinfo endpoint.

go to the profile client scope and select by configuration (Add Mapper dropdown) 

select UserAttribute

you need to add mapper to the client scope

<img width="1622" height="1453" alt="image" src="https://github.com/user-attachments/assets/d1b25a54-a40c-4110-9350-5b9a1e95607f" />

you can add this attribute to token or userinfo

add to token - add to access token/ add to ID token

add to userInfo - Add to userinfo
