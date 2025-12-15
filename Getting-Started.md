# Prerequisites

## Hugging Face

See [Project Structure](https://github.com/jobegets/sdp-team19-anomaly-detection/wiki/Project-Structure) for a more detailed look at this project.

The FSAE dataset is hosted on hugging face. This allows for our dataset to live in an isolated environment, providing a history of changes. Hugging Face also allows us to separate our dataset explicitly into training and evaluation which will be helpful in the future. The other moving parts of our project pull from here only when necessary.

### Access
See [here](https://huggingface.co/datasets/sdp-team-19/ev-fsae-testing). Ask **@jobegets** if you need access. Once you have access you'll need a PAT (Personal Access Token) to be able to pull from the repo. Navigate [here](https://huggingface.co/settings/tokens) to create a token.

Example usage:
```bash
# 1. Ensure hugging face CLI is installed
hf
# 1.1 If not:
curl -LsSf https://hf.co/cli/install.sh | bash
# 2. Login to hugging face
hf auth login # should be prompted to enter your PAT
# 3. Download dataset
hf download jobegets/ev-fsae-testing --repo-type dataset --local-dir ./test-data
```

## `uv` Package / Project Manager

`uv` is a super helpful tool that improves our workflow, e.g. managing dependencies and virtual environments. 

Installation:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Official documentation: [here](https://docs.astral.sh/uv/getting-started/installation/). 

# Let's get started!

## 1. Environment Setup
```bash
# 1. Ensure you're in the project's root
cd sdp-team19-anomaly-detection
# 2. Setup venv
uv venv
# 3. Activate venv
source .venv/bin/activate
# 4. Install dependencies
uv pip install -r requirements.txt
```

## 2. Running a Model
Currently, there are 2 models available:
1. Isolation Forest
2. Isolation Forest w/ Rolling-mean Features (experimental)

To train and run one of these models:
```bash
uv run src/models/isolation_forest.py
```
Fingers crossed, you should see some helpful graphs and model evaluation in your terminal!

An output should look something like this:
```bash
Saved model artifact to /Users/jobegoetz/Documents/GitHub/sdp-team19-anomaly-detection/artifacts/isolation_forest.pkl
Total BMS-fault points: 356
Fault points flagged anomalous: 241
Coverage of faults: 67.70%

Total normal points: 1994
Normal points flagged anomalous: 229
False positive rate on normal: 11.48%

Confusion matrix (rows=true, cols=pred):
           Pred 0    Pred 1
True 0 |    1765      229
True 1 |     115      241

Model-only anomalies (flagged with no fault flag): 229

Early detections (<= 15.00s before fault flag): 1 / 1 (100.00%)
Mean early lead time: 9.950 s
```

## Deployment to Coral Dev Board
Ensure connection to your board via this [guide](https://gweb-coral-full.uc.r.appspot.com/docs/dev-board/get-started/#connect-via-mdt)
```bash
# 1. Open shell on board
mdt shell
# 2. Clone this repo
git clone https://github.com/jobegets/sdp-team19-anomaly-detection.git
# 3. Follow the same steps as above - setup hugging face and uv
# 4. Train and run one of the models on the board to produce a model artifact
# 5. Run simulation 
uv run src/deploy/coral_inference.py
```
You should see the anomaly scores in the terminal! e.g.:
<img width="844" height="699" alt="image" src="https://github.com/user-attachments/assets/e67e48f1-ae45-4907-8066-a38c9ce2ea83" />





