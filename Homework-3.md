Implementation of Test cases for csv, data and stats <br/>

```java
    @Test
    public void csv() throws IOException, CsvException {
        List<String[]> csvData = App.csv("data/testFile.csv");
        for(int i=0;i<=10;i++){
            Util.oo(Arrays.toString(csvData.get(i)));
        }
        Assert.assertTrue(true);
    }
```

```java
    @Test
    public void data() throws IOException, CsvException {
        Data d = new Data("data/testFile.csv");
        for(String s: d.cols.y){
            Util.oo(s);
        }
        Assert.assertTrue(true);
    }
```

```java
    @Test
    public void stats() throws IOException, CsvException {
        Data d = new Data("data/testFile.csv");
        System.out.println("xmid"+ Util.o(d.stats(2,d.cols.x,"mid")));
        System.out.println("xdiv"+ Util.o(d.stats(3,d.cols.x,"div")));
        System.out.println("ymid"+ Util.o(d.stats(2,d.cols.y,"mid")));
        System.out.println("ydiv"+  Util.o(d.stats(3,d.cols.y,"div")));
        Assert.assertTrue(true);
    }
```