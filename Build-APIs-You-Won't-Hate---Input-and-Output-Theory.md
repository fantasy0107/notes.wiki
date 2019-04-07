# Requests

1. Define headers
1. Define Body in appropriate format
    
# Response

# Supporting Formats
> Picking what formats to support is hard, but there are a few easy wins to make early on.

## No Form Data

## JSON and XML

# Content Structure

## JSON-API

### 優點
1. 一致 - 有相同的結構
### 缺點
1. 當只有一筆資料時很奇怪
1. 令人困惑
```
{
"posts": [{
		"id": "1",
		"title": "Rails is Omakase"
	}]
}

```
## Twitter-style
### 優點
1. 最小化
1. 幾乎每個框架都可以理解
### 缺點
1. 沒有空間給pagination或其他

### resource
```
{
	"name": "Hulk Hogan",
	"id": "100002"
}
```

### collection
```
[
	{
		"name": "Hulk Hogan",
		"id": "100002"
	},
	{
		"name": "Mick Foley",
		"id": "100003"
	}
]

```

##　Facebook-style
### 優點
1. 有空間給pagination或其他
1. 額外的 namesapce 有簡單的回傳
### 缺點
1. 單一東西也可以有 metadata 藉由嵌入進資源

### resource 
```
{
	"name": "Hulk Hogan",
	"id": "100002"
}
```
### collection 
```
{
	"data": [
		{
			"name": "Hulk Hogan",
			"id": "100002"
		},
		{
			"name": "Mick Foley",
			"id": "100003"
		}
	]
}
```


##　Much Namespace, Nice Output
## 優點

## 缺點

### resource
```
{
	"data": {
		"name": "Phil Sturgeon",
		"id": "511501255"
	}
}
```
### collection
```
{
	"data": [
		{
			"name": "Hulk Hogan",
			"id": "100002"
		},
		{
			"name": "Mick Foley",
			"id": "100003"
		}
	]
}

```