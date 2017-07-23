# method
## caption (str)
*__str__* : string, set table caption

## headerList (arr)
*__arr__* : array, add header list
 ```ruby
      t = JWTable.new
      t.caption "test"
      t.headerList ["name","address","tel"]
 ```
>[result]
>>```
>><table>
>>    <caption>test</caption>
>>    <tr>\n<th></th><th>name</th><th>address</th><th>tel</th>\n</tr>
>></table>
>>```

## addRows (arr)
*__arr__* : array, add row data

 ```ruby
	t = JWTable.new
	t.caption "test"
	t.addRows ["line1", "shi", "tokyo", "03000000"]
     
 ```
>[result]
>>```
>><table>
>>    <caption>test</caption>
>>    <tr>\n<td>line1</td><td>shi</td><td>tokyo</td><td>03000000</td>\n</tr>
>></table>
>>```


# class
## Table



