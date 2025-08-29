# Go2WithDreamWaQ

## Description
This repo contains implementation of the paper [Learning Robust Quadrupedal Locomotion With Implicit Terrain Imagination via Deep Reinforcement Learning](https://arxiv.org/abs/2301.10602)on Go2W, and is built upon the following repos:

[go2w_rl_gym](https://github.com/ShengqianChen/go2w_rl_gym)

Sincerely thank the original author of the repository ： [DreamWaQ Implementated by Manaro-Alpha](https://github.com/Manaro-Alpha/DreamWaQ)

[Implementation Video](https://www.bilibili.com/video/BV1ceJBzVEpb/?spm_id_from=333.1387.homepage.video_card.click&vd_source=38ac4124498d462225113e5f9e9f4c4a)

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
  
## Installation
This repo requires the following packages:
- [Isaac Gym](https://developer.nvidia.com/isaac-gym)
- Legged Gym
- RSL-RL

To install Isaac Gym, go to the link and follow the instructions on the page.

1. clone this repo

2. 
```bash
  cd rsl_rl-1.0.2
  pip install -e .
  cd ..
```
3. 
```bash
  cd legged_gym
  pip install -e .
  cd ..
```

## Usage
To train your robot run
```bash
    python3 legged_gym/scripts/train.py --task=[robot name]  
```  

To evaluate the trained policy run
```bash
    python3 legged_gym/scripts/play.py --task=[robot name]
```  

