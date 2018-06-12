A HighScore it's like a normal Score, but higher.

Jokes aside, a HighScore it's a table that represents the players and their total score on finishing the game.
HighscoreLib uses an STL list for keeping track of the players names and scores.
Keep in mind that the scores saved will only be available while the game is running. Once it stops, you cannot accsess it again and running the game will only create a new one from scratch.
Once you integrated HighScoreLib into your proyect, it's time to create one!

To create a HighScore you simply create a new object:

`HighScore* hs = new HighScore(_lenght);`

_lenght it's the quantity of Scores you are keeping track of.

After that you can use AddScore.
AddScore it's a method in the HighScore class that inserts a Score into the recently created HighScore.
It does so while organizing them by the amount of Score they have:

`hs->AddScore(_name, _score);`

If you want to make sure the Scores loaded correctly, you can use ShowScores to print them in the debug console.

`hs->ShowScores()`

***

