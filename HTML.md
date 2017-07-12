Welcome to the Jabverwock wiki!

### HTML tags
#### code blocking
HTML tag make by ruby so that easy to organize html (,css, js) code.

 ```ruby
 
  [exp.1]
  
  html= HTML.new
  head = HEAD.new
  
  title = TITLE.new
  title.content = "This is my first page"
  head.addChild title
  
  body = BODY.new
  c = HEADING.new.contentIs "Hello world" 
  body.addChild c

  html.addChild head
  html.addChild body
  
  
------------------------------------------------------
  
  [exp.2]
  
  def self.header
    head = HEAD.new
    
    title = TITLE.new
    title.content = "This is my first page"
    head.addChild title
    head
  end
  
  def self.bodies
    body = BODY.new
    c = HEADING.new.contentIs "Hello world" 
    body.addChild c
    body
  end

  html= HTML.new
  html.addChildren header, bodies
 ```
>[result] exp.1 and exp.2 express same html.
>>```
<html>
	<head>
		<title>This is my first page</title>
  </head>
  <body>
		<h1>Hello world</h1>
  </body>
</html>
```


#### Headiing
