# Sprint 5

## Update Comment(s) of a publication

~~~

{
	"mainText":"My first Comment",
	"date":"2018-07-20"
"user":${appUser}
}

~~~

**Send to**: http://localhost:8080/users/addComment{id} (where "id" is the "id" of the Publication

## Get sorted publications
 - Returns List<Publications> sorted
 - It's a get, just:

**Send to**: http://localhost:8080/users/getSortedPubli

## Search engine

 - Uses Levenshtein distance to find the best match
 - Every user has their last search stored (as a List<AppUser> where the first one is the user with LESS dist.) after a POST from front like this:
~~~
{"search":"BlaiRas"}
~~~

**Send to**: http://localhost:8080/users/search

## Add Friends

 - It's a list. Send:

~~~

{"list":["joan.perez@gmail.com","marti.jimenez@outlook.com"]}

~~~

 - It works if it's and update too or if it's just one email.
 - We check if the email is already stored or if the email is the email of the user itself.

**Send to**: http://localhost:8080/users/addFriends (It's also stored in appUser)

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

 - Send a Job Experience (modified) and the index of the Job Experience:

~~~

{
	"index":0,
	"title":"CEO",
	"beginYear":"2010",
	"company_Name":"Google"
}

~~~

**Send to**: http://localhost:8080/users/updateJobExperience

## Update Studies

- Send a Study (modified) and his index:

~~~

{
	"index":1,
    "title": "Enginieria Informatica",
    "university": "UB",
    "mark": 0,
    "comment": null,
    "beginYear": 2,
    "endYear": 1
}

~~~

**Send to**: http://localhost:8080/users/updateStudies





