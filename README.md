# cs50-ai

## Degrees

`degrees.py` finds the shortest chain of movies connecting two actors (their
"degrees of separation"). It uses breadth-first search, so the first path it
finds is guaranteed to be the shortest.

### Requirements

Python 3. No third-party packages are needed.

### Running

From the project folder:

```bash
python3 degrees.py small    # small dataset, loads instantly
python3 degrees.py          # full dataset (same as: python3 degrees.py large)
```

The program loads the data, then asks for two names, one per prompt:

```
$ python3 degrees.py small
Loading data...
Data loaded.
Name: Kevin Bacon
Name: Tom Hanks
1 degrees of separation.
1: Kevin Bacon and Tom Hanks starred in Apollo 13
```

If a name matches more than one person, the program lists their IDs and birth
years and asks you to choose one.

### Example inputs (`small` dataset)

| First name    | Second name   | Expected result          |
|---------------|---------------|--------------------------|
| Kevin Bacon   | Tom Hanks     | 1 degree (Apollo 13)     |
| Kevin Bacon   | Kevin Bacon   | 0 degrees                |
| Kevin Bacon   | Emma Watson   | Not connected.           |
| Nobody        |               | Person not found.        |

To see every available name, look in `small/people.csv` or `large/people.csv`.

### Calling `shortest_path` directly

To see the raw result without the interactive prompts:

```bash
python3 -c "
import degrees as d
d.load_data('small')
print(d.shortest_path('102', '158'))   # Kevin Bacon -> Tom Hanks
"
```

It returns a list of `(movie_id, person_id)` tuples, or `None` if the two
people are not connected. Person IDs are in the `id` column of `people.csv`.

### Data

Each dataset folder (`small/`, `large/`) contains three CSV files:

- `people.csv`: `id`, `name`, `birth`
- `movies.csv`: `id`, `title`, `year`
- `stars.csv`: `person_id`, `movie_id`, which links people to the movies they starred in
