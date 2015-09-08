Examples of NotaQL Grammar syntax.

## Table copy with NotaQL (Identity)
```
OUT._r <- IN._r,
OUT.$(IN._c) <- IN._v;
```

## Selection and Projection
```
IN: born > 1950,
OUT._r <- IN._r,
OUT.info:salary <- IN.info:salary;
```
```
IN: born > 1950,
OUT._r <- IN._r,
OUT.salary <- IN.salary;
```
Drop Projection
```
IN: born > 1950,
OUT._r <- IN._r,
OUT.$(IN._c?(!salary)) <- IN._v;
```

## Aggregation
```
OUT._r <- IN.company,
OUT.sal_avg <- AVG(IN.salary);
```
```
OUT._r <- IN._r,
OUT.aggr:pm_sum <- SUM(IN._v);
```
Aggregation with Drop Projection
```
OUT._r <- IN._r,
OUT.aggr:pm_sum <- SUM(IN._v?(!name));
```

## Reverting a graph
```
OUT._r <- IN.children:_c,
OUT.parents:$(IN._r) <- IN._v;
```
Reverting a graph selectively
```
IN: COL_COUNT() >= 2,
OUT._r <- IN.children:_c?(@>10),
OUT.parents:$(IN._r) <- IN._v;
```

## Page-Rank
```
OUT._r <- IN.edges:_c,
OUT.alg.pr <- SUM(IN.pr/(COL_COUNT('edges')));
```

## Breadth first search
```
IN: dist
OUT._r <- IN.edges:_c
OUT.alg:dist <- MIN(IN.dist+1)
```

## Word-count
```
IN: year >= 1950 AND year < 1960
OUT._r <- IN.lyrics.split(' ')
OUT.agg:count <- COUNT()
```

## TF-IDF
Word occurrences per document:
```
OUT._r <- IN._r,
OUT.agg:$(IN._v.split(' ')) <- COUNT()
```
```
OUT._r <- IN._r
OUT.agg:max <- MAX(IN._v?(!max))
```
```
OUT._r <- IN._c?(!max)
OUT.agg:$(IN._r) <- IN._v / max
```