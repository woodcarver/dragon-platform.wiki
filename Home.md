# API
## return code
- 0:succeed
- big than 0: failed, error message will be put into msg field

## Latest Simulations
```
url: http://xxx.xxx.com/simulations/list/latest/<page_size>/<page_offset>
method:GET
paramenter:
1. page_size --> one page size
2. page_offset --> page number
return:
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "imf": "imf",
      "kick_ns": "kick",
      "profile": "profile",
      "publish_date": "2018-09-01 10:00:00",
      "q": "q",
      "rh": "rh",
      "rt": "rt",
      "title": "xxx"
    },
    {
      "id": 2,
      "imf": "ss",
      "kick_ns": "s",
      "profile": "sss",
      "publish_date": "2018-09-09 10:00:00",
      "q": "s",
      "rh": "ss",
      "rt": "s",
      "title": "ssss"
    }
  ]
}

```

## Most popular Simulations
```
url: http://xxx.xxx.com/simulations/list/popular/<page_size>/<page_offset>
method:GET
paramenter:
1. page_size --> one page size
2. page_offset --> page number
return:
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "imf": "imf",
      "kick_ns": "kick",
      "profile": "profile",
      "publish_date": "2018-09-01 10:00:00",
      "q": "q",
      "rh": "rh",
      "rt": "rt",
      "title": "xxx"
    },
    {
      "id": 2,
      "imf": "ss",
      "kick_ns": "s",
      "profile": "sss",
      "publish_date": "2018-09-09 10:00:00",
      "q": "s",
      "rh": "ss",
      "rt": "s",
      "title": "ssss"
    }
  ]
}

```

## Simulations list
```
url: http://xxx.xxx.com/simulation/list/all/<page_size>/<page_offset>/<order_by>
method:GET
paramenter:
1. page_size --> one page size
2. page_offset --> page number
3. order_by(selected) --> sorted column
return:
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "imf": "imf",
      "kick_ns": "kick",
      "profile": "profile",
      "publish_date": "2018-09-01 10:00:00",
      "q": "q",
      "rh": "rh",
      "rt": "rt",
      "title": "xxx"
    },
    {
      "id": 2,
      "imf": "ss",
      "kick_ns": "s",
      "profile": "sss",
      "publish_date": "2018-09-09 10:00:00",
      "q": "s",
      "rh": "ss",
      "rt": "s",
      "title": "ssss"
    }
  ]
}

```

## Simulations Detail
```
url: http://xxx.xxx.com/simulations/detail/<simulations_id>
method:GET
paramenter:
1. simulations_id --> simulation id
```

## Download Simulations
```
url: http://xxx.xxx.com/simulations/download/<simulations_id>
method:POST
paramenter:
1. simulations_id --> simulation id
post paramenter:
1. email 
```


## preview
```
url: http://xxx.xxx.com/simulations/preview/<simulations_id>/<time_range>/<stellar_type>/<popular_type>
method:GET
paramenter:
1. simulations_id --> simulation id
return:
{
code: 0,
data: {
create_time: "2018-09-16 00:00:00",
file_name: "x",
id: 1,
kw: "1",
luminosity: "1",
mass: "1",
metallicity: "1",
nbody_time: "x",
temperature: "1"
}
}
```