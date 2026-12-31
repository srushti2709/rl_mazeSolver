# 🤖 AI Maze Solver Using Reinforcement Learning

An interactive AI-based Maze Solver that uses **Reinforcement Learning and the Q-Learning algorithm** to learn how to navigate through a maze and reach the destination.

The project features an interactive Streamlit dashboard with AI-controlled movement, automatic maze solving, progress tracking, and customizable themes.

## 🚀 Project Overview

The Maze Solver AI is designed to demonstrate how Reinforcement Learning enables an intelligent agent to learn through experience.

The agent explores a grid-based maze, performs different movements, receives rewards or penalties, and updates its Q-table to learn an effective path toward the destination.

## ✨ Features

- 🤖 AI-powered maze navigation using Q-Learning.
- 🧠 Reinforcement Learning-based decision making.
- 🗺️ Interactive 5×5 maze visualization.
- ⚡ Auto Solve functionality.
- ▶️ Step-by-step AI movement.
- 🔄 Restart simulation option.
- 📊 Live movement counter and progress tracking.
- 🏁 Goal completion status.
- 🎨 Multiple UI themes:
  - Light Theme
  - Dark Theme
  - Blue AI Theme
- 📘 Reinforcement Learning information panel.
- 🌐 Online deployment using Streamlit Cloud.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Reinforcement Learning | Learning approach |
| Q-Learning | Learning algorithm |
| Streamlit | Interactive web interface |
| NumPy | Numerical operations |
| Pickle | Saving and loading the Q-table |
| GitHub | Version control and hosting |
| Streamlit Cloud | Application deployment |

## 🧠 Reinforcement Learning Approach

The project uses Q-Learning, a model-free Reinforcement Learning algorithm.

### RL Components

| Component | Description |
|---|---|
| Agent | Maze-solving robot |
| Environment | 5×5 grid maze |
| State | Current agent position |
| Actions | Up, Down, Left, Right |
| Reward | +100 for reaching the goal |
| Penalty | -1 for each movement |
| Q-Table | Stores learned action values |

### Q-Learning Formula

Q(s,a) = Q(s,a) + α[r + γ max Q(s',a') - Q(s,a)]

Where:
- **Q(s,a):** Current Q-value
- **α:** Learning rate
- **r:** Immediate reward
- **γ:** Discount factor
- **s':** Next state

## 📂 Project Structure

```text
RL_MazeSolver/
│
├── app.py
├── train.py
├── qtable.pkl
├── requirements.txt
└── README.md
```

### File Description

- `app.py` – Streamlit application and interactive UI.
- `train.py` – Q-Learning model training script.
- `qtable.pkl` – Saved Q-table containing learned values.
- `requirements.txt` – Required Python libraries.
- `README.md` – Project documentation.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd RL_MazeSolver
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Train the Model

```bash
python train.py
```

This generates the trained Q-table file (`qtable.pkl`).

### 5. Run the Application

```bash
python -m streamlit run app.py
```

The application will open in your browser.

## 🎮 How to Use

1. Open the Maze Solver application.
2. Select your preferred theme from the sidebar.
3. View the starting position of the AI agent.
4. Click **Next Move** to observe individual movements.
5. Click **Auto Solve** to let the AI navigate automatically.
6. Monitor the movement counter and progress.
7. Click **Restart** to start a new simulation.

## 🌐 Deployment

The application is deployed using Streamlit Community Cloud.

Deployment steps:

1. Push the project files to GitHub.
2. Open [Streamlit Community Cloud](https://share.streamlit.io/).
3. Connect your GitHub account.
4. Select the Maze Solver repository.
5. Choose the `main` branch.
6. Select `app.py` as the main file.
7. Click Deploy.

After successful deployment, Streamlit generates a public URL for accessing the application.

**Live Demo:** [(https://rlmazesolver-tp8mpp2nbsserkpbjkgppt.streamlit.app/)]

## 🎯 Learning Outcomes

- Understanding Reinforcement Learning fundamentals.
- Implementing the Q-Learning algorithm.
- Understanding states, actions, rewards, and penalties.
- Working with Q-tables and model persistence.
- Developing interactive applications using Streamlit.
- Deploying Python applications using GitHub and Streamlit Cloud.

## 🔮 Future Enhancements

- Add obstacles and complex maze structures.
- Implement Deep Q-Networks (DQN).
- Visualize the learned path.
- Add multiple maze levels.
- Display training performance graphs.
- Allow users to customize maze dimensions.

## 👩‍💻 Author

**Srushti Chipate**

- GitHub Profile: https://github.com/srushti2709
- Project Repository: [(https://github.com/srushti2709/rl_mazeSolver.git)]

---

⭐ If you find this project interesting, consider giving the repository a star!