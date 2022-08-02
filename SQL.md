### heroとminderrankingを結合する
```
select * from minderranking left outer join hero on minderranking.heroid = hero.id 
where minderranking.invalid = false 
order by minderranking.minderrankingheroname 
```
