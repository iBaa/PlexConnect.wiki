## Syntax:
```sh
{{command(param:param:...)}}
```

### Section 1: defining the source

```sh
ADDXML(path:id)
```
- load additional PMS XML as source for current aTV XML

### Section 2: modifying XML tree

```sh
COPY(tag:key:default:convTable)
```
- copies the aTV XML subtree to match the number of occurrences of 'tag' in PMS XML.
- optional `key:default:convTable` to en-/disable the copy process.

```sh
CUT(key:default:convTable)
```
- cuts the aTV XML subtree
- `key:default:convTable` to en-/disable the cut.

### Section 3: modifying XML elements
```sh
VAL(key:default:convTable)
```

```sh
EVAL(key:default:math:format)
```

```sh
SETTING(opt)
```
- access aTV setting
- example: opt=`'movieview'`

```sh
ADDPATH(key:default)
```

```sh
MEDIAPATH(tag)
```

```sh
URL(tag)
```

```sh
MEDIAURL(tag)
```

```sh
IMAGEURL(tag)
```

```sh
BIGIMAGEURL(tag)
```

```sh
ADDR_PMS()
```
- returns host address of PMS, ie. '192.168.178.20:32400'

```sh
episodestring(key:default:key:default:key:default)
```
- short for S{{EVAL(key:00::&col02d)}}E{{EVAL(key:00::&col02d)}}_{{VAL(key:default)}}

```sh
getPath() - do not use. use ADDPATH() instead
```

```sh
getDurationString
```

### Parameters
```sh
tag
```
- node named 'tag'
- tag = `tag` `path/tag` `/path/tag` `@XML/path/key`

```sh
key
```
- value of the given key in PMS XML
- key = `key` `path/key` `/path/key` `@XML/path/key`

```sh
convTable
```
- convTable = `old=new|old=new|...`

```sh
math
```
- mathematical function f(x)
- math = `min(x,5)`

```sh
format
```
- see string.format()

### Special Characters

XML escape characters
```
&quot; "
&apos; '
&lt; <
&gt; >
&amp; &
```

PlexConnect escape characters
```
&col; :  - colon
&ocb; {  - opening curly brace
&ccb; }  - closeing curly brace
```