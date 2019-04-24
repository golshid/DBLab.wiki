* Count the number of rows in the `people` table.
> Select Count(*) <br> From people
<br>

*  Count the number of (non-missing) birth dates in the `people` table.
> Select Count(birthdate) <br> From people
<br>

* Count the number of unique birth dates in the `people` table.
> Select Count(Distinct birthdate) <br> From people
<br>

* Count the number of unique languages in the `films` table.
> Select Count(Distinct language) <br> From films
<br>