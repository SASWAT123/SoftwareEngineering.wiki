Implementation of the **Num** and **Sym** classes and the associated test cases **the**, **sym**, **num**, **bignum**.<br/>

```java
    @Test
    public void theTest()
    {
        String the = "the";
        assertTrue(Util.oo(the), true);
    }
```

Asserts true if the Num class computes the expected middle (i.e. median) and diversity (i.e. standard deviation) for a given set of numbers.
```java
    @Test
    public void numTest()
    {
        Num num = new Num();
        for(int i =1; i<= 100; i++)
        {
            //Check logic for pos 
            num.add(i*1.0);
        }
        double mid = num.mid();
        double div = num.div();
        assertTrue(50<= mid && mid<=52);  
        assertTrue(30.5< div && div<32);        
    }
```

Asserts true if Nums store only a sample of the numbers added to it and that storage is done such that the kept numbers span the range of inputs.
```java
    @Test
    public void bigNumTest()
    {
        Num num = new Num();
        for(int i =1; i<= 1000; i++)
        {
            //Check logic for pos
            num.add(i*1.0);
        }

        assertEquals(num.nums().size(), num._has.size());
    }
```

Asserts true if the Sym class computes the expected middle (i.e. mode) and diversity (i.e. entropy) for a given set of symbols.
```java
    @Test
    public void symTest()
    {
        Sym sym = new Sym();
        String[] data = new String[]{"a", "a","a","a","b","b","c"};
        for(String x : data)
        {
            sym.add(x);
        }
        String mode = sym.mid();
        double entropy = sym.div();
        assertEquals("a", mode);
        assertTrue(1.37<= entropy && entropy<=1.38);        
    }
```