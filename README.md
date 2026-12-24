## Decision model as approximate BT model (in-progress)

This repo contains some of my own experiments on whether decision models are approximate Bradley-Terry model. We consider an approximate Bradley-Terry model as follow: given $a, b$, 
$$Pr[a \succ b] = \sigma(s(a) - s(b) + \epsilon)$$
where $s(a), s(b)$ are scores of each candidates, and $\epsilon$ is some random noise (here we examine $\epsilon \sim N(0, \tau^2)$ for $\tau << s(a), s(b)$). So far, it seems like we can decompose Kev-0.8B and Kev-4B score (the score used for calculating probability of each choice using softmax) into approximate BT model (details in the Hypothesis part in the notebook)

### Layout

```
*_pool                                      pool of candidates for each prompt
kev_experiment.ipynb                        main experiments notebook for Kev models
kev_{x}_experiment_results                  experiments results of x-B Kev model
```

### Setting up in VS Code

First you need to clone the [Kev repo](https://github.com/jaredpalmer/kev) and then navigate to the Kev repo to set up the dependency in it by:

```
cd kev
uv sync --extra serve
```

then install extra requirements

```
uv pip install -r requirements.txt
```

### Progress

- ✅ Experiment with Kev 0.8B on 2 simple candidates pools and prompt
- ✅ Experiment with Kev 4B on same pools
- ⬜ Experiment with Jev on same pools
- ⬜ Extend previous experiments to candidates not in a closed pool