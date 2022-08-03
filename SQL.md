### heroとminderrankingを結合する
```
select * from minderranking left outer join hero on minderranking.heroid = hero.id 
where minderranking.invalid = false 
order by minderranking.minderrankingheroname 
```
### heroとdecktrackermappingを結合する
```
select * from hero left outer join decktrackerheronamemapping 
　on hero.id = decktrackerheronamemapping.heroid order by hero.name 
```

### decktrackermappingが紐づいていないheroを抽出する
```
select * from (select * from hero left outer join decktrackerheronamemapping 
　on hero.id = decktrackerheronamemapping.heroid order by hero.name) as foo
　where heroid is null
```
