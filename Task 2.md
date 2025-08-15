### **1. What Happens When the Number of Hidden Nodes Increases?**

* **Small hidden layers (e.g., 1–3 neurons):**

  * The model has **very low capacity** to capture complex patterns in the dataset.
  * Decision boundaries are simple (often linear or nearly linear).
  * Accuracy is lower because the network underfits.

* **Moderate hidden layers (e.g., 4–20 neurons):**

  * The model can capture **non-linear relationships** and shapes in the data.
  * Decision boundaries become more flexible.
  * Accuracy generally improves.

* **Very large hidden layers (e.g., 50+ neurons):**

  * The model can **fit the training data extremely well** (very flexible boundaries).
  * Accuracy may still increase, but:

    * Risk of **overfitting** — the network memorizes the training data and may not generalize to new data.
    * Computation time increases.

---

### **2. Can you explain the pattern of the accuracy when the hidden nodes increase?**

* At first, **accuracy rises** quickly when you increase hidden units because the model gains capacity to fit the data.
* After a certain point (often \~5–20 neurons for simple datasets), **gains plateau** — extra neurons don’t improve performance much.
* With very large hidden layers, you may see **fluctuations** or even slight drops in accuracy if the model starts overfitting.
* The curve is often shaped like this:

  ```
  Accuracy
     ^
     |           _________
     |          /
     |         /
     |        /
     |       /
     |      /
     +-----------------------> Hidden layer size
  ```

