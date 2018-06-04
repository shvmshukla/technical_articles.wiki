**Iterating over HashMap:**

1.
 `Iterator<Map.Entry<Character,Integer>> itr= hmap.entrySet().iterator();`
 
 `while(itr.hasNext())`

 `{`

  `Map.Entry<Character,Integer> entry= itr.next();`

  `System.out.println(entry.getKey()+" "+entry.getValue()) ;`

 `}`

2.
` for (Map.Entry<Character,Integer> entry : hmap.entrySet()) `

    `{`

       `System.out.println("Key = " + entry.getKey() + ", Value = " + entry.getValue()); `

    `}`