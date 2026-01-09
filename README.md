# Deep Q-Learning for Lunar Landing

A Deep Q-Network (DQN) implementation for solving the Lunar Lander environment using PyTorch. This project demonstrates reinforcement learning techniques including experience replay, target networks, and epsilon-greedy exploration.

## 🚀 Overview

This project implements a Deep Q-Learning agent that learns to land a spacecraft on the moon using the Gymnasium `LunarLander-v3` environment. The agent uses a neural network to approximate the Q-function and successfully learns to land the lunar lander with an average score of 200+.

## ✨ Features

- **Deep Q-Network (DQN)**: Neural network-based Q-learning implementation
- **Experience Replay**: Stores and samples past experiences for stable learning
- **Target Network**: Separate target network for stable Q-value estimation
- **Epsilon-Greedy Exploration**: Balanced exploration-exploitation strategy
- **Soft Target Updates**: Smooth updates to the target network
- **Training Visualization**: Video generation of the trained agent

## 📋 Requirements

- Python 3.7+
- PyTorch
- Gymnasium
- NumPy
- ImageIO (for video generation)

## 🔧 Installation

1. Clone the repository:
```bash
git clone https://github.com/krishmaniyar/Deep-Q-Learning-for-Lunar-Landing.git
cd Deep-Q-Learning-for-Lunar-Landing
```

2. Install the required packages:
```bash
pip install gymnasium
pip install "gymnasium[box2d]"
pip install torch numpy imageio
```

For Google Colab users, the notebook includes installation commands in the first cells.

## 📖 Usage

### Running the Notebook

Open `Deep_Q_Learning_for_Lunar_Landing_Complete_Code.ipynb` in Jupyter Notebook or Google Colab and run all cells sequentially.

### Project Structure

The implementation is organized into three main parts:

1. **Part 0 - Setup**: Installing packages and importing libraries
2. **Part 1 - Building the AI**: 
   - Neural Network architecture (3-layer fully connected network)
   - Experience Replay buffer
   - DQN Agent class
3. **Part 2 - Training the AI**:
   - Environment setup
   - Hyperparameter initialization
   - Training loop with epsilon decay
4. **Part 3 - Visualization**: Generating and displaying video of the trained agent

### Key Components

#### Neural Network Architecture
- Input layer: 8 neurons (state size)
- Hidden layer 1: 64 neurons with ReLU activation
- Hidden layer 2: 64 neurons with ReLU activation
- Output layer: 4 neurons (action size)

#### Hyperparameters
- Learning rate: 5e-4
- Minibatch size: 100
- Discount factor (γ): 0.99
- Replay buffer size: 100,000
- Soft update parameter (τ): 1e-3
- Epsilon decay: 0.995
- Epsilon range: 1.0 → 0.01

## 📊 Results

The agent successfully learns to land the lunar lander:
- **Environment solved**: Episode 594
- **Average score**: 200.40 (over 100 episodes)
- **Target score**: 200.0

Training progress:
- Episode 100: Average Score: -167.80
- Episode 200: Average Score: -91.78
- Episode 300: Average Score: -30.03
- Episode 400: Average Score: 35.10
- Episode 500: Average Score: 140.85
- Episode 600: Average Score: 130.29
- Episode 694: Average Score: 200.40 ✓

## 🎯 Environment Details

- **Environment**: LunarLander-v3 (Gymnasium)
- **State Space**: 8-dimensional continuous
  - X position, Y position
  - X velocity, Y velocity
  - Angle, Angular velocity
  - Left leg contact, Right leg contact
- **Action Space**: 4 discrete actions
  - 0: Do nothing
  - 1: Fire left orientation engine
  - 2: Fire main engine
  - 3: Fire right orientation engine

## 🔬 Technical Details

### DQN Algorithm
The implementation uses the standard DQN algorithm with:
- **Experience Replay**: Breaks correlation between consecutive experiences
- **Target Network**: Provides stable Q-value targets during training
- **Soft Updates**: Gradually updates target network weights
- **Epsilon-Greedy**: Balances exploration and exploitation

### Training Process
1. Agent interacts with environment using epsilon-greedy policy
2. Experiences (state, action, reward, next_state, done) are stored in replay buffer
3. Every 4 steps, a minibatch is sampled and the network is trained
4. Target network is softly updated after each training step
5. Epsilon decays linearly from 1.0 to 0.01

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- OpenAI Gym / Farama Foundation for the Gymnasium environment
- PyTorch team for the deep learning framework
- The reinforcement learning community for DQN research and implementations

## 📚 References

- [Human-level control through deep reinforcement learning](https://www.nature.com/articles/nature14236) (Mnih et al., 2015)
- [Gymnasium Documentation](https://gymnasium.farama.org/)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Note**: The trained model checkpoint (`checkpoint.pth`) is saved when the environment is solved. You can load it later to test the trained agent without retraining.
