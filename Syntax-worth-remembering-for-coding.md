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

**Comparator Interface**
`Comparator<Integer> comparator = new Comparator<Integer>() {`

        `@Override`
        `public int compare(Integer o1, Integer o2) {`
            `//return o2.compareTo(o1);`
            `if(o2>o1)`
                `return 1;`
            `if(o2<o1)`
                `return -1;`
            `return 0;`
        `}`
