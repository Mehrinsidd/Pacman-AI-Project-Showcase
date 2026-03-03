# Pacman-AI-Project-Showcase
Showcase summary of my Pacman Multi-Agent AI project, including Minimax, Alpha-Beta Pruning, Expectimax, and custom evaluation functions. (No source code included due to academic policy.)

# Pacman Multi-Agent AI (Showcase Version)

## Overview
This project involves building intelligent agents for the classic Pacman game using multi-agent search algorithms. The goal was to develop AI behaviors capable of planning ahead, handling adversarial agents (ghosts), and making optimal decisions in dynamic game environments.

This is a **showcase version only**.  
Full source code is intentionally **not included** to comply with university academic integrity policies.

---

## Key Components I Implemented
During the project, I developed several AI agents and search strategies, including:

### **Reflex Agent**
- Designed a fast, heuristic-based agent that evaluates immediate state–action pairs.
- Improved decision quality by considering food distance, ghost proximity, and feature weights.

### **Minimax Agent**
- Implemented classical adversarial minimax search with deeper state evaluation.
- Handled multiple ghost agents with layered MIN nodes.
- Integrated depth-limited search with recursive evaluation.

### **Alpha-Beta Pruning**
- Optimized minimax search using alpha-beta pruning.
- Reduced explored nodes significantly while keeping results consistent with minimax.

### **Expectimax Agent**
- Modeled ghost agents as probabilistic rather than adversarial.
- Implemented expected-value decision-making for stochastic outcomes.
- Demonstrated different behavior patterns compared to minimax.

### **Heuristic Evaluation Function**
- Built a custom heuristic to evaluate states instead of actions.
- Balanced survival, food proximity, ghost avoidance, and scoring.
- Improved Pacman’s performance on complex layouts.

---

## Skills Demonstrated
- Multi-agent search (Minimax, Expectimax)
- Alpha-beta pruning optimization
- Heuristic design and feature engineering
- Recursion and state-space exploration
- Game AI decision-making
- Debugging complex search trees
- Python-based agent architecture
- Autograder-driven development workflow

---

## Tools & Technologies
- Python  
- Multi-Agent Search Algorithms  
- GameState modeling  
- Autograded testing framework  
- Generative AI tools (Claude Code, Codex) for debugging and code refinement  

---

## Academic Integrity Note
This repository contains **no source code, no project files, and no starter templates**, as they are part of an academic assignment that must remain private. Only a conceptual overview and skill summary are provided.

If additional details or walkthroughs are needed, I can explain the architecture and my approach privately.
