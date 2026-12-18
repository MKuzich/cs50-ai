# cs50-ai

This repository is for practicing tasks from Harvard University's CS50_AI101 course.

## PageRank

`pagerank.py` ranks the pages in a folder of HTML files by importance. It computes each page's PageRank in two ways:

- **Sampling**: simulates a random surfer for 10,000 steps and counts how often each page is visited.
- **Iteration**: applies the PageRank formula repeatedly until no value changes by more than 0.001.

Both methods use a damping factor of 0.85, so their results should be close.

### Requirements

Python 3. No third-party packages are needed.

### Usage

Run the script with the path to a corpus folder:

```bash
python3 pagerank.py corpus0
```

The repository includes three sample corpora: `corpus0`, `corpus1` and `corpus2`. To use your own, create a folder of `.html` files that link to each other with `<a href="other.html">` tags. Links to files outside the folder are ignored.

### Example output

```
$ python3 pagerank.py corpus0
PageRank Results from Sampling (n = 10000)
  1.html: 0.2233
  2.html: 0.4285
  3.html: 0.2187
  4.html: 0.1295
PageRank Results from Iteration
  1.html: 0.2198
  2.html: 0.4294
  3.html: 0.2198
  4.html: 0.1311
```

The sampling results change slightly on every run because the surfer's steps are random.
