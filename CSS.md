# Class CSS
1. HTML class include css class.  
  * css infulence HTML tag atrribute, id, name, and so on.  
2. if HTML class pressed,   
   css is insert in head tag so that you should 'add (child | member) head'.  
3. import css class as variable.   
   *  when css imported, tag attribute is ignore.  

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
  
  #html.addChild header  <===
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
   ***
  end
  
  def self.bodier
   ***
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

# method
## initilize (name)
*__name__* : string or symbol, css name 

 ```ruby
CSS.new "head"

or

CSS.new :head
 ```
>[result]
>>```
>> head{...}
>>```

## defualt name rule
css defualt name is depended on HTML class.

 ```ruby
  def self.header
   ***
  end

  def self.bodier
    ***
	
	heading = HEADING.new(1).contentIs "Home page"
    heading.css.color("green")

    heading2 = HEADING.new(2).attr(:id__test).contentIs "About page"
    heading2.css.color "blue"

    heading3 = HEADING.new(3).attr(:id__test, :cls__sample).contentIs "Contact page"
    heading3.css.color "white"
    
    body.addChildren heading, heading2, heading3
	
	***
  end

  ***

 ```
>[result]
>>```
>>		<style>
>>			h1 {
>>				color: green;
>>			}
>>			h2 #test {
>>				color: blue;
>>			}
>>			h3 #test .sample {
>>				color: white;
>>			}
>>		</style>
>>```


## combination selector
### addMembers
### addChildren

```ruby
  def self.header
	***
  end
  
  def self.bodier
    
    body = BODY.new    
    heading = HEADING.new(1).contentIs "This text is addMembers"
    heading.attr(:id, "example1")

    ## css selector -> addMembers
    c1 = CSS.new("ss").addMembers "tt","gg"
    c1.color "red"
    heading.addCss c1
    
    head2 = HEADING.new(2).contentIs "This text is addChildren"
    head2.attr(:id, "example2")

    ## css selector -> addChildren
    c2 = CSS.new("").addChildren "tt", "gg"
    c2.color "blue"
    head2.addCss c2
    
    body.addChildren heading, head2    
    body
  end
  
  ***
  
 ```
>[result]
>>```
>>		<style>
>>			ss,tt,gg {
>>				color: red;
>>			}
>>			tt gg {
>>				color: blue;
>>			}
>>		</style>
>>```
    


## name
set name of css.
but, css class require name at initilizing.
if you want to use name method, write like following code.

 ```ruby
      c = CSS.new ""
      c.name = "head"
      c.font_size = 10
 ```
>[result]
>>```
>>head {\nfont-size: 10;}"
>>```





	
## addCss (css)
import css class to HTML classes.  
*__css__* : css class

if you use addCss method, defualt name rule does not apply.
At following code, css name is only inflence css class id, :id__example1.

 ```ruby
  def self.header
   ***
  end
    
  def self.bodier
    body = BODY.new    
    heading = HEADING.new(1).contentIs "This text is red"
    heading.attr(:id, "example1")
    body.addChild heading
    body
  end
  
  html= HTML.new.attr(:id__example2)
  
  c = CSS.new(:id__example1).color "blue"
  html.addCss c
  
  html.addChildren header, bodier
  
 ```
>[result]
>>```
>><html id="example2">
>>	<head>
>>		<title>This is my first page</title>
>>		<style>
>>			#example1 {
>>				color: blue;
>>			}
>>		</style>
>>	</head>
>>	<body>
>>		<h1 id="example1">This text is red</h1>
>>	</body>
>></html>
>>```


## dup
## dupName
## css properties
css property is method.

