# Template

Template is a static class, and init in framework's initialization.

## Quick
##### 1.Pass parameters
```php
template::assign('name', $name);
```

##### 2.Display template
```php
template::display('folder/index'); // template file is: /template/folder/index.tpl.php
``` 

## Config
- path : (string) default is project's root path 
- dir : (string) template folder's name, default "template" 
- vars : (array) global variables, like title / website's name 
- callback : (array) callback functions 
  - display : (function) display callback 