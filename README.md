# 🎬 Prime Video Watchlist App

This is a small Python app that keeps track of movies you want to watch and movies you've already seen. Built to practice **classes and objects** (OOP) in Python.

## What it does

- Add movies to your watchlist
- It blocks duplicates ("Ike" and "ike" count as the same movie)
- Mark a movie as watched by its title
- It helps to easily identify what you've not watched yet
- Helps to identify what you've already watched

## How it works

The app has two classes.

**`Movie`** represents one movie.

| Part | What it does |
|---|---|
| `title` | The name of the movie |
| `watched` | `False` by default, becomes `True` once you've seen it |
| `mark_watched()` | This sets `watched` to `True` |
| `__str__()` | Prints the movie like `[✓] Ike` or `[ ] Spider-Man` |

**`Watchlist`** holds all your movies.

| Method | What it does |
|---|---|
| `add_movie(movie)` | Adds a movie (skips it if it's already there) |
| `mark_watched(title)` | Finds a movie by title and marks it watched |
| `get_unwatched()` | Returns the movies you haven't watched |
| `get_watched()` | Returns the movies you've watched |

## Tool

- Python

## Skills
- Critical Thinking
- Clean Code Practice
- Object-Oriented Programming
- Well-Structured Encapsulation

## How to run

```bash
git clone https://github.com/Badmosa/Prime_Video_Watchlist.git
cd Prime_Video_Watchlist
python prime.py
```

It needs Python 3.9 or newer and no extra packages.

You can also use the classes in your own code. Importing the file does not run the example:

```python
from prime import Movie, Watchlist
```

## Example

This is the example that runs in `prime.py`:

```python
watchlist = Watchlist()

watchlist.add_movie(Movie("Data Movie by Baraa"))
watchlist.add_movie(Movie("Fast and Furious"))
watchlist.add_movie(Movie("Spider-Man"))
watchlist.add_movie(Movie("Ike"))
watchlist.add_movie(Movie("Fundamentals of Data Engineering"))

watchlist.mark_watched("Fast and Furious")
watchlist.mark_watched("Ike")

print("Not Yet Watched:")
for movie in watchlist.get_unwatched():
    print(movie)

print("\nWatched:")
for movie in watchlist.get_watched():
    print(movie)
```

**Output:**

```
Not Yet Watched:
[ ] Data Movie by Baraa
[ ] Spider-Man
[ ] Fundamentals of Data Engineering

Watched:
[✓] Fast and Furious
[✓] Ike
```

## Key Lessons

- Creating classes and objects
- Using `__init__` to set up an object's starting values
- Using `__str__` to control how an object prints
- Keeping data in one class (`Movie`) and managing it in another (`Watchlist`)
- Returning data from methods instead of printing inside them

## Author

**Badmos Adesola Ayomide,**
**Data Engineer**
[LinkedIn](https://linkedin.com/in/badmosayomide) · [Portfolio](https://datascienceportfol.io/badmosayomide02)