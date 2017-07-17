# Class

## OL
	<ol></ol>

 ```ruby
  def self.orderedList
    item = %w(item1 item2)
    item.inject([]){ |arr,i|
      t = OL.new.contentIs i
      arr << t      
    }
  end
  
  def self.bodier
    body = BODY.new
    body.addChildren orderedList
    body
  end
  
  html = HTML.new
  html.addChild bodier

 ```
>[result]
>>```
>><html>
>>	<body>
>>		<ol>
>>			item1
>>		</ol>
>>		<ol>
>>			item2
>>		</ol>
>>	</body>
>></html>
>>```


## LI
	<li></li>

 ```ruby

  def self.lists
    item = %w(item1 item2)
    ol = OL.new
    item.each do |i| 
      t = LI.new.contentIs i
      ol.addChild t
    end
    ol
  end

  def self.bodier
    body = BODY.new
    body.addChild lists
    body
  end
  
  html = HTML.new
  html.addChild bodier

 ```
>[result]
>>```
>><html>
>>    <body>
>>	   <ol>
>>	    <li>item1</li>
>>	    <li>item2</li>
>>	   </ol>	
>>    </body>
>></html>
>>```

## UL
<ul></ul>

 ```ruby
  def self.lists
    item = %w(item1 item2)
    item.inject([]){ |arr,i|
      t = LI.new.contentIs i
      arr << t      
    }    
  end
  
  def self.unOrderList
    ol = UL.new.attr(:type__circle)
    ol.addChildren lists
    ol
  end

  def self.bodier
    body = BODY.new
    body.addChild unOrderList
    body
  end
  
  html = HTML.new
  html.addChild bodier

 ```
>[result]
>>```
>><html>
>>	<body>
>>		<ul type="circle">
>>			<li>item1</li>
>>			<li>item2</li>
>>		</ul>
>>	</body>
>></html>
>>```
