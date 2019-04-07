[Apiary](https://app.apiary.io/)  
[Apiary Blueprint](https://github.com/apiaryio/api-blueprint/blob/master/API%20Blueprint%20Specification.md#def-model-section)  

1. 所有符號都要靠最左
2. 支援 API Blueprint 和 Swagger
3. 要縮排

## Metadata, API Name & Description
一定要有 FORMAT 關鍵字  

```
FORMAT: 1A  

# Polls (Api文件名稱)
## Resource (資源)
### Get/Post/Patch/Delete 動作
+ 回應

+ Parameters
    + question_id (required, Number, `1`) ... 提問的編號。
```



```
## Question Collection [/questions]
```

# 範例







# 範本


```
前置
# dodog
## Questions Collection [/questions] 
```

## Get
```

### List All Questions [GET] 
+ Response 200 (application/json)
        [
            {
                "question": "Favourite programming language?",
                "published_at": "2015-08-05T08:40:51.620Z",
                "choices": [
                    {
                        "choice": "Swift",
                        "votes": 2048
                    }, {
                        "choice": "Python",
                        "votes": 1024
                    }, {
                        "choice": "Objective-C",
                        "votes": 512
                    }, {
                        "choice": "Ruby",
                        "votes": 256
                    }, {
                        "choice": "PHP",
                        "votes": 987
                    }
                ]
            }
        ]
```
## Post
```
### Create a New Question [POST]

You may create your own question using this action. It takes a JSON
object containing a question and a collection of answers in the
form of choices.

+ Request (application/json)

        {
            "question": "Favourite programming language?",
            "choices": [
                "Swift",
                "Python",
                "Objective-C",
                "Ruby"
            ]
        }

+ Response 201 (application/json)

    + Headers

            Location: /questions/2

    + Body

            {
                "question": "Favourite programming language?",
                "published_at": "2015-08-05T08:40:51.620Z",
                "choices": [
                    {
                        "choice": "Swift",
                        "votes": 0
                    }, {
                        "choice": "Python",
                        "votes": 0
                    }, {
                        "choice": "Objective-C",
                        "votes": 0
                    }, {
                        "choice": "Ruby",
                        "votes": 0
                    }
                ]
            }
```

## Patch
```
## User [/users/{id}]
### Update a User [POST]
+ Request (application/json)

        {
            "id": 1,
            "fname": "Pandurang",
            "lname": "Patil",
            "email": "pandurangpatil@email.com"
        }

+ Response 200 (application/json)

        {
            "id": 1,
            "fname": "Pandurang",
            "lname": "Patil",
            "email": "pandurangpatil@email.com"
        }

+ Response 401 (application/json)

        {
            "error": "error.unauthorized"
        }

```

## Delete