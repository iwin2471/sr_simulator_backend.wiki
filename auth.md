# restful docs auth

* POST /auth/signup: User signup

> Params

    id : User's ID [String]

    passwd : User's   Password [String]

    ncik_name: user nick name [String]

> Response

    HTTP 200 : send User id and token

    HTTP 400 : vaildate error u missing some param 

    HTTP 409 : already exist

    HTTP 412 : u send something wrong param

> Response example

    HTTP 200
    {
      "id": "iwin247",
      "nick_name": "iwin247",
      "token": "UF6KpVDBlF1HI0CnmQXlGRBVwJkBrQgh980aSMMR4WaSJB8"
    }

    HTTP 400 409 412

    {
      "message": "already exist" or "conflict" or "somthing wrong params"
    }
***

* GET /auth/signin: User signin

> Params

    id : User's ID [String]

    passwd : User's   Password [String]

> Response

    HTTP 200 : send User id and token

    HTTP 400 : vaildate error u missing some param 

    HTTP 412 : u send something wrong param

> Response example

    HTTP 200
    {
      "id": "iwin247",
      "nick_name": "iwin247",
      "token": "UF6KpVDBlF1HI0CnmQXlGRBVwJkBrQgh980aSMMR4WaSJB8"
    }

    HTTP 400 409 412

    {
      "message": "already exist" or "conflict" or "somthing wrong params"
    }
