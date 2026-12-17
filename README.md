# Q-learning in a 5×5 Grid World (Gymnasium)

A tabular Q-learning agent learns to walk from the start (0, 0) to the goal (4, 4) of a 5×5 grid while avoiding three obstacles. The grid is a custom [Gymnasium](https://gymnasium.farama.org/) environment. The agent is trained with 500, 1,000 and 2,000 episodes, and the notebook compares the three runs with reward and evaluation plots.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Final_project_grid_qlearning.ipynb
```

Then run all cells (*Run → Run All Cells*).
