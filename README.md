# mmck_lstm_dqn

Code for our M/M/c/K queue project. It has our best forecasting model (LSTM) and our best reinforcement learning model (DQN).

Files:
- mmck_lstm_dqn.ipynb: the notebook
- models/rl_agent.npz: the trained DQN agent
- requirements.txt: the packages needed

To run it:
1. Install the packages: pip install -r requirements.txt
2. Download the Technion Anonymous Bank 1999 call records and put the monthly .txt files in data/technion/
3. Open the notebook and run the cells in order

For a short test run, set "quick" to True in the first cell. Settings are in the cfg dictionary in the first cell. Results are saved in outputs/.
