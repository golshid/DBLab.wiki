`Question` Get the title and release year for all Spanish language films released before 2000.
> Select title, release_year <br> From films <br> Where release_year < 2000 <br> And language = 'Spanish'
<br> 

`Question` Get all details for Spanish language films released after 2000.
> Select * <br> From films <br> Where release_year > 2000 <br> And language = 'Spanish'
<br>

`Question` Get the title and release year for films released in the 90s.
> Select title, release_year <br> From films <br> Where release_year >= 1990 <br>  And release_year < 2000
<br>