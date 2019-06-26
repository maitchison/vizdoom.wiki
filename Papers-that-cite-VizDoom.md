Up to "[PDF] Supplementary Material for VRGym: A Virtual Testbed for Physical and Interactive AI" (page 4)

Papers found on [Google Scholar](https://scholar.google.com.au/scholarcites=4101579648300742816&as_sdt=2005&sciodt=0,5&hl=en) on June 2019.

# Common Scenarios

* Battle (see) https://arxiv.org/pdf/1611.01779.pdf

# Important Papers

## [Learning to Act by Predicting the Future](https://arxiv.org/abs/1611.01779)

Uses final heath as the score.
All models trained for 50m steps except DSR which is ~10m

### Health Gathering (basic)

| Algorithm | Score |
|-----------|-------|
| DQN | 89.1 |
| A3C | 97.5 |
| DSR | 4.6 |
| DFP | 97.7 |

### Health Gathering Supreme

| Algorithm | Score |
|-----------|-------|
| DQN | 25.4 |
| A3C | 59.3 |
| DSR | - |
| DFP | 84.1 |



## [[2018] Scaling Tangled Program Graphs to Visual Reinforcement Learning in ViZDoom](https://link.springer.com/chapter/10.1007%2F978-3-319-77553-1_9)

Downsampled to 42x32
Reports on human performance too.

|task|Multi (Median) |Multi (Q3)| Single (Median)| Single (Q3) |Human|
|----|------|--|------|--|-----|
|Basic|63|68|76.57|79|76|
|Deadly Corridor|393.5|508.8|470.7|653.08|2280|
|Defend the Centre|11|12|10|12|16|
|Defend the Line|9|11|11|13|25|
|Health Gathering|642|778.25|1021|1032|1065|
|My Way Home|0.86|0.88|0.834|0.869|0.982|
|Predict Position|0.88|0.951|0.892|0.919|0.965|
|Take Cover|172|215.25|180|216.25|1445|
|Health Circle|73|88|110.5|143.25|848|
|Circle Strafing|24|35|23|29|632|

Best multi-task agent and best single-task agent vs. Human. In all cases, larger scores are better. Performance reflects game score over 200 test games for each scenario for each agent (1st, 2nd, 3rd quartile performance). The human score reflects a single best play by an experienced player. 

## [[2017] Curiosity-driven Exploration by Self-supervised Prediction](https://pathak22.github.io/noreward-rl/resources/icml17.pdf)

### MyWayHome

This essentially solves the problem.

|Algorithm|Score|
|---------|-----|
|ICM|1.0|
|A3C|0.0|

## [2017] EX2: Exploration with Exemplar Models for Deep Reinforcement Learning
https://arxiv.org/pdf/1703.01260.pdf

### MyWayHome
|Algorithm|Score|
|---------|-----|
|K-Ex.(ours)|0.740|
|Amor.(ours)|0.788|
|VIME|0.443|
|TRPO|0.250|
|Hashing|0.331|
|KDE|0.195|

# Additional Papers

## [2019] Learning-Driven Exploration for Reinforcement Learning

### Seek and Destroy (I think this is the 'basic' environment)
Appears to get to max score (101) after 3 epochs (no mention of an epoch, but probably 5k steps)

### Defend the Center
Appears to get a score of approximately 13 after 3 million steps

### Defend the Line
Appears to get a score of approximately 23 after 3 million steps

## [2019] Does Computer Vision Matter for Action?

### Battle
30-35 frags, depending on input.

## [[2018] Learning to Navigate in Visual Environments](https://escholarship.org/dist/wJD5zTgC2vrImRR/dist/prd/content/qt9178b2q6/qt9178b2q6.pdf?t=ppg4mc)

### MyWayHome
Takes around 3m steps to get to a score of 0.95
Seems like feedforward and LSTM both work the same? Why is this?

### MyWayHome

Trained for 2m steps

|Algorithm|Score|
|---------|-----|
|DDQN| 0.95|
|Dualing DDQN| 0.95 |
|A2C| 0.65|
|TRPO|0.8|
|ARM| 0.95|
|KDE|0.195|

(read off graph.. only approximate)

I'm very curious how A2C solved mywayhome so well??

### Deadly corridor

Changed the settings very slightly (to make it harder I think)
Trained on 2m steps.

|Algorithm|Score|
|---------|-----|
|Dualing DDQN| 700 |
|TRPO| 750 |
|ARM| 650 |

# Not comparable

## Reinforced Imitation in Heterogeneous Action Space

Used mywayhome with 100% success and ~300 steps to the goal.
Trained on "dense" rewards, not sure what this is.

# Custom Maps

## [2019] Graph Attention Memory for Visual Navigation

## [2019] Do Autonomous Agents Benefit from Hearing?

## [2019] From Video Game to Real Robot: The Transfer between Action Spaces

## [2017] Curiosity-driven exploration by self-supervised prediction

# Death Match

## [2019] A Model of External Memory for Navigation in Partially Observable Visual Reinforcement Learning Tasks

## [2017] Playing FPS games with deep reinforcement learning
deathmatch


# Papers That I could not access

## [2019] Robot Simulation and Reinforcement Learning Training Platform Based on Distributed Architecture
