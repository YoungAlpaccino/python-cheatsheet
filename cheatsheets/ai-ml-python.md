# AI & Machine Learning Cheatsheet

The Python data/ML stack, condensed. NumPy → pandas → scikit-learn → PyTorch, plus the
practical workflow that ties them together. For *building LLM features*, see the dedicated
[LLM Apps cheatsheet](./llm-python.md).

---

## The stack at a glance

| Layer | Library | Use for |
|---|---|---|
| Numerics | **NumPy** | arrays, vectorized math |
| Tabular data | **pandas** / **Polars** | loading, cleaning, transforming |
| Classic ML | **scikit-learn** | regression, classification, clustering |
| Deep learning | **PyTorch** (or TensorFlow/JAX) | neural nets |
| Visualization | **matplotlib** / **seaborn** | plots |
| LLM APIs | anthropic / openai | generation, embeddings |

---

## NumPy essentials

```python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]])     # shape (2, 3)
a.shape, a.dtype, a.ndim
np.zeros((2, 3)); np.ones(5); np.arange(0, 10, 2); np.linspace(0, 1, 5)

a * 2            # vectorized — no loops, fast
a.sum(axis=0)    # column sums; axis=1 = row sums
a[a > 3]         # boolean mask filtering
a.reshape(3, 2); a.T            # reshape / transpose
np.dot(a, a.T)   # matrix multiply (or a @ a.T)
```

**Why it matters:** vectorized NumPy ops are 10–100× faster than Python loops. If you're
looping over an array, you're probably doing it wrong.

---

## pandas essentials

```python
import pandas as pd

df = pd.read_csv("data.csv")          # also read_parquet, read_sql, read_json
df.head(); df.info(); df.describe()   # inspect first

# Select
df["col"]; df[["a", "b"]]
df.loc[df["age"] > 30, ["name", "age"]]    # filter rows + pick cols
df.iloc[0:5]                                # by position

# Transform
df["new"] = df["a"] + df["b"]
df["cat"] = df["x"].apply(lambda v: "hi" if v > 0 else "lo")
df.groupby("category")["sales"].sum()
df.merge(other, on="id", how="left")
df.fillna(0); df.dropna(); df.drop_duplicates()

# Dates
df["date"] = pd.to_datetime(df["date"])
df.set_index("date").resample("M").mean()
```

> **Polars** ([docs](https://pola.rs)) is a faster, modern alternative with a similar API —
> worth it for large data.

---

## scikit-learn — the classic ML workflow

The API is consistent: **`fit`** → **`predict`** → **`score`**.

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)
preds = model.predict(X_test)
print(classification_report(y_test, preds))
```

**Always** scale features for distance/gradient-based models, and do it inside a pipeline so
you don't leak test data:

```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipe = make_pipeline(StandardScaler(), LogisticRegression())
pipe.fit(X_train, y_train)      # scaler fits on train only — no leakage
```

**Cardinal sin:** fitting the scaler on the full dataset before splitting → data leakage →
overly optimistic scores.

---

## PyTorch — deep learning core loop

```python
import torch
import torch.nn as nn

device = "cuda" if torch.cuda.is_available() else "cpu"

class Net(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(784, 128)
        self.fc2 = nn.Linear(128, 10)
    def forward(self, x):
        x = torch.relu(self.fc1(x))
        return self.fc2(x)

model = Net().to(device)
loss_fn = nn.CrossEntropyLoss()
opt = torch.optim.Adam(model.parameters(), lr=1e-3)

for epoch in range(epochs):
    for xb, yb in loader:
        xb, yb = xb.to(device), yb.to(device)
        opt.zero_grad()              # 1. clear gradients
        out = model(xb)             # 2. forward
        loss = loss_fn(out, yb)     # 3. compute loss
        loss.backward()             # 4. backprop
        opt.step()                  # 5. update weights
```

The five-step inner loop (`zero_grad → forward → loss → backward → step`) is the heartbeat of
nearly every PyTorch training script. Memorize it.

```python
model.eval()                         # switch off dropout/batchnorm updates
with torch.no_grad():                # no gradient tracking → faster inference
    preds = model(x_test)
```

---

## Calling LLM APIs from Python (the short version)

```python
# Embeddings (turn text into vectors for search/clustering)
from sentence_transformers import SentenceTransformer
emb = SentenceTransformer("all-MiniLM-L6-v2").encode(["hello", "world"])

# Generation
import anthropic
client = anthropic.Anthropic()
resp = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=512,
    messages=[{"role": "user", "content": "Summarize transformers in 1 line."}],
)
print(resp.content[0].text)
```

➡️ Full patterns (streaming, tool use, RAG, cost control) in the
[LLM Apps cheatsheet](./llm-python.md).

---

## Practical workflow tips

- **Reproducibility:** set seeds (`np.random.seed`, `torch.manual_seed`) and pin versions.
- **Start simple:** a baseline (logistic regression / random forest) before deep learning.
- **Validate honestly:** hold out a real test set; use cross-validation; never tune on test.
- **Watch for leakage:** any info from the future or the test set sneaking into training.
- **Jupyter for exploration**, scripts/modules for anything that ships.
- **Track experiments:** [Weights & Biases](https://wandb.ai) or [MLflow](https://mlflow.org).

---

## Further reading

- [NumPy docs](https://numpy.org/doc/) · [pandas docs](https://pandas.pydata.org/docs/)
- [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html)
- [PyTorch tutorials](https://pytorch.org/tutorials/)
- [fast.ai — Practical Deep Learning](https://course.fast.ai)
