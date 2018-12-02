# Sprint 5

## Search engine

 - Returns a SORTED list of AppUsers: the first user is the user with less levenshtein distance (the best match).
 - Just send a String: the name + surname. Like:

~~~

"BlaiRas"

~~~

**Send to**: http://localhost:8080/users/search

## Add Friends

 - It's a list. Send:

~~~

["joan.perez@gmail.com","marti.jimenez@outlook.com"]

~~~

 - It works if it's and update too!! Same format!

**Send to**: http://localhost:8080/users/addFriends

## Retrieve AppUser by Email

 - It returns the AppUser JSON
~~~

["joan.perez@gmail.com""]

~~~

**Send to**: http://localhost:8080/users/getUserByMail



# Sprint 1-2-3-4

# Register

## Minimal Register Info
~~~~
{"firstName":"Lorem","secondName":"Ipsum","password":"123","email":"lorem@ipsum.com"}
~~~~

**Send to**: http://localhost:8080/users/register

## Minimal Complementary Info

### Studies
~~~~
{
	"title":"Graduat",
	"university":"UAB",
	"beginYear":"2010",
	"endYear":"2018"
}
~~~~

**Send to**: http://localhost:8080/users/addStudies

### Job Experience
~~~~
{
	"title":"CEO",
	"beginYear":"2010",
	"company_Name":"Everis"
}
~~~~

**Send to**: http://localhost:8080/users/addJobExperience

### PostalCode + Country (Register 5)

~~~~
{
	"postalCode":"8080",
	"country":"USA"
}
~~~~

**Send to**: http://localhost:8080/users/addPersonalInfo

# Publication (Example)
 - MainText: Text of the publication
 - Comments: HashTable<Email, Comment(s)>
~~~~
{
	"mainText":"My first publi",
    "comments": {"email1":["Lorem","Ipsum"],"email2":["Est","Etc"]},
    "date": "2018-07-20" 
}
~~~~

**Send to**: http://localhost:8080/users/addPublication

## Example of an AppUser JSON
~~~~
{
        "firstName": "a",
        "secondName": "k",
        "password": "k",
        "email": "xx",
        "country": "USA",
        "roles": [
            {
                "id": 1,
                "roleName": "ROLE_ADMIN"
            },
            {
                "id": 2,
                "roleName": "ROLE_USER"
            }
        ],
        "experiences": [
            {
                "title": "CEO",
                "beginYear": 2010,
                "company_Name": "Everis"
            }
        ],
        "studies_list": [
            {
                "title": "Graduat",
                "university": "UAB",
                "mark": 0,
                "comment": null,
                "beginYear": 2010,
                "endYear": 2018
            }
        ],
        "photoUser": null,
        "postalCode": 8080,
        "id": 1,
        "publication": [
            {
                "id": 2,
                "comments": {
                    "email2": [
                        "Est",
                        "Etc"
                    ],
                    "email1": [
                        "Lorem",
                        "Ipsum"
                    ]
                },
                "date": 1532044800000,
                "mainText": "My first publi"
            }
        ]
    }
~~~~

# Updates

## Update User personal info
 * For updating the _firstname_, _secondname_, _email_, _password_, _country_ and _postalCode_
 * Just send the param to modify:

~~~

{
	"firstname":"Lorem"
}

~~~

 * Or simultaneous params:

~~~

{
	"email":"Lorem@ipsum.com",
	"postalCode":"8080"
}

~~~

**Send to**: http://localhost:8080/users/updatePersonalInfo

## Update Job Experience

* Params that Linkedin allows to update: "company_Name" and "title"

* For the moment a User can only have 1 Job experience. Linkedin just let the user change the name of the Company and your position, so just send this info to /addJobExperience and the method will replace the actual JobExperience to the new one. 

## Update Studies

* Params that Linkedin allows to update: "university" and "title"

* Same: send info to /addStudies with the modified params. The method is implemented in a way that knows when it's an Update and when it's not.





