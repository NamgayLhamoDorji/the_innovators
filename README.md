Project Description

This project uses Deep Q-Network (DQN) agent to play the iconic game Flappy Bird. The agent is trained to move the bird along pipes that have holes and get as many points as possible. The agent keeps on improving with the episodes using reinforcement learning methods like experience replay, target networks, and epsilon-greedy exploration.

The environment is stochastic as in a game the positions of the pipes change randomly hence the agent learns the generalizable strategies. The reward system promotes surviving by giving rewards while passing through pipes and punishing collision. Excess training leads to the agent developing tactics like those of human intuition, such as timing the flaps correctly, and keeping height in the middle gap.

Usage

Training the Agent: To train the agent using DQN, run the script train.py. This script saves the trained model as flappybird_dqn.pth while also creating a plot that represents the score progression along with the average performance.

Playing with the Agent: Run play.py to see the trained agent play automatically. It will, by default, play 10 games and prints the score and number of steps for each game. The number of games can be changed.

Dependencies: The scripts are based on the following python packages, which have to be installed (numpy, pygame, torch, matplotlib) and listed in the requirements.txt before running the scripts.
