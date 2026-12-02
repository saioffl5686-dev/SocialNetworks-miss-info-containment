# Agentic AI-Based Misinformation Containment in Social Networks

If a platform can only block a few accounts, which ones should it pick so a rumour spreads as little as possible? This project tries to answer that on real friendship and email networks, using social network analysis and a small multi-agent pipeline in Python.

I built the implementation, ran the experiments and wrote up the analysis. i planned the implementation structure and implemented according to it and wrote code. used LLM help to code special limited codes and functions.
 
## What it does 

The notebook loads a network, measures how important each user is, starts a simulated rumour, and then tests five ways of choosing which 40 accounts to block: random, degree, PageRank, betweenness and community bridges. It picks whichever cuts the spread the most and writes a short explanation of the decision.

The rumour is simulated with the Independent Cascade model. The datasets don't contain real fake-news labels, so nothing here is measured on real rumours.

## How it is organised

The work is split into small agents that share one memory object:

- **Data agent**: loads the dataset, cleans the graph, exports it for Pajek and Gephi
- **Analysis agent**: degree, PageRank, betweenness and Louvain communities
- **Threat agent**: picks random rumour starters and measures spread with no defence
- **Intervention agent**: tests the five strategies and chooses the best one
- **Report agent**: charts, a network map and a decision log
- **Explanation agent**: turns the result into a plain sentence

Later sections add a speed and budget sweep, a second dataset, repeated trials with confidence intervals, and a planner that chooses its own follow-up experiments.

## Data 

- **ego-Facebook**: 4,039 users, 88,234 friendships (SNAP)
- **email-Eu-core**: 986 users, 16,064 links after cleaning (SNAP)

The datasets are not included in this repo, see `data/README.txt`. The notebook tries to download them on its own. If neither file is found it falls back to a synthetic graph and prints a warning, so don't report those numbers. (Regarding dataset here we can use any network structured based dataset to setup and simulate the rumour spreading and blocking, with version 2.0 (upcoming) we can use dataset which has labeled rumour dataset we can implement even more versatile back-end support system).

## Results 

On ego-Facebook, blocking 40 accounts (about 1% of users) by betweenness cut the simulated spread by 51.5%. Choosing 40 accounts at random cut it by 4.2%.

![strategy comparison](images/strategy_comparison.png)

Other findings:

- Faster rumours are much harder to stop. Blocking 40 accounts removed about 52% at a medium spread rate but only about 22% at a fast one.
- The best strategy changed with the network. On email-Eu-core, degree came first (32.6%), but the top four strategies were close.
- Over 20 repeated trials with new random starters, betweenness was clearly better than community bridges on Facebook, but on the email network the top two could not be separated.

![two datasets](images/two_datasets_comparison.png)

![speed and budget sweep](images/speed_and_budget_sweep.png)

![network map](images/network_map.png)

*Network map: red = rumour seeds, gold = accounts blocked by the agent, blue = other users (a random sample of 1,200 users is drawn).*

## Running it

```
pip install -r requirements.txt
jupyter notebook SocialNetworks-miss-info-containment
```

Then choose Restart and Run All. The repeated-trials and planner sections take a few minutes. Lower `N_TRIALS` in that section for a quick run.

There is an optional language-model mode for the explanation and the planner. It only switches on if you set an `ANTHROPIC_API_KEY` environment variable and install `anthropic`. Everything here was run without it, and we did not evaluate it.

## Limitations

- The rumours are simulated, not real.
- Results in the main run use one set of starters. The 20-trial section helps, but small gaps between strategies shouldn't be taken as settled.
- Only blocking accounts is tested. Real platforms also use warning labels and reduced reach.

## References

- Kempe, Kleinberg, Tardos, *Maximizing the spread of influence through a social network*, KDD 2003
- Budak, Agrawal, El Abbadi, *Limiting the spread of misinformation in social networks*, WWW 2011
- McAuley, Leskovec, *Learning to discover social circles in ego networks*, NIPS 2012
- SNAP datasets: https://snap.stanford.edu/data


