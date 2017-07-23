# basic rule
1. HTML class include css class.  
2. if HTML class pressed,   
css is insert in head tag so that you should 'addchild head'.  

 ```ruby
  def self.header
    head = HEAD.new
    
    title = TITLE.new
    title.content = "This is my first page"
    head.addChild title

    head
  end
  
  def self.bodier
    body = BODY.new    
    heading = HEADING.new(1).contentIs "Home page"
    heading.css.color("green")
    
    body.addChild heading
    
    body
  end
  
  html= HTML.new
  
  #html.addChild header
  html.addChild bodier

 ```
>[result] css is not exported
>>```
>><html>
>>	<body>
>>		<h1>Home page</h1>
>>	</body>
>></html>
>>```

 ```ruby
  def self.header
    head = HEAD.new
    
    title = TITLE.new
    title.content = "This is my first page"
    head.addChild title

    head
  end
  
  def self.bodier
    body = BODY.new    
    heading = HEADING.new(1).contentIs "Home page"
    heading.css.color("green")
    
    body.addChild heading
    
    body
  end
  
  html= HTML.new
  
  html.addChild header <===
  html.addChild bodier

 ```
>[result] css(style tag) exported
>>```
>><html>
>>	<head>
>>		<title>This is my first page</title>
>>		<style>
>>			h1 {
>>				color: green;
>>			}
>>		</style>
>>	</head>
>>	<body>
>>		<h1>Home page</h1>
>>	</body>
>></html>
>>```


# css class format
## name

CSS.new (name)
*__name__* : string or symbol, css name 

 ```ruby
CSS.new "head"

or

CSS.new :head
 ```
>[result]
>>```
>> head{}
>>```
