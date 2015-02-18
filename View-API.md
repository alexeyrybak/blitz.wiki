## load($body)

`Load()` just loads template body from variable:

```php
$T = new blitz();
$T->load('Have a lot of {{ $what}}!');
$T->display(array('what' => 'fun'));
```

## set($vars)

Set variables or complex iteration data into the current context. Set accepts mixed $vars that represent internal iteration state: when it's array - it's interpreted as list.

```php
$T = new Blitz();
$T->load("{{ BEGIN characters }} {{ \$_num }}. {{ \$name }} {{ if(\$rip,'[R.I.P.]') }}\n{{ END characters}}");

$data = array(
    'characters' => array(
        array('name' => 'The Dude'),
        array('name' => 'Walter Sobchak'),
        array('name' => 'Donny', 'rip' => TRUE), // RIP, Donny
        array('name' => 'Maude Lebowski'),
        array('name' => 'The Big Lebowski'),
        array('name' => 'Brandt'),
        array('name' => 'Jesus Quintana'),
    )
);

$T->set($data);
$T->display();
```

This code outputs:

```
 1. The Dude
 2. Walter Sobchak
 3. Donny [R.I.P.]
 4. Maude Lebowski
 5. The Big Lebowski
 6. Brandt
 7. Jesus Quintana
```

If you want to render the whole template several times - there should be an array at the most upper level:

```php
$T = new Blitz();
$T->load("Hello {{ \$name }}!\n");
$T->set(
    array(
        0 => array('name' => 'dude'),
        1 => array('name' => 'world')
    )
);
$T->display();
```

this code outputs:

```
Hello dude!
Hello world!
```

## parse([$vars])

`Parse()` method sets $vars and returns rendered template as string. Vars structure has the same semantics as for `set()`. You can just say `echo $T->parse($vars)` instead of `$T->set($vars)` and `$T->display()` in previous example. 

## display([$vars])

`Display()` method sets `$vars` and outputs rendered template. Vars structure has the same semantics as for `set()`. You can just say `$T->display($vars)` instead of `$T->set($vars)` and `$T->display()` in previous example. 

## block($path, $vars [, $iterate_nonexistant = FALSE])

`Block()` populates context `$path` with `$vars`. When `$iterate_nonexistant` is TRUE `block()` will not check if this `$path` is valid (this may be useful for complex templates with includes). main.tpl:

```
{{ $question }}
{{ BEGIN answers }}
- {{ $text }}
{{ END}}
```

php code:

```php
$T = new Blitz('ex3.tpl');
$T->display(
    array(
        'question' => 'Do I make myself clear, Lebowski?',
        'answers' => array(
            0 => array('text' => 'Yes'),
            1 => array('text' => 'No'),
            2 => array('text' => 'Sorry, I wasn\'t listening'),
        )
    )
);
```

this code outputs:

```
Do I make myself clear, Lebowski?
- Yes
- No
- Sorry, I wasn't listening
```

## fetch($path, $vars)

`Fetch()` method outputs context `$path` rendered with `$vars`. Example (TODO)

## include($filename, $vars)

In some cases you need to include a template from your PHP-code. This happens quite rarely and basically it's a bad style cause this increases template controller/code coupling, but if you need to do this without creating Blitz instance - you can use `include()` method. Consider this php code:

```php
class View extends Blitz {
    var $news = array();

    function View($tmpl_name) {
        return parent::Blitz($tmpl_name);   
    }
    
    function setNews($data) {
        $this->news = $data;
    }
    
    function showNewsList() {
        $result = '';
        foreach ($this->news as $i_news) {
            $result .= $this->include('news_list_item.tpl', $i_news);
        }
        return $result;
    }
}
```

Here `showNewsList()` method gets the result of `news_list_item.tpl` template execution, passing news data into included template. Blitz supports context iteration when you include template with contexts:

```php
$T = new Blitz();
$T->load('{{ include("include_ctx.tpl") }}');

$i = 0;
while ($i<5) {
    $T->block('/test1', array('var' => $i), TRUE);
    $T->block('/test2', array('var' => $i + 1), TRUE);
    $i++;
}

echo $T->parse();
```

include_ctx.tpl:

```
test1: {{ begin test1 }} v1={{ $var }} {{ end }}
test2: {{ begin test2 }} v2={{ $var }} {{ end }}
```

output:

```
test1:  v1=0  v1=1  v1=2  v1=3  v1=4 
test2:  v2=1  v2=2  v2=3  v2=4  v2=5
```

Note that we used an additional 3rd parameter in block method. This parameter tells blitz to iterate /test1 and /test2 blocks without any check if corresponding context exists. Include is processed at the execution stage, that's why Blitz knows nothing about included templates structure when setting varibles or iterating contexts. 

## clean(), cleanGlobals()

`Clean()` method just cleans-up all template iterations and sets the template in the initial stage as if it was just created:

```php
$T = new Blitz();
$T->load('{{ IF question }}
{{ BEGIN question }}Who the fuck are the {{ $name }}? {{ END question }}
{{ ELSE }}
empty
{{ END }}');

$T->set(array('question' => array('name' => 'Knutsens')));
$T->display();

var_dump($T->getIterations());

$T->clean();
var_dump($T->getIterations());

$T->display();
```

This code outputs:

```
Who the fuck are the Knutsens?
array(1) {
  [0]=>
  array(1) {
    ["question"]=>
    array(1) {
      ["name"]=>
      string(8) "Knutsens"
    }
  }
}
array(0) {
}
empty
```

`CleanGlobals()` is the same but cleans globals, not iteration data. 

## setGlobals($global_vars), getGlobals()

`getGlobals()` returns globals hash array, `setGlobals($global_vars)` - adds `$global_vars` to the global variables hash:

```php
$body = '
It\'s like what {{ $local }} said...
It\'s like what {{ $global }} said...
{{ BEGIN context }}
    It\'s like what {{ $local }} said...
    It\'s like what {{ $global }} said...
{{ END context }}
';

$T = new Blitz();
$T->load($body);
$T->set(array('local' => 'Lennon'));
$T->setGlobals(array('global' => 'Lenin'));
$T->block('context', array('local' => 'Lenin'));
$T->display();
var_dump($T->getGlobals());
var_dump($T->getIterations());
```

This code outputs:
```
It's like what Lennon said...
It's like what Lenin said...
    It's like what Lenin said...
    It's like what Lenin said...
array(1) {
  ["global"]=>
  string(5) "Lenin"
}
array(1) {
  [0]=>
  array(2) {
    ["local"]=>
    string(6) "Lennon"
    ["context"]=>
    array(1) {
      [0]=>
      array(1) {
        ["local"]=>
        string(5) "Lenin"
      }
    }
  }
}
```

Please remember that usually you don't need to pass local variables to every block - you can just use "scope lookups" with `blitz.scope_lookup_limit` and varibles from parent blocks will be visible in inner blocks. Here `$local` is passed to "/context" just because we needed this variable to have different values in the root "/" and "/context". 

## hasContext($path)

This method just checks if the context exists or not and returns TRUE/FALSE correspondingly.

```php
$body = '{{ BEGIN walter }} I don\'t roll on Shabbos {{ END }}';

$T = new Blitz();
$T->load($body);

var_dump($T->hasContext('walter'));
var_dump($T->hasContext('donny'));
```

This code outputs:

```
bool(true)
bool(false)
```

## context($path)

TODO

## iterate($path [, $iterate_nonexistant])

TODO

## getContext()

TODO

## getStruct()

`getStruct()` - returns template structure as an array of available paths.