# API
## return code
- 0:succeed
- big than 0: failed, error message will be put into msg field

## Latest Simulations
```
url: http://xxx.xxx.com/simulationslist/latest/<page_size>/<page_offset>
method:GET
paramenter:
1. page_size --> one page size
2. page_offset --> page number
return:
{
  code:0
  data:[{'title':'xxxx', 'pub_date':'2018-09-20'},{}],
  msg:'succeed'
}
```

## Most popular Simulations
```
url: http://xxx.xxx.com/simulationslist/popular/<page_size>/<page_offset>
method:GET
paramenter:
1. page_size --> one page size
2. page_offset --> page number
```

## Simulations list
```
url: http://xxx.xxx.com/simulationslist/all/<page_size>/<page_offset>
method:GET
paramenter:
1. page_size --> one page size
2. page_offset --> page number
```

## Simulations Detail
```
url: http://xxx.xxx.com/simulations/<simulations_id>
method:GET
paramenter:
1. simulations_id --> simulations id
```

## Download Simulations
```
url: http://xxx.xxx.com/simulations/download/<simulations_id>
method:POST
paramenter:
1. simulations_id --> simulations id
post paramenter:
1. email 
```