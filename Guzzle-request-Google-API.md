> laravel 預設就有裝

# 安裝
```
composer require google/apiclient:^2.0
```

# keyword
```
token/access token  
expire time  
refresh token
scope
```

# 前置
1. [google cloud platform 控制台](https://console.cloud.google.com/home/dashboard)
2. 專案是否有啟用 API ex: photo api
3. 這個 API 可以用 憑證 還是 API金鑰
4. refresh token ? google 的不會過期 
5. 相關 API 文件 - 知道需要傳過去和回傳的格式是什麼 ex: [PHOTO API 回傳格式](https://developers.google.com/photos/library/reference/rest/v1/albums/list)
6. [收費](https://cloud.google.com/compute/pricing) 

# google php client 相關需要用到的
```
//用 refresh token 去更新 access token
$client->refreshToken($googleClientToken['refresh_token']);

// 取得 accessToken 可能會沒有 refresh_token
$client->getAccessToken()
```


# 參考資料
1. [Photos Library API Endpoints](https://developers.google.com/photos/library/reference/rest/) 
1. [Google Client Services](https://github.com/google/google-api-php-client-services)
1. [invalid_grant](https://stackoverflow.com/questions/26724003/using-refresh-token-exception-error-invalid-grant)
1. [範例](https://developers.google.com/api-client-library/php/auth/web-app)
1. [和socialite 一起使用](https://laravel-news.com/google-api-socialite)
1. [使用 server API keys](https://developers.google.com/api-client-library/php/auth/api-keys)  
1. [guzzle 連線](http://docs.guzzlephp.org/en/stable/request-options.html#body)  
google developer 控制台 - 憑證在哪個專案底下要看那個專案有開啟哪些 API 那些 API才能用

## [The Google Auth server issued Refresh tokens never expire](https://stackoverflow.com/questions/8953983/do-google-refresh-tokens-expire)
```
The Google Auth server issued Refresh tokens never expire — that's the whole point of the refresh
tokens. The refresh token will expire (or I should say become unauthorized) when the user revokes 
access to your application.
```


# 範例
## [新增 updatetoken](https://developers.google.com/photos/library/guides/upload-media)
> 上傳檔案後會回傳這個讓你可以透過 updatetoken 去操作相片



```
...         
        $goooglePhotoUploadUrl = 'https://photoslibrary.googleapis.com/v1/uploads';
        $guzzleClient = new Client;
		
        // 取得 binary file
        $fileRealPath = $file->getRealPath();
        $content = file_get_contents($fileRealPath);

        // request for google updatetoken
        $res = $guzzleClient->request(
            'POST',
            $goooglePhotoUploadUrl,
            [
                'headers' => [
                    'Content-type' => 'application/octet-stream',
                    'X-Goog-Upload-File-Name'     => 'test.jpeg',
                    'X-Goog-Upload-Protocol'      => 'raw',
                    'Authorization' => $dodoGconfig['token_type'].' '.$dodoGconfig['access_token']
                ],
                'body' => $content

            ]
        );

        $updateToken = $res->getBody()->getContents();
        dd($updateToken);
...
```

## [新增相簿](https://developers.google.com/photos/library/reference/rest/v1/albums/create)

```
...
$time = time();
$res = $guzzleClient->request(
            'POST',
            $goooglePhotoCreateAlbumUrl,
            [
                'headers' => [
                    'Content-type' => 'application/octet-stream',
                    'Authorization' => $dodoGconfig['token_type'].' '.$dodoGconfig['access_token']
                ],
                'json' => [
                    'album' => [
                        'title' => "$time"
                    ]
                ]

            ]
        );
...
```

## [將相片丟到相簿](https://developers.google.com/photos/library/guides/upload-media)
```
...
$googlePathToUploadUrl = 'https://photoslibrary.googleapis.com/v1/mediaItems:batchCreate';

        $res = $guzzleClient->request(
            'POST',
            $googlePathToUploadUrl,
            [
                'headers' => [
                    'Content-type' => 'application/json',
                    'Authorization' => $dodoGconfig['token_type'].' '.$dodoGconfig['access_token']
                ],
                'json' => [
                    'albumId' => $albumId,
                    'newMediaItems' => [
                        [
                            'description' => 'fromLaravel',
                            'simpleMediaItem' => [
                                'uploadToken' => $updateToken
                            ]
                        ]
                    ]

                ]

            ]
        );
...
```

# 問題
1. 手動建立的相簿不能透過 API 加相片進去 但 API 建立的相簿卻可以加相片進去