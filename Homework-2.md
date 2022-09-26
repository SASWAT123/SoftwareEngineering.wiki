Implementation of the **Num** and **Sym** classes and the associated test cases.<br/>

```java
    @Test
    public void theTest()
    {
        String the = "the";
        assertTrue(Util.oo(the), true);
    }
```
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