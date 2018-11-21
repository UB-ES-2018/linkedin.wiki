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



