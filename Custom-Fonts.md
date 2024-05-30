here we will talk about custom fonts.

custom fonts are json files like premade fonts. there are two types of fonts:

1.Custom: Has a custom function for generation. !MAY CONTAIN MALICIOUS CODE!

2.Mapping: Has a mapping for character replacement.

heres an example of an example alphabet font. that uses mappings:
`{
 "type": "mapping"
 "mapping": {"a":"e","b":"x","c":"a","d":"m","e":"p","f":"l","g":"e","h":"e","i":"x","j":"a","k":"m","l":"p","m":"l","n":"e","o":"x","p":"a","q":"m","r":"l","s":"e","t":"e","u":"x","v":"a","w":"m","x":"l","y":"p","z":"l","A":"E","B":"X","C":"A","D":"M","E":"P","F":"L","G":"E","H":"E","I":"X","J":"A","K":"M","L":"P","M":"L","N":"E","O":"X","P":"A","Q":"M","R":"L","S":"E","T":"E","U":"X","V":"A","W":"M","X":"L","Y":"P","Z":"L"}
}`

and an example of an example alphabet font that uses a custom function:
`{
 "type": "custom",
 "functionString": "function generateMappedText(e){let l={a:'e',b:'x',c:'a',d:'m',e:'p',f:'l',g:'e',h:'e',i:'x',j:'a',k:'m',l:'p',m:'l',n:'e',o:'x',p:'a',q:'m',r:'l',s:'e',t:'e',u:'x',v:'a',w:'m',x:'l',y:'p',z:'l',A:'E',B:'X',C:'A',D:'M',E:'P',F:'L',G:'E',H:'E',I:'X',J:'A',K:'M',L:'P',M:'L',N:'E',O:'X',P:'A',Q:'M',R:'L',S:'E',T:'E',U:'X',V:'A',W:'M',X:'L',Y:'P',Z:'L'},t='';for(let a=0;a<e.length;a++){let E=e[a];t+=l[E]||E}return t}"
}`

i dont know why anybody would use theese examples. but if you want to use them. they are saved at:
https://alexidians.github.io/superdiamond-Font-LIB/fonts/examplealphabetmapping.json
https://alexidians.github.io/superdiamond-Font-LIB/fonts/examplealphabetcustom.json
