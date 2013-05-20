## Syntax:
```sh
{{command(param:param:...)}}
```

### Section 1: modifying XML tree

```sh
COPY(tag:key:default:convTable)
```
- copies the aTV XML subtree to match the number of occurrences of 'tag' in PMS XML.\n
- optional key:default:convTable en-/disable the process.

```sh
CUT(key:default:convTable)
```
- cuts the aTV XML subtree



### Section 2: (modifying XML elements)
```sh
VAL(key:default:convTable)
```
```sh
EVAL(key:default:math:format)
```
```sh
ADDPATH(key:default)
```
```sh
MEDIAPATH(tag)
```
```sh
ADDR_PMS()
```
- returns host address of PMS, ie. '192.168.178.20:32400'

```sh
episodestring(key:default:key:default:key:default)
```
- short for S{{EVAL(key:00::&col02d)}}E{{EVAL(key:00::&col02d)}}_{{VAL(key:default)}}


### Parameters
```sh
convTable: old=new|old=new|...
```
```sh
math: mathematical function f(x)
```
```sh
format: see string.format()
```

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