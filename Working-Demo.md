### Partial Java Code Sample
```java
List <Game> allGames = gameMapper.getAllGamesByLeague(league);
for (Game game : allGames) {
    game.getTeam1().setGame(game);
    game.getTeam2().setGame(game);
}
Collections.sort(allGames, new GameComparator());
```

<p align="center">
<img width="350" height="400" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/partial-screenshot.png">
</p>


### Complete Java Code Sample
```java
private boolean isValidUntil ( Until annotation) {
    if (annotation != null ) {
        double annotationVersion = annotation.value();
        if (annotationVersion <= version) {
            return false ;
        }
    }
    return true;
}
```

<p align="center">
<img width="400" height="450" src="https://github.com/deeppda-icse23/DeepPDA/blob/main/figures/complete-screenshot.png">
</p>