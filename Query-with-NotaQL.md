## NotaQL Test Transformations

An HBase Table with 3 rows and 2 column family where column family cf2 is optional.

|         | cf1     | cf2 |
| --------|---------|-------|
| r1      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  a  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   b | c &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  a  |
          | 10  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 50 &nbsp;&nbsp;&nbsp;&nbsp;   10| 10  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 90 |
| r2      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  y  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   b | c |
          | 20  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 20 &nbsp;&nbsp;&nbsp;&nbsp;   10| 10 |  
| r3      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  z  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   b | c &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  a  |
          | 30  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 40 &nbsp;&nbsp;&nbsp;&nbsp;   20| 20  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 90 |   
 

#### Query1: Identity Check (Copy Table)
```
OUT._r <- IN._r, OUT.$(IN._c) <- IN._v;
```
Result: Same as input table


#### Query2: Selection and Column-Family Projection
```
IN: IN.b < '20', OUT._r<-IN._r, OUT.$(IN.cf1:_c) <- IN._v;
```
Result: 

|         | cf1     |
| --------|---------|
| r1      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  a  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   b |
          | 10  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 50 &nbsp;&nbsp;&nbsp;&nbsp;   10|
| r2      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  y  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   b |
          | 20  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 20 &nbsp;&nbsp;&nbsp;&nbsp;   10|


#### Query3: Complex Selection and Column Projection
```
IN: !(IN.b < '20') || (IN.x='10' && IN.a <= '5' * IN.b), OUT._r<-IN._r, OUT.a <- IN.a;
```
Result: 

|         | cf1     | cf2 |
| --------|---------|-------|
| r1      | a | a  |
          | 50| 90 |
| r3      |   | a  |
          |   | 90 |   
```text
Remark: a <= 5*b is true iff there is at least one column a (in any column family) and at least one column b (in the same or another column family) so that a<=5*b.
```


#### Query4: Horizontal Aggregation
```
OUT._r <- IN._r, OUT.sum <- SUM(IN.cf1:_v);
```
Result: 

|         | cf1     |
| --------|---------|
| r1      | sum |
          | 70  |
| r2      | sum |
          | 50  |
| r3      | sum |
          | 90  |


#### Query5: Grouping and Vertical Aggregation
```
OUT._r <- IN.cf1:b, OUT.count <- COUNT();
```
Result: 

|         |      |
| --------|---------|
| 10      | count |
          | 2  |
| 20      | count |
          | 1  |


#### Query6: Multi-Vertical Aggregation
```
OUT._r <- 'all', OUT.$(IN._c) <- AVG(IN.cf1:_v);
```
Result: 


|         |                              |
| --------|------------------------------|
| all      | a &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  b  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; y &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; z |
          | 50  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 13.3.. &nbsp;&nbsp;&nbsp;&nbsp;   20 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 20 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 40|


#### Query7: Transposition 1
```
OUT._r <- IN.cf1:_c, OUT.$(IN._r) <- IN._v;
```
Result: 

|         |      |
| --------|---------|
| a      | r1 |
          | 50  |
| b      | r1 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  r2  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   r3 |
          | 10  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 10 &nbsp;&nbsp;&nbsp;&nbsp;   20|
| x      | r1 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  r2  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   r3 |
          | 10  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 20 &nbsp;&nbsp;&nbsp;&nbsp;   30|
| y      | r2 |
          | 20  |
| z      | r3 |
          | 40  |


#### Query8: Transposition 2
```
OUT._r <- IN._r, OUT.$(IN.x) <- IN.b;
```
Result: 

|         |      |
| --------|---------|
| r1      | 10 |
          | 10  |
| r2      | 20 |
          | 10  |
| r3      | 30 |
          | 20  |


#### Query9: Complex Aggregation
```
OUT._r <- IN.cf1:_c, OUT.cf1:x <- SUM(IN.x/(COL_COUNT(IN.cf1)));
```
Result: 

|         |  cf1    |
| --------|---------|
| a      | x |
          | 3.33..  |
| b      | x |
          | 20  |
| x      | x |
          | 20  |
| y      | x |
          | 6.66..  |
| z      | x |
          | 10  |

```text
Remark: The sum of all new x values is equal to the sum of the original x values.
```

#### Query10: Complete Aggregation
```
OUT._r <- 'all', OUT.sum <- SUM(IN._v);
```
Result: 

|         |      |
| --------|---------|
| all      | sum |
          | 430  |


#### Query11: Value Manipulation
```
OUT._r <- IN._r, OUT.$(IN._c?(@ < '30')) <- IN._v + '1';
```
Result: 

|         | cf1     | cf2 |
| --------|---------|-------|
| r1      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  b | c |
          | 11  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 11 | 11 |
| r2      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  y  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   b | c |
          | 21  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 21 &nbsp;&nbsp;&nbsp;&nbsp;   11| 11 |  
| r3      |  b | c |
          |  21 | 21 | 



#### Query12: Drop Projection & Column Absence Check
```
IN: !y, OUT._r <- IN._r, OUT.$(IN._c?(!a)) <- IN._v;
```
Result: 

|         | cf1     | cf2 |
| --------|---------|-------|
| r1      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  b | c |
          | 10  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 10| 10 |
| r3      | x &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  z  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   b | c |
          | 30  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 40 &nbsp;&nbsp;&nbsp;&nbsp;   20| 20 | 
   
```text
Remark: This query will select rows where column y is absent. After that it will drop the column a from the selected rows.
``` 
