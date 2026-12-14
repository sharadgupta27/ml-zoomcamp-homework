# ML Zoomcamp 2026 - Homework Solutions

My homework solutions for the 2026 cohort of [DataTalksClub&#39;s Machine Learning Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp).

Each module has its own folder with:

- `homework.md`: the assignment questions
- `homework.yaml`: assignment metadata (deadline, submission form)
- `homeworkNN.ipynb`: my solution notebook
- the datasets, scripts, models and manifests the module needs

## Modules

| #  | Module                                     | Topics                                                                 | Dataset                        | Solution                                              |
| -- | ------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------ | ----------------------------------------------------- |
| 01 | [Introduction to ML](01-intro/)             | NumPy, Pandas, EDA, linear algebra basics                              | Car fuel efficiency            | [homework01.ipynb](01-intro/homework01.ipynb)          |
| 02 | [Regression](02-regression/)                | Linear regression, regularization, RMSE, validation splits             | Car fuel efficiency            | [homework02.ipynb](02-regression/homework02.ipynb)     |
| 03 | [Classification](03-classification/)        | Logistic regression, mutual information, correlation, one-hot encoding | Course lead scoring            | [homework03.ipynb](03-classification/homework03.ipynb) |
| 04 | [Evaluation Metrics](04-evaluation/)        | ROC AUC, precision/recall, F1, K-fold cross-validation                 | Course lead scoring            | [homework04.ipynb](04-evaluation/homework04.ipynb)     |
| 05 | [Deployment](05-deployment/)                | Pickled pipeline, FastAPI service, `uv`, Docker                      | Course lead scoring            | [homework05.ipynb](05-deployment/homework05.ipynb)     |
| 06 | [Decision Trees &amp; Ensembles](06-trees/) | Decision trees, random forests, XGBoost, tuning                        | Car fuel efficiency            | [homework06.ipynb](06-trees/homework06.ipynb)          |
| 08 | [Deep Learning](08-deep-learning/)          | PyTorch CNN, data augmentation                                         | Curly vs. straight hair images | [homework08.ipynb](08-deep-learning/homework08.ipynb)  |
| 09 | [Serverless](09-serverless/)                | ONNX Runtime, AWS Lambda container image                               | Hair classifier (ONNX)         | [homework09.ipynb](09-serverless/homework09.ipynb)     |
| 10 | [Kubernetes](10-kubernetes/)                | `kind`, `kubectl`, Deployment, Service, HPA                        | Lead-scoring API from HW5      | [homework10.ipynb](10-kubernetes/homework10.ipynb)     |

Module 07 is the midterm project, so it has no homework folder here.

## Getting started

```bash
git clone <this-repo-url>
cd ml-zoomcamp-homework
```

Modules 01–04 and 06 only need a Python environment with Jupyter, NumPy, Pandas, scikit-learn, Matplotlib and Seaborn (plus XGBoost for module 06). Their datasets are already in the folders.

The later modules have their own setup.

### 05 - Deployment

```bash
cd 05-deployment
uv sync --locked
uv run python smoke_test.py
uv run uvicorn predict:app --host 0.0.0.0 --port 9696
# in another terminal
python q6_test.py
```

Or run it in Docker:

```bash
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
```

The API has `GET /health` and `POST /predict`. See [05-deployment/README.md](05-deployment/README.md) for details.

### 08 - Deep Learning

```bash
cd 08-deep-learning
python -m pip install -r requirements-cpu.txt
wget https://github.com/SVizor42/ML_Zoomcamp/releases/download/straight-curly-data/data.zip
unzip -q data.zip
```

The image data is not committed. `reference_train.py` contains the reference training run.

### 09 - Serverless

```bash
cd 09-serverless
python -m pip install -r requirements.txt
python smoke_test.py
docker build -t hair-classifier-lambda .
```

`lambda_function.py` is the Lambda handler. Check the asset checksums against `asset_manifest.json`.

### 10 - Kubernetes

Build the image from module 05 first. Then:

```bash
kind create cluster
kind load docker-image zoomcamp-model:2026-hw10
cd 10-kubernetes
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

## Tech stack

Python 3.11, Jupyter, NumPy, Pandas, scikit-learn, XGBoost, PyTorch, ONNX Runtime, FastAPI, uv, Docker, AWS Lambda, Kubernetes (kind).

## Acknowledgements

The assignments and datasets come from the [DataTalksClub ML Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp) course.
