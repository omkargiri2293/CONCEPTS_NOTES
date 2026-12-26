# Structured Optocoupler Notes

**User:** Anonymous  
**Created:** 12/19/2026 20:31:13  
**Updated:** 12/21/2026 20:46:40  
**Exported:** 12/21/2026 21:18:41  
**Link:** [https://chatgpt.com/c/6b269c38-8588-83ec-8169-8170c5daba11](https://chatgpt.com/c/6b269c38-8588-83ec-8169-8170c5daba11)  

## Response:
12/21/2026, 4:37:01 PM · gpt-6

(Artificial Intelligence · Machine Learning) (Complete Study Notes)

# MACHINE LEARNING - COMPLETE NOTES

## From Basic Concepts to Neural Networks, Transformers, LLMs and Generative AI
[![Deep neural network DNN diagram. An artificial neural network ANN with multiple layers between input and output layers, modern infographics style](https://images.openai.com/static-rsc-4/s_QPSK2AQ11IEO2uEsT1sPxEgudl-szF2IduwMj2KGoZNbZb6xGUKSckqACLNUbhdVFPhWmvgAMIaz9p4JuIEGtMVkv6EhWf7DLSwPYXUzCMVNS4H2HyWKsXOoyfCKQNHYjT_OW56ksT84PoyTB02QhAKw-kQQHJMZAfPC2z6b0cdJPIxV3_8wjZ_GiHMcUM?purpose=fullsize)](https://media.gettyimages.com/id/1498739509/vector/deep-neural-network-dnn-diagram-an-artificial-neural-network-ann-with-multiple-layers.jpg?b=1&s=612x612&w=0&k=20&c=FyDgEue0nG0zj90qFYpUS2-mh8Z9XddbRQvWNz8N8cI=)

## 1\. Learning Objectives

After studying these notes, you should be able to\:

1. Understand AI, machine learning and deep learning.
2. Understand datasets, features, labels and tensors.
3. Explain models, parameters, training and inference.
4. Understand regression, classification and clustering.
5. Explain loss functions and gradient descent.
6. Understand overfitting, underfitting and model evaluation.
7. Explain neural networks, activation functions and backpropagation.
8. Understand CNNs, RNNs, attention and transformers.
9. Explain large language models and generative AI.
10. Understand reinforcement learning, diffusion models and AI agents.
11. Understand practical techniques such as quantization, LoRA and RAG.

---

# PART 1 - FOUNDATIONS OF ARTIFICIAL INTELLIGENCE

## 2\. What is Artificial Intelligence (AI)?

**Artificial Intelligence (AI)** is the broad field of computer science that focuses on developing computer systems capable of performing tasks that normally require human-like intelligence.

Examples\:

- Recognizing faces.
- Understanding speech.
- Translating languages.
- Playing strategic games.
- Making recommendations.
- Answering questions.

Traditionally, programming works by explicitly defining rules.

Example\:

```text
IF temperature > 40°C:
    TURN ON FAN
ELSE:
    TURN OFF FAN
```

The programmer defines the conditions and the computer follows them.

However, consider a different problem\:

**How can a computer identify whether an image contains a cat?**

It is difficult to write every possible rule because\:

- Cats have different sizes.
- Their colors differ.
- Their positions vary.
- Lighting conditions change.
- Other animals can look similar.

Writing thousands or millions of conditions becomes impractical.

This is where machine learning becomes useful.

## 3\. What is Machine Learning (ML)?

Machine Learning is a subset of AI in which computers learn patterns from data rather than relying entirely on explicitly programmed rules.

**Basic principle\:**

Instead of telling the computer how to identify a cat, provide it with thousands of images of cats and non-cats.

The algorithm learns patterns from those examples and uses them to classify new images.

[![Medium](https://images.openai.com/static-rsc-4/ohBdAN7mczfdWSiu3IlcaQuEGWrBDVJfLtrrf2ste1tSXuCAlQYXInu3K5mA2e7FRreJXIfnOEcA1CvI__JgThZMl9ZrPeftyPE3keY3eZgwuW7G7EZzNojdYCJc1X91qMa04umge4VYjdbbnYFw_I2_dydgJs7jo2A3IQbggNPH7vPCV3JMRiQEYKVAjFz0?purpose=fullsize)](https://medium.com/%40saipraneethmarripelli/introduction-to-machine-learning-part-1-a6d4ece96563)

### Traditional programming vs machine learning

| Traditional programming | Machine learning |
|--------|--------|
| Programmer writes rules | Algorithm learns patterns |
| Input + rules → output | Input + examples → trained model |
| Rules are explicitly defined | Rules are learned from data |
| Useful for clearly defined logic | Useful for complex pattern recognition |

### 3.1 How machine learning works

1. Collect data.
2. Clean and prepare data.
3. Select an algorithm.
4. Train the model.
5. Evaluate performance.
6. Improve the model.
7. Use it to predict new results.

## 4\. Relationship Between AI, ML and Deep Learning

These three terms are related but are not interchangeable.

[![A Review of Machine Learning and Deep Learning for Object Detection, Semantic Segmentation, and Human Action Recognition in Machine and Robotic Vision | MDPI](https://images.openai.com/static-rsc-4/Mlnn7NMEFSUCZHmvswS9UiboxSJSXgqoo-c40D7td4kzCUmiEYIvOZPS2edYAty7RbegSkcrIqZgx4IxJtyS3T0Kdn_qF--byHUFvC3KQqFDT608-myoBNWc8Qkmby5W-gaX5gkBTLGlIUZrQ45BYbsmQJuFUStf8GhNFM0F94Y0D5TmcmBmhTAwMA-ydxe_?purpose=fullsize)](https://www.mdpi.com/2227-7080/12/2/15)

| Term | Meaning | Example |
|--------|--------|--------|
| AI | Broad field of intelligent computer systems | Rule-based chatbot |
| ML | AI systems that learn from data | Spam classifier |
| Deep Learning | ML using neural networks with multiple hidden layers | Image recognition, LLMs |

**Hierarchy\:**

$$
\boxed{AI \supset ML \supset Deep\ Learning}
$$

Deep learning is a subset of machine learning, which itself is a subset of AI.

---

# PART 2 - DATA AND MATHEMATICAL REPRESENTATION

## 5\. Understanding a Dataset

A dataset is a collection of data used to train and evaluate a machine learning model.

It is commonly represented as a table.

Example: House price prediction.

| House | Size (sq. ft.) | Bedrooms | Distance to market (km) | Price (₹) |
|--------|--------|--------|--------|--------|
| A | 800 | 2 | 1.0 | 30 lakh |
| B | 1200 | 3 | 0.5 | 50 lakh |
| C | 1500 | 3 | 2.0 | 65 lakh |
| D | 2000 | 4 | 1.5 | 90 lakh |

### 5.1 Important dataset terminology

**1\. Sample**

One individual observation or row in a dataset.

Example: One house.

**2\. Feature**

An input property used by the model to make a prediction.

Examples\:

- House size.
- Number of bedrooms.
- Distance to market.

**3\. Label / Target**

The output that the model is expected to predict.

Example: House price.

**4\. Dataset**

The complete collection of samples, features and labels.

[![What is Model Builder and how does it work? - ML.NET | Microsoft Learn](https://images.openai.com/static-rsc-4/zSZTysce2RMBrF2apmTEQXzgPvWphG2X5zqo9UCLeN0nCR6iTb8jxv8ITfWiLL-JnvQadJjJi9hkLNcqDdHyQqXng8Bg1uXrEJc8CVlwBaZPXktDXWB36R4dXx0Obm8Ct1IOdj9Q6-upPfWybRfZ1KXZnU6Hcn7skMUCE1O3FvgVVn780rXzPMImlSgk6aBO?purpose=fullsize)](https://learn.microsoft.com/en-us/dotnet/machine-learning/automate-training-with-model-builder)

## 6\. Data Cleaning and Preprocessing

Real-world data is rarely perfect.

It may contain\:

- Missing values.
- Incorrect entries.
- Duplicate records.
- Inconsistent formats.
- Outliers.

**Data cleaning** is the process of identifying and correcting these problems.

### 6.1 Missing values

Example\:

| Age | Salary |
|--------|--------|
| 22 | 20000 |
| 25 | Missing |
| 30 | 35000 |

Possible treatments\:

- Remove incomplete samples when appropriate.
- Replace missing values with mean or median.
- Use a more advanced imputation method.

### 6.2 Outliers

An outlier is a data point that differs significantly from the general pattern of the dataset.

Example: Houses in a dataset normally cost ₹30-90 lakh, but one record shows ₹1.

This may indicate an incorrect entry.

Outliers should be investigated rather than automatically deleted because some extreme values are genuine.

**Important principle: Garbage In, Garbage Out (GIGO).**

Poor-quality training data can produce poor-quality predictions.

## 7\. Converting Data into Numbers

Computers process numerical representations. Therefore, different forms of data must be converted into numbers.

### 7.1 Image representation

A digital image consists of pixels.

In an RGB image, each pixel contains three numerical values\:

- R = Red intensity.
- G = Green intensity.
- B = Blue intensity.

Each channel commonly ranges from 0 to 255 in an 8-bit image.

Example\:

$$
Pixel=(255,0,0)
$$

Represents pure red.

[![Notes for A1.2.2 How Binary is Used to Store Data - IB | RevisionDojo](https://images.openai.com/static-rsc-4/NLSAMXcyfysrpq-ku1qFrQA--1WT3yuzWhrgdcVCurSHna0m8WEiCZT6oUyQRMbIsq2ZclEHATtRAdKsXOJDJYcZPcKt9QCJ3potJHxjM9kXzdjcW6YcWx1BSzg6WsD1xM8gmRB4CdwJwusDISvoXwDOGfvIQVKaaZl-2tWh83lX_aPoSGCmtNeaDSOe3S96?purpose=fullsize)](https://www.revisiondojo.com/ib/ib-computer-science-new/ib-computer-science-new-a1-2-2-how-binary-is-used-to-store-data/notes)

### 7.2 Sound representation

Sound is converted into digital samples representing air-pressure variations.

Example: CD-quality audio commonly uses\:

- Sampling rate: 44,100 samples/second.
- Bit depth: 16 bits.
- Two channels for stereo.

One second of stereo CD-quality audio contains\:

$$
44100 \times 2 = 88200
$$

Individual audio samples.

### 7.3 Categorical data - One-Hot Encoding

Suppose a dataset contains three cities\:

- Pune
- Mumbai
- Delhi

We can represent them using separate binary columns.

| City | Pune | Mumbai | Delhi |
|--------|--------|--------|--------|
| Pune | 1 | 0 | 0 |
| Mumbai | 0 | 1 | 0 |
| Delhi | 0 | 0 | 1 |

This technique is called **One-Hot Encoding**\.

It converts categorical information into numerical form without assigning an artificial numerical order to categories.

## 8\. Scalars, Vectors, Matrices and Tensors

These are fundamental mathematical structures used in machine learning.

**1\. Scalar - Single number**

$$
x=5
$$

```svg
<svg viewBox="0 0 300 55" width="100%" height="55px" xmlns="http://www.w3.org/2000/svg"><rect x="125" y="4" width="50" height="45" rx="7" fill="#3B82F6" opacity="0.2" /><text x="150" y="33" text-anchor="middle" font-size="20" fill="currentColor">5</text></svg>
```

**2\. Vector - One-dimensional list**

$$
V=[2,4,6]
$$

**3\. Matrix - Two-dimensional arrangement**

$$
M=\begin{bmatrix}1&2\\3&4\end{bmatrix}
$$

**4\. Tensor - Multidimensional array**

An RGB image can be represented as a three-dimensional tensor\:

$$
Height\times Width\times 3
$$

The third dimension represents the RGB color channels.

### 8.1 Feature vector

Every sample can be represented as a feature vector.

Example\:

$$
X=[1200,3,0.5]
$$

Where\:

- 1200 = House size.
- 3 = Bedrooms.
- 0.5 = Distance to market.

Each sample can be viewed as a point in a multidimensional feature space.

- Two features → 2D space.
- Three features → 3D space.
- 1000 features → 1000-dimensional space.

**Important concept\:** Machine learning identifies patterns and relationships between these numerical representations.

---

# PART 3 - MODELS, PARAMETERS AND TRAINING

## 9\. What is a Machine Learning Model?

A model is a mathematical function that learns relationships from data and produces predictions.

General representation\:

$$
\boxed{\hat{y}=f(x;\theta)}
$$

Where\:

- $x$ \= Input data.
- $f$ \= Model function.
- $\theta$ \= Model parameters.
- $\hat y$ \= Predicted output.

### 9.1 Parameters

Parameters are adjustable values inside a model that are learned during training.

Examples\:

- Weights.
- Biases.

Think of parameters as adjustable knobs. Training changes these values to improve prediction accuracy.

### 9.2 Training

Training is the process of adjusting the model's parameters using data to minimize prediction error.

### 9.3 Inference

Inference means using a trained model to make predictions on new input data.

[![Conceptual illustration of the process of training and inference. | Download Scientific Diagram](https://images.openai.com/static-rsc-4/th-qSEqKrz3JGCzfX1mFHsV-WPJS4ZB0t5z3e-8KViwGe6e3cRqcL8MEjqm9UBJ-pHJ3U12DMvvQO8AZ501KahZCJmghVui2ZmTnGr9jV9S8bleIeQvKctPdxHnBoCJoEIDpJ46gIaHC765YFcRz3W9FyHrcaH3EkbwJjZdiHxR3QU6sFNhaHcD1d5l2Q5Hm?purpose=fullsize)](https://www.researchgate.net/figure/Conceptual-illustration-of-the-process-of-training-and-inference_fig1_350472797)

| Training | Inference |
|--------|--------|
| Model learns patterns | Model uses learned patterns |
| Parameters are updated | Parameters are generally fixed |
| Uses training data | Uses new input data |
| Computationally intensive optimization | Prediction process |

## 10\. Linear Regression

Linear regression is one of the simplest supervised machine learning algorithms.

It predicts a continuous numerical value using a linear relationship.

Example: Predicting house prices based on house size.

The equation is\:

$$
\boxed{y=wx+b}
$$

Where\:

- $y$ \= Predicted output.
- $x$ \= Input feature.
- $w$ \= Weight.
- $b$ \= Bias.

[![Machine Learning: A Beginner’s Guide Through the Data Science Process | by Riteshkothagattu | May, 2026 | Medium](https://images.openai.com/static-rsc-4/lJvOYgJc2qQLiHRmNnrgqHN0hXV7aID-rc8eso9spnHZNMtvZoy2xxscDfbfn9gwTvTpiBaSm4gww_I2cqZ6VPdpucOGXiPFGbPrXKkqXRG4fBvzlMoTM-GB2XHUHR7A-jUtnTJSD9Wlh1P-otfPhD6pUcuHdBV00SoQQyyjRBo51XK02-0XH3HomMRobsN_?purpose=fullsize)](https://medium.com/%40riteshkothagattu/machine-learning-a-beginners-guide-through-the-data-science-process-f454e9da018a)

### 10.1 Weight

Weight determines the slope of the line.

A larger positive weight means the predicted output increases more rapidly with the input.

### 10.2 Bias

Bias shifts the line vertically.

It allows the model to predict a non-zero output even when the input is zero.

### 10.3 Example

Consider\:

$$
y=5x+10
$$

If $x=4$\:

$$
y=5(4)+10=30
$$

Predicted output = 30.

### 10.4 Multiple linear regression

When several input features are used\:

$$
\hat y=w_1x_1+w_2x_2+\cdots+w_nx_n+b
$$

Example: House price prediction using size, bedrooms and distance to the market.

## 11\. Loss Function

A loss function measures how wrong the model's predictions are.

The goal of training is to reduce the loss.

$$
\boxed{\text{Training goal: Minimize Loss}}
$$

### 11.1 Mean Squared Error (MSE)

Mean Squared Error is commonly used for regression.

Formula\:

$$
MSE=\frac{1}{N}\sum_{i=1}^{N}(y_i-\hat y_i)^2
$$

Where\:

- $N$ \= Number of samples.
- $y_i$ \= Actual value.
- $\hat y_i$ \= Predicted value.

### 11.2 Why square the error?

1. Negative and positive errors cannot cancel each other.
2. Large errors receive greater penalties.
3. The squared-error function is mathematically convenient for optimization.

**Example\:**

Actual values: 10, 20, 30.

Predicted values: 12, 18, 27.

Errors\:

$$
-2,\ 2,\ 3
$$

Squared errors\:

$$
4,\ 4,\ 9
$$

Therefore\:

$$
MSE=\frac{4+4+9}{3}
$$

$$
\boxed{MSE=5.67}
$$

A lower MSE generally indicates better predictions on the same evaluation dataset.

---

# PART 4 - OPTIMIZATION AND GRADIENT DESCENT

## 12\. What is Gradient Descent?

Gradient descent is an optimization algorithm used to minimize a model's loss by adjusting its parameters.

Imagine standing on a hill with your eyes closed. You want to reach the lowest point.

You can\:

1. Feel the slope beneath your feet.
2. Determine which direction is downhill.
3. Take a small step.
4. Repeat until you reach a low point.

This is the basic idea of gradient descent.

[![4.3.3 Partial Derivatives and Gradients: The Directions of Change in Multivariable Functions | AI Roads](https://images.openai.com/static-rsc-4/k4tRBQvQq4o3for40XmfnuEcScrVf9Zj-Yq2_Z-HKCb3Y-LgMg-DvkN6LUX-SAUmPghZsNZ6knIl8Z8lAugcbMoGRLPgLEgWXhr5fYKKnzzI_Q480D8lOocHBF5DdE6ewrDZytniE27H4zzTjassUnt9H9WEl1L0xmNaDH4Lut1IED3UaTZO5JBW5z2X28kg?purpose=fullsize)](https://airoads.org/ch04-ai-math/ch03-calculus/02-partial-derivatives-gradient/)

### 12.1 What is a gradient?

A gradient is a vector of partial derivatives that indicates the direction of the steepest increase in a function.

To reduce loss, we move in the opposite direction.

### 12.2 Gradient descent equation

$$
\boxed{\theta_{new}=\theta_{old}-\eta\nabla L(\theta)}
$$

Where\:

- $\theta$ \= Model parameters.
- $\eta$ \= Learning rate.
- $\nabla L$ \= Gradient of the loss.

### 12.3 Learning rate

Learning rate controls how large each parameter update is.

[![Gradient Descent and Stochastic gradient descent | by Harsh Arora | Medium](https://images.openai.com/static-rsc-4/-iAlrKk9Tn_d-PlBJqm94l4OrYu0Jy5YVz_Y-wyDAWMbVw6OpntEWvXmo0j_gFFWKc189LSC5g0pE0qBveYZLfNVjgUTGFa_4B8TLw79MVjihPFL9lY-1FL3hjSzezurUdnoNKUM8W4sBcK4jGMBUhANg-R26eNM0L3ZHyHzkltc4KI5dV5FMUX534TbC0in?purpose=fullsize)](https://medium.com/%40harsharora0703/gradient-descent-and-stochastic-gradient-descent-53bbd1b9b0ff)

**Too small**

Training becomes very slow.

[![python - High learning rate make model training fail - Stack Overflow](https://images.openai.com/static-rsc-4/sP3qIxA_a88CsGnBr7um2MI0SfT0bZBDaWQKF3kDoCmIRt3IQxH73NrDfGQ64nzRojTUxoftabphyIdb0CSbTrCpD20Tq-tHNSD7eGBQu3SGxR1BPPJXEPY8VyCiQ2QNiG_bzfb5I39Vmj3LUAZWLSRARLXV35W5XW-eBD_aWQE01lJR2tADP5IN6vhS4Rp_?purpose=fullsize)](https://stackoverflow.com/questions/53900771/high-learning-rate-make-model-training-fail)

**Too large**

May overshoot the minimum or diverge.

### 12.4 Local minima and global minima

- **Global minimum\:** The lowest loss value across the entire optimization landscape.
- **Local minimum\:** A point lower than its nearby points, but not necessarily the lowest overall.

Neural-network loss landscapes can also contain saddle points and flat regions.

## 13\. Stochastic Gradient Descent (SGD)

Calculating the gradient using the entire dataset for every update can be computationally expensive.

Instead, training can use smaller batches.

### 13.1 Batch Gradient Descent

Uses the entire training dataset to calculate each gradient update.

### 13.2 Stochastic Gradient Descent

Uses one randomly selected sample per update.

### 13.3 Mini-batch Gradient Descent

Uses a small group of samples to calculate each update.

[![Gradyan İniş (Gradient Descent): Makine Öğreniminde Optimizasyon | by Murat Kose | Devops & AI Türkiye☁️ 🐧 🐳 ☸️ | Medium](https://images.openai.com/static-rsc-4/ycwbNyhN5YQo_YElPxwFeA7xfuIyQ3xTu6sbIC2-TkIIlKGZh4hjNIQYkqsFOeZGlxITyRBWC8O-pZEoIJ63UAm__ak2lUkYHSzqg6iF1IUQJM10tSE3EAtf4OC9zrt606HRjzua3a5uXsYINWTKW2c2LsKTNydeEQIhPZTykGTzmxeGUeI6aBwZMs8q3Q-P?purpose=fullsize)](https://medium.com/devopsturkiye/gradient-descent-gradyan-i%CC%87ni%C5%9F-57548540e0a4)

Mini-batch gradient descent is widely used because it balances computational efficiency and gradient estimation quality.

## 14\. Epoch, Batch Size and Iteration

These three terms are extremely important.

**Epoch\:** One complete pass through the training dataset.

**Batch size\:** Number of samples processed before one parameter update.

**Iteration\:** One parameter update.

Example\:

- Dataset size = 1000 samples.
- Batch size = 100.

Number of iterations per epoch\:

$$
\frac{1000}{100}=10
$$

Therefore\:

- 1 epoch = 10 iterations.
- 10 epochs = 100 iterations.

## 15\. Adam Optimizer

Adam stands for **Adaptive Moment Estimation**\.

It combines ideas from\:

- Momentum.
- Adaptive learning rates.

Its main advantages\:

- Adapts update sizes for individual parameters.
- Uses estimates of the first and second moments of gradients.
- Often converges efficiently.
- Commonly used in deep learning.

Adam is popular, but it is not automatically the best optimizer for every model or task.

## 16\. Hyperparameters

Hyperparameters are settings selected before or during model training rather than directly learned as ordinary model parameters.

Examples\:

| Hyperparameter | Function |
|--------|--------|
| Learning rate | Controls update size |
| Batch size | Controls samples per update |
| Epochs | Controls training duration |
| Number of hidden layers | Controls network depth |
| Number of neurons | Controls layer width |
| Dropout rate | Controls regularization strength |

**Parameters vs hyperparameters**

| Parameters | Hyperparameters |
|--------|--------|
| Learned from training data | Selected by the developer |
| Weights and biases | Learning rate and batch size |
| Updated by optimization | Tuned through experiments |

---

# PART 5 - TYPES OF MACHINE LEARNING

## 17\. Three Main Learning Approaches
[![Advancing cybersecurity: a comprehensive review of AI-driven detection techniques | Journal of Big Data | Springer Nature Link](https://images.openai.com/static-rsc-4/7QWyiXjUFGP5I5Qo86dzaQnJOZv2IAHqQy7vZkP7MWv-wx-UcshD9oOAVjHI-yfKpfy_RIlw44Evx92TucBpdyZBnyD13Ha9f9cFbn6pLL8h7GEu61nRNaCwpxRuNipO3bikkjPlpv3jbs4WrPeu_I6TPd8XDtAffZ7Q38gmHCl-QymonSOCZ76Wyn8o0NEn?purpose=fullsize)](https://link.springer.com/article/10.1186/s40537-024-00957-y)

Machine learning is commonly divided into\:

1. Supervised learning.
2. Unsupervised learning.
3. Reinforcement learning.

Self-supervised learning is another important learning approach, particularly in modern foundation models.

## 18\. Supervised Learning

Supervised learning trains a model using labeled data.

Each training example contains\:

- Input features.
- Correct output or label.

Example\:

| Email | Label |
|--------|--------|
| Claim your free prize | Spam |
| Meeting at 10 AM | Not spam |
| Win money now | Spam |

The model learns the relationship between email features and their labels.

Two major categories\:

### 18.1 Regression

Predicts continuous numerical values.

Examples\:

- House price prediction.
- Temperature prediction.
- Fuel consumption estimation.
- Stock price estimation.

### 18.2 Classification

Predicts discrete categories.

Examples\:

- Spam or not spam.
- Cat or dog.
- Fraud or genuine.
- Fault or normal operation.

| Regression | Classification |
|--------|--------|
| Predicts a number | Predicts a class |
| Continuous output | Discrete output |
| Linear regression | Logistic regression |

## 19\. Logistic Regression

Despite its name, logistic regression is primarily used for classification.

It calculates a weighted sum and applies a sigmoid function.

$$
z=w^Tx+b
$$

Sigmoid function\:

$$
\boxed{\sigma(z)=\frac{1}{1+e^{-z}}}
$$

[![Linear Classifiers: Decision Boundaries and Logistic Regression - Interactive | Michael Brenndoerfer | Michael Brenndoerfer](https://images.openai.com/static-rsc-4/q7ZEuq1i103jdgt8m-GB8c_E6jc81ObKZs1F4wwrao97YIJuJsm-c2gG-eufpuIZe0Rduo3ltwUofiaKRuF6ddrww9p1RN2PdCVduBASFBhyVOKZZ3e_Uxel5SEDDD-e3HqmI-20-26LxD7owOOC2nB4tYW7KFyIu5wbKHDBG3htodEeO5RButMv66rsdBVb?purpose=fullsize)](https://mbrenndoerfer.com/writing/linear-classifiers-neural-network-foundations)

Output range\:

$$
0<\sigma(z)<1
$$

This output can be interpreted as a predicted probability for a binary classification task.

Example\:

$$
P(Spam)=0.97
$$

The model predicts a 97% probability of spam.

If the threshold is 0.5\:

- Probability greater than or equal to 0.5 → Spam.
- Probability below 0.5 → Not spam.

The threshold can be adjusted depending on the application.

## 20\. Softmax Function

Softmax is used for multi-class classification.

It converts a list of raw model scores (logits) into probabilities that sum to one.

$$
\boxed{P_i=\frac{e^{z_i}}{\sum_j e^{z_j}}}
$$

Example\:

| Class | Probability |
|--------|--------|
| Cat | 70% |
| Dog | 20% |
| Rabbit | 10% |
| Total | 100% |

## 21\. Cross-Entropy Loss

Cross-entropy loss is commonly used for classification.

For a single correct class\:

$$
L=-\log(p_{\text{correct}})
$$

It penalizes confident incorrect predictions heavily.

Example\:

- Correct class probability = 0.99 → Low loss.
- Correct class probability = 0.01 → High loss.

**Remember\:** Cross-entropy measures how well predicted probabilities match the correct class labels.

## 22\. Classification Evaluation

Accuracy alone is not sufficient for every classification problem.

Consider fraud detection\:

- Total transactions = 1000.
- Fraudulent transactions = 1.
- Genuine transactions = 999.

A model that predicts every transaction as genuine achieves\:

$$
Accuracy=\frac{999}{1000}\times100
$$

$$
Accuracy=99.9\%
$$

Yet it fails to detect fraud.

This is an example of class imbalance.

## 23\. Confusion Matrix

A confusion matrix compares actual classes with predicted classes.

[![Precision Recall Curves - Train in Data's Blog](https://images.openai.com/static-rsc-4/0W-fajr1I1WbdCs5OSrrMVUr60ZNvID8UiyEe2Fp9jdS45Lq2pEhPz5yEpqosnTWeSsLisMErF7d_E0fjJuGzTQcGv48RMoFtqWOm7xWxXGdy6OAiTRI2LeccU-Ai_sTL0KC03PH7AZNyVKjm2tvNsa-1HudJJONIgCo7c1bwf69VJ0Mw1spuPvxVaDfCaH7?purpose=fullsize)](https://www.blog.trainindata.com/precision-recall-curves/)

| Actual / Predicted | Positive | Negative |
|--------|--------|--------|
| Positive | True Positive (TP) | False Negative (FN) |
| Negative | False Positive (FP) | True Negative (TN) |

### 23.1 Four important outcomes

- **True Positive\:** Correctly identifies a positive case.
- **True Negative\:** Correctly identifies a negative case.
- **False Positive\:** Incorrectly identifies a negative case as positive.
- **False Negative\:** Incorrectly identifies a positive case as negative.

### 23.2 Accuracy

$$
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
$$

Percentage of all predictions that are correct.

### 23.3 Precision

$$
\boxed{Precision=\frac{TP}{TP+FP}}
$$

Of all the cases predicted positive, how many were actually positive?

High precision means fewer false positives.

### 23.4 Recall

$$
\boxed{Recall=\frac{TP}{TP+FN}}
$$

Of all actual positive cases, how many did the model identify?

High recall means fewer false negatives.

### 23.5 F1 Score

$$
\boxed{F1=2\frac{Precision\times Recall}{Precision+Recall}}
$$

F1 is the harmonic mean of precision and recall.

It is useful when both false positives and false negatives matter.

**Application insight\:**

- Fraud detection may prioritize recall to catch more fraud.
- Spam filtering may prioritize precision to avoid blocking genuine emails.
- Medical screening may prioritize sensitivity/recall for initial detection.

---

# PART 6 - CLASSICAL MACHINE LEARNING ALGORITHMS

## 24\. K-Nearest Neighbors (KNN)

KNN is a supervised learning algorithm used for classification and regression.

It predicts an unknown sample based on the closest samples in the training dataset.

### 24.1 Working principle

1. Select a value of K.
2. Calculate the distance between the new sample and existing samples.
3. Identify the K closest neighbors.
4. For classification, use majority voting.
5. For regression, commonly average their target values.

[![K-Nearest Neighbors (KNN): A Simple Yet Powerful Machine Learning Algorithm | by SamriddhiRuhela | Medium](https://images.openai.com/static-rsc-4/uYhRig3ulXLzaJOYLmWmXIBHnpO4EXuX8gtyzc3M4zzG2zTDE4up-FLESEKqwoO0rznRQTeDDUWhTlONF9Jx7QX2JhOEArMNSlaivhzQPajvv5ZLxI3twASy5C5Wh8hQtQkBcXxq5lASJWVnmlORraxOLa_Nk96WoXvME85H2itOv_ogUcydGB0ckUxGD_Sy?purpose=fullsize)](https://medium.com/%40ruhelasamridhi/k-nearest-neighbors-knn-a-simple-yet-powerful-machine-learning-algorithm-c3a3bd83057a)

Example\:

If K = 5 and the five nearest points contain\:

- 3 cats.
- 2 dogs.

The new sample is classified as a cat.

### 24.2 Distance calculation

Euclidean distance\:

$$
d=\sqrt{\sum_{i=1}^{n}(x_i-y_i)^2}
$$

### 24.3 Advantages

- Simple to understand.
- No complex training phase.
- Can model nonlinear decision boundaries.

### 24.4 Limitations

- Prediction can be slow on large datasets.
- Requires storing training data.
- Sensitive to feature scaling.
- Performance depends on the choice of K and distance metric.

## 25\. Decision Tree

A decision tree is a supervised learning algorithm that makes predictions through a sequence of decision rules.

It resembles a flowchart or a game of 20 questions.

Example\:

```text
Is sender in contacts?
      |
   No |
      v
Contains "free crypto"?
      |
   Yes
      |
      v
   SPAM
```

[![The Ultimate Guide to Decision Trees for Machine Learning — Blog | Keboola](https://images.openai.com/static-rsc-4/crh-HBbP5tFMUMsftsumWyOYWtD1uvXSS9uayHHsYbX3a3ubC9oabfG8_eHSoAZJGjooUK-N4dbrxhoFBFvdf1oq6-knmmcYz9RGLzq0Y0wnJqyEzBxDJzLUHE8nphtnr5eBJklQINqSa1o3An8gbZp2O7gGSVZBkD_1qyXrHltB_UF6kuRT6I1uktde_SyC?purpose=fullsize)](https://www.keboola.com/blog/decision-trees-machine-learning)

### 25.1 Components

- Root node: Starting point.
- Internal node: Decision condition.
- Branch: Outcome of a decision.
- Leaf node: Final prediction.

### 25.2 How it works

The algorithm selects features and splitting conditions that separate the data effectively.

Common split criteria include\:

- Gini impurity.
- Entropy.
- Information gain.

### 25.3 Advantages

- Easy to interpret.
- Handles nonlinear relationships.
- Requires relatively little feature scaling.

### 25.4 Disadvantages

- Can overfit.
- Small data changes can produce a different tree.
- Very deep trees can become difficult to interpret.

## 26\. Ensemble Learning

Ensemble learning combines multiple models to produce a stronger prediction.

The central idea is that multiple models can collectively perform better than an individual model.

### 26.1 Random Forest

Random Forest combines many decision trees.

Each tree is trained using a random bootstrap sample and a random subset of features at each split.

For classification, trees vote.

For regression, predictions are commonly averaged.

[![Introduction to Random Forest](https://images.openai.com/static-rsc-4/QPIwUDug5bNvvQ5XHn6hBQMkZohMi9RNMbV0hyYfhzPHfRLC1ELatmgmeyym_zG2v8rtDjX0vtCwtcOqjA28hI-I1ip0SFOW751lo53RUoTMDENaMEPTO0Mr6IINxv18WiBFwA1oxof27x5jSCKBI-1-LDiGQ2pNeAfmIaLiucfYoyTBHan8VZ1JH7lWYJSK?purpose=fullsize)](https://www.linkedin.com/pulse/introduction-random-forest-omkar-sutar)

Advantages\:

- Reduces variance.
- Often improves generalization.
- Handles complex feature relationships.
- Usually more robust than an individual decision tree.

### 26.2 Gradient Boosting

Gradient boosting builds models sequentially.

Each new model attempts to improve the errors or residuals of the existing ensemble.

[![GBM vs XGBoost vs LightGBM vs CatBoost](https://images.openai.com/static-rsc-4/kiblOKmg0QQWGWFXl3rdGWQL9tNw6lWjR0hTAv7tsWlAnOXwiApDyAoMCJ_2def5CcaqYYIuHgi1VoIVjN7Vj7wvzPVCZrGTXhMT5Snn8cMokaeKtsfdcO7uSv93X7neOYzqz-4tzp7HLOAbepU11Qtz4oAbWjJ9TSj59rdmx9KsIfuUyiYFXSww1kfwFql1?purpose=fullsize)](https://newsletter.theaiedge.io/p/gbm-vs-xgboost-vs-lightgbm-vs-catboost)

Popular implementations\:

- XGBoost.
- LightGBM.
- CatBoost.

**Random Forest vs Gradient Boosting**

| Random Forest | Gradient Boosting |
|--------|--------|
| Trees are largely independent | Trees are built sequentially |
| Uses averaging or voting | Adds corrective models |
| Mainly reduces variance | Can reduce bias and variance |
| Easier to tune in many cases | Often needs careful tuning |

---

# PART 7 - MODEL GENERALIZATION

## 27\. Overfitting

Overfitting happens when a model learns the training data too closely, including noise and accidental patterns.

It performs very well on training data but poorly on unseen data.

Example: A student memorizes answers to practice questions without understanding the subject.

[![Overfitting And Underfitting: Regularization(L1 & L2), Drop Out, Early Stopping, And Data Augmentation | by Fraidoon Omarzai | Medium](https://images.openai.com/static-rsc-4/HfDurBstlZmJH-vXvLjFU9WZAdmd7dIiEGgQ2Ue6WRCu4aZYNIIiiQdKOQG9U22WCNPURFQonfqyKwPFhiXo0rqfTNXzbyxRwppMXmDEUw-0hvmU-ve2mcjrLN0YCw0Kh55B2tCy-YPRb_x13oyTMoKDJ_ggZsdxrumYH7EdUPWcUCUP1XExVzaRaFyh6dM_?purpose=fullsize)](https://medium.com/%40fraidoonomarzai99/overfitting-and-underfitting-regularization-l1-l2-drop-out-early-stopping-and-data-6139aff3066e)

Common causes\:

- Excessive model complexity.
- Too little training data.
- Too many training epochs.
- Weak regularization.

## 28\. Underfitting

Underfitting happens when a model is too simple to learn the underlying patterns.

It performs poorly on both training and unseen data.

[![The Ultimate Machine Learning Cheat Sheet for Non-Specialists | ML4Industry energy Blog | ML4Industry](https://images.openai.com/static-rsc-4/4J_CsjjS8J9XyJRD5QHghS7nlTs3uuTsEpseMLDmWT_7YV1HoFcW46fy55W_DiedWKK7lmue1IQN_sdd5FVX9G-8Jz1q0D19_oeEZFB9naCX_wqutfA5qf6nzPRay2qU_1xgZKGl2ddTDjROIk3_9WITf6M7qVTpLKzohbR4oK6NlI2zb5yBEwKzjdgamvxB?purpose=fullsize)](https://www.ml4industry.com/energy/blog/ultimate-machine-learning-cheat-sheet-for-non-specialists)

Common causes\:

- Model is too simple.
- Insufficient training.
- Poor feature selection.
- Excessive regularization.

## 29\. Generalization

Generalization is the ability of a model to perform well on data it has never seen before.

This is the main objective of machine learning.

| Condition | Training performance | Test performance |
|--------|--------|--------|
| Underfitting | Poor | Poor |
| Good generalization | Good | Good |
| Overfitting | Very good | Poor |

## 30\. Training, Validation and Test Datasets

Data is commonly divided into three parts.

[![Image](https://images.openai.com/static-rsc-4/KRfdzWCO2wxUVryVp76Q2aatjjnGPd_NPY0UKAhmy3QnjO-0w90JnBVKyeyYFErFQj7fZ5wAiFe7IE3Xj13JO_2QJHKLi2fmcc8T0LRS3VD3FCCFkcyFK6jvFLcRneSOmAD4xIccmaHPCIhDhVvhK6Jj6I7COrR3H8ghgft4-JsGNUUcEHFXRzOO_LV-m1Kx?purpose=fullsize)](https://notes.kodekloud.com/docs/PyTorch/Working-with-Data/Building-Data/page)

**Training set**

Used to learn model parameters.

**Validation set**

Used to tune hyperparameters and compare models.

**Test set**

Used for final evaluation on data not used during training or model selection.

Example split\:

- 70% Training.
- 15% Validation.
- 15% Testing.

These percentages are illustrative, not mandatory.

Avoid repeatedly tuning the model based on test-set results because this leaks information from the test set into model selection.

## 31\. Bias-Variance Tradeoff

The bias-variance tradeoff explains the balance between model simplicity and model flexibility.

**High bias\:**

- Model is too simple.
- Makes systematic errors.
- Often underfits.

**High variance\:**

- Model is too sensitive to training data.
- Changes significantly with small dataset variations.
- Often overfits.

The goal is to balance bias and variance to achieve good generalization.

---

# PART 8 - UNSUPERVISED AND SELF-SUPERVISED LEARNING

## 32\. Unsupervised Learning

Unsupervised learning works with data that does not have manually provided target labels.

The model identifies structures, patterns or relationships within the data.

Major applications\:

- Clustering.
- Anomaly detection.
- Dimensionality reduction.

## 33\. K-Means Clustering

K-Means is an unsupervised learning algorithm that groups data points into K clusters.

[![The Story of Clustering: How Machines Learned to Group Things | by Sai Sandeep Chenna | Medium](https://images.openai.com/static-rsc-4/SeQ_Wf-wheK6U9MS66SRb9mw6l-AqZF6C4V4uR0wLoBxcztBHllpEw96GSjLaGJc4SpkDA4ZjzC20NqYxPiIAfdyQbE4iZ2ZG93L1So2LJiLtGTYFIh79KBxHP-BsSQ_qSfj9Z0AX3MoxOtTHtovkPMJqE_ZKM47L4jM4IGz-v9bi9qAf3QmmplYWTGzEkWf?purpose=fullsize)](https://medium.com/%40saisandeepchenna/the-story-of-clustering-how-machines-learned-to-group-things-3ec08b39c0bc)

### 33.1 Working steps

1. Choose the number of clusters K.
2. Initialize K cluster centers (centroids).
3. Assign each point to the nearest centroid.
4. Calculate the mean position of the points in each cluster.
5. Move each centroid to its new mean position.
6. Repeat until assignments or centroids stabilize.

### 33.2 Applications

- Customer segmentation.
- Grouping similar products.
- Image compression.
- Data exploration.

## 34\. Anomaly Detection

Anomaly detection identifies observations that differ significantly from normal patterns.

Example\:

A bank notices a transaction from a country where a customer has never previously made purchases.

The transaction may be flagged for investigation.

Applications\:

- Fraud detection.
- Industrial fault detection.
- Network intrusion detection.
- Sensor monitoring.

## 35\. Dimensionality Reduction

Dimensionality reduction reduces the number of features while attempting to retain important information.

Example\:

Reducing a dataset with 1000 features to 50 features.

Benefits\:

- Lower computational cost.
- Easier visualization.
- Reduced redundancy.
- Potentially improved model performance.

### 35.1 Principal Component Analysis (PCA)

PCA stands for Principal Component Analysis.

It identifies orthogonal directions of maximum variance in the data.

These directions are called principal components.

[![What is Dimensionality Reduction? - AIML.com](https://images.openai.com/static-rsc-4/5C2YosH5hivxw0pIKukOVkDU6BU7rsUjvocF0M0LIJhYBldrIbiKXXZcbYFk321CpR7EmUrLWIPubAOf42atfG-Tk_Mv1Ipjx3GFFXoJ-xZWnJ02TrCCeMfEZQoxjEC4hC3a0tdj6Ypg7XxXHZGBnzFqhizqsDIg-GrO8KRBvAeVz6bOxhybUcOTJorYyvUH?purpose=fullsize)](https://aiml.com/what-is-dimensionality-reduction-2/)

Working principle\:

1. Center and generally scale features as appropriate.
2. Calculate the covariance structure.
3. Find eigenvectors and eigenvalues.
4. Select the most important principal components.
5. Project the data onto the selected components.

PCA helps reduce dimensions while retaining as much variance as possible.

## 36\. Self-Supervised Learning

Self-supervised learning is a learning approach where training targets are automatically generated from the data itself.

Example\:

Sentence\:

"The cat is sitting on the \_\_\_."

The model is trained to predict the missing word.

The original sentence provides the training target, so manually labeling every example is unnecessary.

[![What is LLM Fine-Tuning? – Everything You Need to Know \[2023 Guide\]](https://images.openai.com/static-rsc-4/x4NP5fy7lAS7L1xkvv4MdQEheJ_feII-6Mdrx9vdxZxRgfi8WuliVi5uUYff2a0mC9huG2_E9wT8xVHHg5ayB8oI3RVajjc0YAzvvng7y37wYKOsdXiUv83UFKsl6PgPybDo_x1SxnXaMIB7AoLIwxINb6ZHmHDroryDP90wLTdV0m-1zN2p9ih280XKMece?purpose=fullsize)](https://kili-technology.com/blog/the-ultimate-guide-to-fine-tuning-llms-2024)

This technique is important in modern language model pre-training.

**Difference\:**

| Supervised learning | Self-supervised learning |
|--------|--------|
| Uses manually or externally supplied labels | Generates targets from the data |
| Example: Labeled cat/dog images | Example: Predict missing words |
| Labeling may be expensive | Can exploit large unlabeled datasets |

---

# PART 9 - NEURAL NETWORKS AND DEEP LEARNING

## 37\. Why Do We Need Neural Networks?

Traditional algorithms often depend on manually designed features.

This is called feature engineering.

Example: To recognize a cat, a programmer might try to define\:

- Ear shape.
- Eye shape.
- Fur texture.
- Body shape.
- Edge patterns.

Designing all useful features manually is difficult.

Neural networks can learn useful representations directly from data.

## 38\. What is an Artificial Neural Network (ANN)?

An artificial neural network is a computational model made of interconnected artificial neurons organized into layers.

It is loosely inspired by biological neural systems.

[![AI & Related Terms | AI Toolkit](https://images.openai.com/static-rsc-4/Ei8IjTSSozLgsOrHFXVmPL8vOwyQJYQr_RLuSh8W4NPoMrs85mMjTdXfFHXchwmMLMPlZJStQtXoZiG4CRsugFfiwNw4h309ljTmMQ6NbNcnqjPFdvFaCuAYdsFhGcQTOs6yLcKbqyWHxYFsjThvCbXelaAeAfe0KtPkutLtNbRz9iFM8S4OH53OdB3HSxtS?purpose=fullsize)](https://www.ai-lawenforcement.org/guidance/techrefbook)

Main components\:

1. Input layer.
2. Hidden layers.
3. Output layer.

### 38.1 Artificial neuron

A neuron receives inputs, multiplies them by weights, adds a bias and applies an activation function.

Mathematical representation\:

$$
\boxed{y=f(w_1x_1+w_2x_2+\cdots+w_nx_n+b)}
$$

Where\:

- $x_i$ \= Inputs.
- $w_i$ \= Weights.
- $b$ \= Bias.
- $f$ \= Activation function.

[![Neural Networks 101 — James Le](https://images.openai.com/static-rsc-4/tOkgYkLD0e-3f0u0ihz1-Dv0LJraourLuk_xxnv1r1PhvVMOfLhp1i-hj4cwmiJQpTZCojbWKLFVpXojaIUh-7AQDtvSC32vK2nKyfqtCnXO3hxwbil99oGIeleW3SsI7yW2Anqrgn-5ciIsZ0ypj8trczcgCNBx8zyOgHZeOAC2mtwaw_WyGGNawKaZ1ga8?purpose=fullsize)](https://jameskle.com/writes/neural-networks-101)

## 39\. Perceptron

A perceptron is a basic artificial neuron.

It computes a weighted sum and applies an activation function.

A single perceptron with a step activation can solve linearly separable classification problems.

Limitation: A single-layer perceptron cannot solve problems such as XOR without additional nonlinear structure.

## 40\. Layers in a Neural Network

**Input layer\:** Receives the input features.

**Hidden layers\:** Learn intermediate patterns and representations.

**Output layer\:** Produces the final prediction.

When a neural network contains multiple hidden layers, it is generally described as a deep neural network.

## 41\. Why Are Activation Functions Necessary?

Suppose every layer performs only linear operations.

Even after stacking many layers, the overall result is still a linear transformation.

Therefore, the network cannot learn sufficiently complex nonlinear relationships.

Activation functions introduce nonlinearity.

## 42\. ReLU Activation Function

ReLU stands for Rectified Linear Unit.

$$
\boxed{ReLU(x)=\max(0,x)}
$$

Behavior\:

- If input is negative, output is zero.
- If input is positive, output equals the input.

[![Activation Functions and Neural Networks — Picsellia](https://images.openai.com/static-rsc-4/UGpR3mZt8s5FAaRyLn_uLrIKuw9OeNpMbn3z_k_rc4l5kGklYrrFy_vQLeVAN3Ufk43Yuuoc4BQWczKDrh0XEXr5JqsUp87kIMygtOMGNpEuHBQ9sWpPm2B24-pinij68P_SUO3IfchWNC5BZzwsoPxUx8WIfcKNnhXtvf2-6M5kyMWe2nzt8QQZUkQ48OJH?purpose=fullsize)](https://www.picsellia.com/post/activation-functions-and-neural-networks)

Example\:

| Input | ReLU output |
|--------|--------|
| \-5 | 0 |
| \-2 | 0 |
| 0 | 0 |
| 3 | 3 |
| 8 | 8 |

Advantages\:

- Simple computation.
- Computationally efficient.
- Helps address some gradient saturation problems associated with sigmoid.

Limitation: Neurons can become inactive if they consistently receive negative inputs. This is known as the dying ReLU problem.

## 43\. Universal Approximation Theorem

The universal approximation theorem states, under suitable mathematical conditions, that a sufficiently wide neural network with an appropriate nonlinear activation function can approximate a broad class of continuous functions on compact domains.

**Important\:** It does not guarantee that training will find the required weights, that the network will generalize well, or that a small network can represent every function accurately.

## 44\. Forward Propagation

Forward propagation is the process of passing input data through the neural network to produce an output.

Steps\:

1. Input enters the network.
2. Weights are multiplied by inputs.
3. Biases are added.
4. Activation functions are applied.
5. Data moves through subsequent layers.
6. Output layer generates the prediction.

$$
Input\rightarrow Hidden\ Layers\rightarrow Output
$$

## 45\. Backpropagation

Backpropagation is an algorithm used to calculate gradients of the loss with respect to neural network parameters.

It applies the chain rule of calculus, working backwards from the output layer towards earlier layers.

[![42. Backpropagation: How Neural Networks Learn | by Kiran vutukuri | Medium](https://images.openai.com/static-rsc-4/mQV-o98uRMmU-gxShc1AP6eSzjwnmG4-LEQ559-T4iSPTSkB2QmKkTTvZZObiVQCRF9qUHwbsV21F2CEgDELc80QnoXwOXZ63TQXUgIcfgwNC-76jnvQxQ0YTU19evIue9rwWv2Xd6kIdVUpdnWvcoKZGxWhwc3_nlwEyhGoq-unX-Z-48SvLlDftVWNgfio?purpose=fullsize)](https://medium.com/%40kiranvutukuri/42-backpropagation-how-neural-networks-learn-f4a4a1270dd5)

### 45.1 Working

1. Perform forward propagation.
2. Calculate the loss.
3. Calculate gradients using the chain rule.
4. Propagate gradient information backwards.
5. Update weights and biases using an optimizer.
6. Repeat.

**Important distinction\:**

- Backpropagation calculates gradients.
- Gradient descent uses gradients to update parameters.

Frameworks such as PyTorch and TensorFlow automate these calculations using automatic differentiation.

## 46\. Vanishing and Exploding Gradients

Deep neural networks can experience gradient problems during backpropagation.

### 46.1 Vanishing gradient

Gradients become extremely small as they propagate backwards.

Consequences\:

- Early layers learn very slowly.
- Training becomes difficult.
- Long-range dependencies can be difficult to learn in some architectures.

### 46.2 Exploding gradient

Gradients become excessively large.

Consequences\:

- Unstable parameter updates.
- Large fluctuations in loss.
- Numerical overflow or NaN values.

[![Understanding Vanishing and Exploding Gradients in Deep Learning | by Oluwaseyi Akinsanya | Medium](https://images.openai.com/static-rsc-4/LY8cMC2k_iKtqor3TguQJ2Nwl6Jlm3kxM81U7YW8og7jTom8CZM-2Petd8nzigAC82kdkk1gN5av9NM9A5NLPzwwOwzTqMSsmHS1mdQyBX7BVcDvsMN2al3Gz99vX0dD8-1vJ-_U-elH9FNsqiC8BsPAMGzpEpvNVseHucz_bWDQzEb8WQYqEUbbEbnt2JxG?purpose=fullsize)](https://medium.com/%40seyiakinsanya3/vanishing-and-exploding-gradients-problems-in-deep-learning-e6a1591a1c44)

### 46.3 Solutions

- Appropriate weight initialization.
- Normalization layers.
- Residual connections.
- Gradient clipping, particularly for exploding gradients.
- Suitable activation functions and architectures.

## 47\. Residual Connections

Residual connections provide shortcut paths that allow information and gradients to pass across layers.

[![Residual Networks (ResNet) - Deep Learning - GeeksforGeeks](https://images.openai.com/static-rsc-4/b5QNbChIexvmaYEU11mcGxIidZ5i1EXRJXDr4CHCiZQi1XD_NHkjMrxW7e-q8SuXpsfHO_qYOZjPhBdShMIOoLcVnVVUBB8wtmABvDZfaZiHFuqD0eci86CQkee9TCidQw1QVukfbuSC6zG8XITje-T0dzeuF6BJHostzEoI8gtWiFNcwNPwueFp0q1ItnMy?purpose=fullsize)](https://www.geeksforgeeks.org/deep-learning/residual-networks-resnet-deep-learning/)

A simplified residual block is\:

$$
\boxed{y=F(x)+x}
$$

Where\:

- $x$ \= Original input.
- $F(x)$ \= Transformation performed by the layers.
- $y$ \= Combined output.

These connections helped make very deep networks easier to train.

## 48\. Regularization

Regularization reduces overfitting by discouraging unnecessarily complex models.

### 48.1 L1 Regularization

Adds the absolute values of weights to the loss.

$$
L_{total}=L_{original}+\lambda\sum_i|w_i|
$$

It can encourage sparse solutions, where some weights become exactly zero.

### 48.2 L2 Regularization

Adds squared weights to the loss.

$$
L_{total}=L_{original}+\lambda\sum_iw_i^2
$$

It discourages excessively large weights.

### 48.3 Dropout

Dropout randomly disables selected neurons during training.

[![Enhancing Deep Learning Efficiency with the Dropout Technique | by Sumit Sah | Medium](https://images.openai.com/static-rsc-4/kL1yCrvbffKrrrbkxtYdunTv0SpfHxNXUlurTkSClI0XoKPbGGSGCZzcMoALXaF6vemy3fD6OuAvSBaTDil1OtGucHAXO3NdLvG7Qz0cw70Iu9igh9Bl9bS_50YpkVuuvEcCOQZOzJfUZKSKLMk1p545YVMywy1MnxP_nxjRiyGmxK9kGpApnoP9hgG5vlrr?purpose=fullsize)](https://medium.com/%40er.sumitsah/enhancing-deep-learning-efficiency-with-the-dropout-technique-8d4cdcbd724)

Benefits\:

- Reduces dependence on individual neurons.
- Encourages more robust representations.
- Helps control overfitting.

Dropout is generally disabled during standard inference, with appropriate scaling handled by the implementation.

### 48.4 Early stopping

Training is stopped when validation performance stops improving.

If validation loss starts increasing while training loss continues decreasing, it may indicate overfitting.

## 49\. Matrix Multiplication in Neural Networks

Neural networks are heavily based on matrix operations.

A layer can be represented as\:

$$
\boxed{Y=f(XW+b)}
$$

Where\:

- $X$ \= Input matrix.
- $W$ \= Weight matrix.
- $b$ \= Bias vector.
- $f$ \= Activation function.

Matrix multiplication allows many neuron calculations to be performed efficiently in parallel.

---

# PART 10 - GPU AND DEEP LEARNING REVOLUTION

## 50\. CPU vs GPU

**CPU (Central Processing Unit)**

- Designed for general-purpose computing.
- Usually contains a smaller number of powerful cores.
- Good at sequential and varied tasks.

**GPU (Graphics Processing Unit)**

- Designed for highly parallel computation.
- Contains many processing units.
- Efficient for large-scale matrix operations.

[![Why are AI models trained on GPUs, not CPUs? | Daniel Lee](https://images.openai.com/static-rsc-4/Povq13RBR2Xu8uOjP_kKIpyTViHAI4yeGDr6pDw3wlAmoZj1s8ZVu8-HfNqW2Qk8i74xGNje15wgtG-i1D9bI42Z_x_oaiJrdr4Ld0LMr_RJN2sDteykXUXFb6b_2cgKOaD8RSS-QMBYxtyFSXe48SNS7-x_BXRLHtZLUhtedtpem6A3I7MN2mIiow8JhXOg?purpose=fullsize)](https://www.linkedin.com/posts/danleedata_why-are-ai-models-trained-on-gpus-not-cpus-activity-7404533398070935553-xj-a)

### Why are GPUs useful in machine learning?

Neural networks perform large numbers of multiplication and addition operations.

GPUs can execute many such operations simultaneously.

This significantly accelerates many deep learning workloads.

## 51\. AlexNet and the Deep Learning Boom

AlexNet was a landmark convolutional neural network introduced in 2012.

It achieved a major breakthrough in the ImageNet Large Scale Visual Recognition Challenge.

Important points\:

- Used deep convolutional neural networks.
- Trained using two NVIDIA GPUs.
- Demonstrated the power of GPU-accelerated deep learning.
- Helped accelerate modern computer vision research.

The growth of deep learning was driven by the combination of\:

1. Large datasets.
2. Powerful GPUs.
3. Improved algorithms and architectures.

---

# PART 11 - CONVOLUTIONAL NEURAL NETWORKS

## 52\. Why Do We Need CNNs?

Consider an image with dimensions\:

$$
1000\times1000\times3
$$

Number of values\:

$$
1000\times1000\times3=3,000,000
$$

If every input value connects to 1000 neurons in a fully connected layer\:

$$
3,000,000\times1000
$$

This requires 3 billion weights, excluding biases.

This is computationally expensive and ignores the spatial structure of images.

CNNs solve this problem by using local filters with shared weights.

## 53\. What is a CNN?

A Convolutional Neural Network is a deep learning architecture particularly effective for image and spatial data processing.

Main operations\:

- Convolution.
- Activation.
- Pooling.
- Fully connected prediction layers.

[![Teaching Machines to See: Inside Convolutional Neural Networks | by Krithick Bala | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/4_0_roxlYvyPBxaAHkXaxhRr_9jtLyOrRHQLPYYsxXLr1y0vXZQHIFhVBhdsD9ILFRA3u9bka62fDeBgxDQ8MNVg28fLJaSHL4fbWmesubh8a8CfDcRd7YHW9SRks7yimSQtheXmOX2RGXGoUKSlU-ge_-8x2TiehymNBTYoup_SrUX3XI4-NsyUGF6FXEEM?purpose=fullsize)](https://medium.com/%40krithickrobotics7/teaching-machines-to-see-inside-convolutional-neural-networks-e636d866b6f6)

## 54\. Convolution and Filters

A filter, also called a kernel, is a small grid of learnable weights.

Example: A 3 × 3 filter.

$$
\begin{bmatrix}
1&0&-1\\
1&0&-1\\
1&0&-1
\end{bmatrix}
$$

The filter slides across the input image.

At each location\:

1. Multiply filter values by corresponding pixel values.
2. Add the products.
3. Produce an output value.
4. Move to the next location.

[![Convolutional Neural Network (CNN) Architecture Explained in Plain English Using Simple Diagrams](https://images.openai.com/static-rsc-4/1TSSlTFL2SWfqA1xMhQXV5nGXrdZ18HY79uWwKkTa6hEt6hZn3R4MUyHfqjimI0p3TZucvQ_VWjft3UmJcsoqwxJpkc_moxP6IYkMKZcYM_PJOjJa6aN-zKqJXaWQJb9LSSeGTu5xqo9GRlEDlmG7QbL1yrjpk8fmakRU7PTbI7orksEBBdgCwIUDPHqDDNt?purpose=fullsize)](https://readmedium.com/convolutional-neural-network-cnn-architecture-explained-in-plain-english-using-simple-diagrams-e5de17eacc8f)

Filters can learn patterns such as\:

- Vertical edges.
- Horizontal edges.
- Textures.
- Shapes.
- More complex image structures.

### 54.1 Weight sharing

The same filter weights are reused across different image locations.

This reduces the number of parameters and allows the model to detect similar patterns in different locations.

## 55\. Pooling

Pooling reduces the spatial dimensions of feature maps.

A common example is max pooling.

It selects the largest value in each local region.

Example\:

$$
\begin{bmatrix}
1&3\\
2&4
\end{bmatrix}
\rightarrow4
$$

[![CONVOLUTIONAL NEURAL NETWORK (CNN) | by Gayathri siva | Medium](https://images.openai.com/static-rsc-4/JO8DwPcAY-lKrh4D7_NR927ErZ0gqaNU0hMLXng1nsWIAd7X-We2iHMqD-2xQvp76w85tvihf-STvh67Wrm96oy-c9wlFzhc_CwL5HchO1DaKWTEz5LqETUlKdK8Er9gFqWMfPirLX7ATDw8q6nNLmVe8iuOPkTehuoo7GecXPodWeA_v_eq3rGkrGOK4T6d?purpose=fullsize)](https://gayathri-siva.medium.com/convolutional-neural-network-cnn-71c85e8c4ec2)

Advantages\:

- Reduces computation.
- Reduces spatial resolution.
- Can provide some tolerance to small shifts.

## 56\. Hierarchical Feature Learning

A CNN can learn increasingly complex patterns.

| Network depth | Possible learned features |
|--------|--------|
| Early layers | Edges and simple lines |
| Intermediate layers | Textures and shapes |
| Deeper layers | Eyes, ears and object parts |
| Final layers | Object-level patterns and categories |

A cat recognition model can learn these features automatically through training.

---

# PART 12 - TEXT REPRESENTATION AND EMBEDDINGS

## 57\. How Do Computers Understand Text?

Computers cannot directly process human language as meaning.

Text is converted into numerical representations.

The first important step is tokenization.

## 58\. Tokenization

Tokenization divides text into smaller units called tokens.

A token can be\:

- A complete word.
- Part of a word.
- A punctuation mark.
- Another text unit.

Example\:

```text
unbelievable
      |
   un + believe + able
```

The exact splitting depends on the tokenizer.

Every token is assigned an ID from a vocabulary.

Example\:

| Token | Token ID |
|--------|--------|
| cat | 1254 |
| dog | 2345 |
| house | 789 |

Token IDs are identifiers, not measurements of semantic similarity.

## 59\. Embeddings

An embedding is a numerical vector representing a token, word, sentence or other data object.

Example\:

$$
Cat=[0.2,0.7,0.1,0.9]
$$

$$
Dog=[0.3,0.6,0.2,0.8]
$$

In a learned embedding space, semantically related items may have similar vector representations.

[![3Blue1Brown - Transformers, the tech behind LLMs | Deep Learning Chapter 5](https://images.openai.com/static-rsc-4/MC8NOErv6MYAdhxUALrJSaz8-Y18Qxd1mCQyOauOjwPjVQHf2SLO4bT96Cr56hPrQSLwurwJF87lGJRkwCzzguL5iz0v6AkF6CwJNtih_3LqJ_RNSSFlI6BsJ3Om193qxaVTxAm7jr2HCEEqx5RL00IUOHj80ENV1NNpdCwQkZo6aw27-FbnKx1ZlXqpnKU5?purpose=fullsize)](https://www.3blue1brown.com/lessons/gpt)

### 59.1 Semantic relationships

Embedding spaces can encode meaningful relationships.

A famous illustrative relationship is\:

$$
King-Man+Woman\approx Queen
$$

This is an example of geometric relationships in some learned embedding spaces, not a universal exact rule.

### 59.2 Applications of embeddings

- Search engines.
- Recommendation systems.
- Semantic search.
- Document similarity.
- Chatbots.
- Retrieval-augmented generation.

---

# PART 13 - SEQUENCE MODELS AND ATTENTION

## 60\. Why Does Word Order Matter?

Consider\:

- Dog bites man.
- Man bites dog.

Both contain the same words, but their meanings are different.

Therefore, language models must account for sequence and context.

## 61\. Recurrent Neural Networks (RNNs)

RNNs are neural networks designed to process sequential data.

They process one token or time step at a time and maintain a hidden state containing information from earlier steps.

[![James Haku Yamada | Professional Portfolio](https://images.openai.com/static-rsc-4/Ft2gmTC3cvzP0cUBFYwr3JxuYv8bjUEm7FiOAcxR8rFgI6lyktPxsYLbPp0upyilG-jGj_6iMcozuKekVf-wZPqWPlLSpcHeHjEpAapaLsxyDxStOq7eiBLtUI8YBDQ9AcrfGWrZ-NU12RsDzWw9tk21TZw8uuz7b4UP018dCjw2wtNhqfgHmeZZrUf4pKFZ?purpose=fullsize)](https://jameshakuy.github.io/)

### 61.1 Working principle

1. Receive the first token.
2. Process it and update the hidden state.
3. Receive the next token.
4. Combine the new input with the previous hidden state.
5. Continue through the sequence.

### 61.2 Limitations

- Long-range information can be difficult to preserve.
- Standard RNNs can suffer from vanishing and exploding gradients.
- Sequential processing limits parallelization across time steps.

## 62\. Attention Mechanism

Attention allows a model to identify which parts of an input sequence are most relevant when processing a particular token.

The central idea\:

Instead of relying only on a running summary, let each token directly consider other tokens in the sequence.

Example\:

"The animal didn't cross the street because it was too tired."

To interpret "it", the model needs to consider the relevant earlier context, particularly "animal".

[![Technical Foundations of Modern AI](https://images.openai.com/static-rsc-4/ShzHAFjbXwUSs03i51w1Xlg4IEDlH_oJt_TJwF7n11tklg4zrrG46_X7uK-LGRIQhpALEm6WWb3l-86cIUf7W4GZfSSRHdiexRw_9_8AhkRbbM_ps4Y-jD-MyvX5Ynn9J0fwgfYCpikpl0W_5r3tGzwuTav3EePIi3TNhONQTxr5wjPY6c7WjQAgqNpkUgzU?purpose=fullsize)](https://ai.porg.dev/slides/02-technical-foundations.html)

## 63\. Query, Key and Value (QKV)

The attention mechanism uses three vectors.

**Query (Q)\:** What information is this token looking for?

**Key (K)\:** What information does another token contain for matching?

**Value (V)\:** What information should be passed along if the token is relevant?

### 63.1 Scaled dot-product attention

$$
\boxed{Attention(Q,K,V)=softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V}
$$

Where\:

- $Q$ \= Query matrix.
- $K$ \= Key matrix.
- $V$ \= Value matrix.
- $d_k$ \= Dimension of the key vectors.

Working\:

1. Compare queries with keys.
2. Calculate similarity scores.
3. Scale the scores.
4. Apply softmax to obtain attention weights.
5. Multiply the weights by value vectors.
6. Combine the relevant information.

## 64\. Multi-Head Attention

Multi-head attention performs several attention operations in parallel.

Each head can learn different relationships.

For example\:

- One head may focus on nearby words.
- Another may focus on grammatical relationships.
- Another may focus on long-distance dependencies.

[![How Transformer LLMs Generate Text: One Token at a Time | by alex buzunov | CodeX | Medium](https://images.openai.com/static-rsc-4/mtNbx0pBon84wCuWZndZLbvyRDBKc5t4w7MosS8yzFInFXiLEchOYM3kDIC4fJeCXNPNlTvYRBVgcD9n7vHAS_4I7rveVbWFzPprJcpZfygR6DEPmZZxT4J_7C568ojJHquUqG95-XJrVjM8tyzQcfW4bpZNhmsdr-S_9IGT6gAbGKAziYnvVkAPcpPAqmqQ?purpose=fullsize)](https://medium.com/codex/how-transformer-llms-generate-text-one-token-at-a-time-5531838bc2a1)

## 65\. Positional Encoding

Attention alone does not inherently represent token order.

Positional information is therefore added to token representations.

It helps distinguish\:

- Dog bites man.
- Man bites dog.

Positional representations can be implemented in different ways, including sinusoidal encodings and learned positional embeddings.

---

# PART 14 - TRANSFORMERS AND LARGE LANGUAGE MODELS

## 66\. Transformer Architecture

In 2017, researchers introduced the influential paper\:

**"Attention Is All You Need."**

This paper introduced the Transformer architecture.

A transformer combines\:

- Attention mechanisms.
- Feed-forward neural networks.
- Residual connections.
- Normalization.
- Positional information.

[![Transformer architecture: redefining machine learning across NLP and beyond](https://images.openai.com/static-rsc-4/gw7ekVmNKehoFKLK13y63SamB3WfenPv1WQX20DGSt3grRkXbEXkIi8p1m6cdiHzsrmeKVSoJXz0-LFIStX4lnM2_k8jQQcVXFr1YosoOMZnGtyLhu4VRmX60o7zjw2GoEA5gweLxYM2jjVIqX3932-6MlHwwQZsnmghaC4HJ_WPMRAsLbJ0eD4VkOzb9VcC?purpose=fullsize)](https://toloka.ai/blog/transformer-architecture/)

### 66.1 Transformer block

A simplified transformer block contains\:

1. Attention sublayer.
2. Residual connection.
3. Normalization.
4. Feed-forward network.
5. Another residual connection and normalization.

### 66.2 Why are transformers powerful?

- They model relationships between tokens.
- They can process many tokens in parallel during training.
- They support large-scale learning.
- They work with text, images and other modalities.

### 66.3 Attention computational cost

Standard full self-attention computes interactions between pairs of tokens.

For a sequence of length $n$, its attention-score computation scales approximately as\:

$$
O(n^2)
$$

Therefore, doubling sequence length can produce approximately four times as many attention interactions.

## 67\. Encoder vs Decoder

| Encoder | Decoder |
|--------|--------|
| Reads input context | Generates outputs autoregressively |
| Commonly uses bidirectional attention | Commonly uses causal attention |
| Useful for understanding tasks | Useful for text generation |
| Example: BERT | Example: GPT |

**BERT\:** Bidirectional Encoder Representations from Transformers.

**GPT\:** Generative Pre-trained Transformer.

## 68\. What is a Large Language Model (LLM)?

An LLM is a large neural network, commonly based on transformer architectures, trained on large collections of text and other data to model language.

It learns statistical relationships between tokens and can perform tasks such as\:

- Text generation.
- Summarization.
- Translation.
- Question answering.
- Code generation.
- Reasoning-related tasks.

[![How LLMs Generate Responses](https://images.openai.com/static-rsc-4/CJASLi9WbHPyZjti5kPqs3lEqLkieT3v1lytoCFoWNNL6Z0RTVh_i7uDchlTfamPXg6ZuBeXCQxUMwzJwG7ZyZlXjntz_v2VSi9YoGa4OSfiW7zL3WgMmKjgMwZmRVZxyp6aITdoUXVArzToxAvcNGb_nhlS_yE01qbJLN8eCdR01T-tUOCxxLppILIpUIRx?purpose=fullsize)](https://www.c-sharpcorner.com/article/how-llms-generate-responses/)

## 69\. Next-Token Prediction

A common training objective for autoregressive LLMs is predicting the next token.

Example\:

```text
The cat sat on the ...
```

The model calculates probabilities for possible next tokens.

Example\:

| Possible token | Illustrative probability |
|--------|--------|
| Mat | 40% |
| Sofa | 20% |
| Floor | 15% |
| Other tokens | 25% |

These numbers are illustrative.

The model learns by repeatedly predicting the next token in large training sequences.

## 70\. Pre-training

Pre-training is the initial large-scale training stage.

It commonly involves\:

1. Collecting large datasets.
2. Tokenizing the data.
3. Feeding token sequences to the model.
4. Predicting target tokens.
5. Calculating loss.
6. Updating parameters.

Through this process, the model learns language patterns and information represented in its training data.

## 71\. Scaling Laws

Scaling laws describe observed relationships between model performance and factors such as\:

- Number of model parameters.
- Amount of training data.
- Computational resources.

Under particular conditions, increasing these factors can produce predictable improvements in model loss.

However, simply making a model larger does not guarantee better performance on every task.

## 72\. Text Generation and Temperature

Once trained, an autoregressive LLM generates text one token at a time.

General process\:

1. Read the input prompt.
2. Predict the next-token probabilities.
3. Select a token.
4. Append it to the context.
5. Repeat.

### Temperature

Temperature controls how the model's probability distribution is adjusted during sampling.

| Temperature | Typical behavior |
|--------|--------|
| Low | More predictable outputs |
| Medium | More variation |
| High | More diverse and potentially less predictable outputs |

Temperature does not change the model's stored knowledge or retrain its parameters.

## 73\. Context Window

The context window is the amount of token information a model can process within a given context.

It acts somewhat like short-term working memory.

It can contain\:

- User instructions.
- Conversation history.
- Documents.
- Examples.
- Tool results.

## 74\. Prompt Engineering

Prompt engineering is the process of designing instructions and context to obtain more useful model outputs.

Effective prompts commonly include\:

1. Clear instructions.
2. Relevant background.
3. Expected output format.
4. Constraints.
5. Examples, when useful.

Example\:

Weak prompt\:

"Explain machine learning."

Better prompt\:

"Explain supervised learning for a beginner using simple language, a practical example, a comparison table and five interview questions."

## 75\. Hallucination

A hallucination occurs when an AI model generates information that is false, unsupported or fabricated while presenting it as if it were reliable.

Why does it happen?

LLMs are trained to model and generate patterns in data. Plausible language generation does not guarantee factual correctness.

Possible causes\:

- Missing knowledge.
- Ambiguous questions.
- Inaccurate context.
- Weak grounding.
- Unreliable retrieval.

**Important\:** Always verify important technical, financial, medical and factual information.

## 76\. Base Models and Instruction Tuning

A base model is a model after its initial pre-training stage.

It is primarily trained to model patterns in its training data, such as predicting the next token.

Instruction tuning further trains the model using examples of instructions and suitable responses.

[![Exploring Practical LLM Research In Class At MIT](https://images.openai.com/static-rsc-4/G9mnhI96-ME69zK95HrUPMsX7K3VSO9dSIAbiUsazkjWrsWoW9MsUB4uTKaUUG620FaEOD5XJyknQJM0AGrXSp5rIHEvDXpp3KMt9FFl1ZuxE_s0b_5st_AVfV_cGGij6kY482VuTCBpbWVQpVkT24la9RykV0tFMGt3S7OWOoffOgVkBDcxgdlZ2LY14RQM?purpose=fullsize)](https://www.forbes.com/sites/johnwerner/2025/01/10/exploring-practical-llm-research-in-class-at-mit/)

| Base model | Instruction-tuned model |
|--------|--------|
| Learns general data patterns | Learns to follow instructions |
| Next-token prediction objective | Uses instruction-response examples |
| May continue text unpredictably | More suitable for assistant interactions |

---

# PART 15 - REINFORCEMENT LEARNING

## 77\. What is Reinforcement Learning (RL)?

Reinforcement learning is a learning approach in which an agent learns to make decisions by interacting with an environment and receiving rewards or penalties.

It is based on trial and error.

[![Introduction | NullSpace](https://images.openai.com/static-rsc-4/0JgD3N-Hu7DJZGJJgGIHisP25bTPTmx9n4ZfZlowTDgfNcdgpuls4DljioqReOc1JnZqVa-3o4uTUv1pn0WUSsuCnKohtHAkbcaQfStSrGCLB-AebrqZv0Yuyx1jAUtjx9hNqCwrvRoYLDldNW9Fddr1p3G4UZWSpatoBkq9aEWX1FNtT6waH7SX0p3oKmfx?purpose=fullsize)](https://aquietzero.github.io/2023/10/28/reading/deep-reinforcement-learning-in-action/2023-10-28-introduction/)

## 78\. Main Components of Reinforcement Learning

| Component | Meaning |
|--------|--------|
| Agent | Learner or decision-maker |
| Environment | World in which the agent operates |
| State | Current situation |
| Action | Decision made by the agent |
| Reward | Feedback received |
| Policy | Strategy for selecting actions |

### 78.1 Working process

1. Agent observes the current state.
2. Agent selects an action.
3. Environment responds.
4. Agent receives a reward.
5. Agent observes the new state.
6. Agent improves its policy over time.

## 79\. Exploration vs Exploitation

This is one of the fundamental challenges in reinforcement learning.

**Exploration\:** Trying new actions to discover potentially better outcomes.

**Exploitation\:** Selecting actions already known to provide good rewards.

Example\:

- Always ordering your favorite pizza = exploitation.
- Trying a new restaurant = exploration.

A successful agent needs to balance both.

## 80\. Deep Reinforcement Learning

Deep reinforcement learning combines reinforcement learning with deep neural networks.

Neural networks can represent\:

- Policies.
- Value functions.
- Action-value functions.

Applications include\:

- Game-playing systems.
- Robotics.
- Autonomous decision-making.
- Control systems.

## 81\. Reward Hacking

Reward hacking occurs when an agent finds a way to maximize its reward without actually achieving the intended goal.

Example\:

An AI racing agent discovers that repeatedly hitting scoring targets is more rewarding than completing the race.

It maximizes the programmed score but fails to accomplish the intended task.

**Lesson\:** Reward functions must be designed carefully.

## 82\. RLHF - Reinforcement Learning from Human Feedback

RLHF is a technique used to align model behavior with human preferences.

Simplified process\:

1. Generate multiple responses.
2. Humans compare the responses.
3. Preference data is collected.
4. A reward model learns to predict preferences.
5. The language model is optimized using a reinforcement-learning method.

[![大模型如何可信？字节跳动研究的最新《可信赖的大型语言模型》综述，提出评估 LLMs 可信度时需要考虑的七大维度-腾讯云开发者社区-腾讯云](https://images.openai.com/static-rsc-4/N3d8Yq8BsmZWSmvxYADwStBZ9UDYHz0zyKkPVb33vDJyI1N4vfrgTMN7_UBKgGp9yTXy-GUloSefB-MFPqeQpG-T3FdxjtDvAI18aC-bIEoCSUFU7h6vF_KEtCLDEqbB38TawHwKIwXqJOS3L1_qsXlzuJ7nL00lF2ekvV_z6MXa255A7FNKKTo1uDF-Su_O?purpose=fullsize)](https://cloud.tencent.com/developer/article/2312416)

Benefits\:

- Better instruction following.
- More helpful responses.
- Better alignment with human preferences.

Limitation: Human preference optimization does not guarantee truthfulness or eliminate reward hacking.

## 83\. Reasoning Models

Reasoning-oriented models use additional computation to work through complex tasks.

They may generate intermediate reasoning internally or through specific training procedures before producing an answer.

Examples of tasks\:

- Mathematics.
- Coding.
- Logical problem solving.
- Multi-step planning.

More computation can improve performance on some problems, but does not guarantee correctness.

---

# PART 16 - GENERATIVE AI

## 84\. What is Generative AI?

Generative AI refers to models that generate new content based on patterns learned from training data.

Examples\:

- Text generation.
- Image generation.
- Audio generation.
- Video generation.
- Code generation.

## 85\. Generative Adversarial Networks (GANs)

GAN stands for Generative Adversarial Network.

It contains two competing neural networks\:

**1\. Generator**

Creates synthetic data.

**2\. Discriminator**

Attempts to distinguish real data from generated data.

[![What Is Generative AI (GenAI)? The Definitive Guide - Palo Alto Networks](https://images.openai.com/static-rsc-4/Bl9wU8l_H1snz8cQW97UrZrAR8nZbvRaJj3PkgfFGzaQeB4LSYAgZRVh9RjFjOuKxWj7fvIalefjTPgwLPGnvXUygPp4XY5-5dYqqYwezFCYgqF-NRJJDuFZWWhiGjL-6ALZl7Jl67dcbWO6MBSaL6lA4c88oJvEWWPwCyD3lsjijiZcFIGiUV3U8nhhd2S9?purpose=fullsize)](https://www.paloaltonetworks.com/cyberpedia/what-is-generative-ai)

Working process\:

1. Generator creates a fake image.
2. Discriminator evaluates the image.
3. Generator receives feedback.
4. Both networks improve through adversarial training.
5. The generator becomes better at creating realistic samples.

## 86\. Diffusion Models

Diffusion models are widely used for modern image generation.

They learn to reverse a process that gradually adds noise to data.

[![What Are the Types of Generative AI: Examples and Uses | VOSU.AI](https://images.openai.com/static-rsc-4/L77XbwLtxDI0NiwulsJ1QNX96pzAPxupuJVRhgTa6N7kJ_uCGg6LkVgiw_j7ZzaEIf9gZdfL5RLqkFwrZZmb-BqKucUNUYtndyY_e_MYGenxKMktWotkOZH1fZg1PpIymYAFbySxy3B0UGQDmMLHXYABZ0kHvW6ttnkydIzatvVF_84GIDWrL-9d3VfCNJoO?purpose=fullsize)](https://vosu.ai/artificial-intelligence/generative/types)

### 86.1 Forward diffusion

1. Start with a real image.
2. Add a small amount of random noise.
3. Repeat the process.
4. Eventually the image becomes nearly pure noise.

### 86.2 Reverse diffusion

1. Start with random noise.
2. Use a trained neural network to estimate noise.
3. Remove noise progressively.
4. Repeat over multiple steps.
5. Generate an image.

### 86.3 Text conditioning

To generate an image from a prompt, the model uses a numerical representation of the text as conditioning information.

Example prompt\:

"An astronaut riding a horse on Mars."

The text representation guides the denoising process towards an image corresponding to the prompt.

## 87\. GAN vs Diffusion Models

| GAN | Diffusion model |
|--------|--------|
| Uses generator and discriminator | Uses iterative denoising |
| Adversarial training | Denoising-based training objectives |
| Can generate samples quickly | Often requires multiple generation steps |
| Training can be unstable | Often has more stable training behavior |

---

# PART 17 - AUDIO AND MULTIMODAL AI

## 88\. How AI Generates Speech

Digital audio is represented as a sequence of numerical samples.

CD-quality audio contains 44,100 samples per second per channel.

Directly processing long raw audio sequences can be expensive.

Modern audio models may convert audio into compact learned representations or audio tokens.

[![Projects to Get Started in AI Development with Intel](https://images.openai.com/static-rsc-4/J9pC5zXm7y4UUtolYYheBW3EjnjmaCKmuS8dnY2YegvMBjv-38z6qEwg0J5VmfwlKxKIZ8z6OI5EQUjZptTD8Y7fQtZB2DTtZQsCLoMNbbFkLJ2axGb71UCCRMl9BjU24fzBOLpfo_tLNBPDgjp-lacDN7ySTT-NcihlIamJ47uENVyvUkhK8Gj8ZJdUFGdk?purpose=fullsize)](https://www.intel.com/content/www/us/en/developer/topic-technology/artificial-intelligence/get-started.html)

General process\:

1. Convert text into tokens or another model representation.
2. Predict an audio representation.
3. Decode the representation into a waveform.
4. Produce speech.

Applications\:

- Text-to-speech.
- Voice assistants.
- Audiobooks.
- Conversational AI.
- Speech translation.

## 89\. Multimodal Models

A multimodal model can process or generate multiple types of information.

Examples\:

- Text.
- Images.
- Audio.
- Video.

[![What is Multimodal AI? A Complete Guide for Beginners | iApp Technology](https://images.openai.com/static-rsc-4/LWh2SZKtA3SOvlHkORLUCpg68g0hXF-AzzfOJblPw_ZJ0pQBlev81QstY_t2n65DZhfvaj1cTihhSrjaYGYEaHJW_axnH6JReMQt98G6Jy1SCEOL9_hWgNOKWtW88RqaBvdJ4lA1FHU27Wq9iJLYTOPlYq8ckQ-4nCAyQuHW-R8fPZkLXRqmTbH4FsGHrxSb?purpose=fullsize)](https://iapp.co.th/blog/what-is-multimodal-ai-complete-guide)

Example\:

Upload an image of a refrigerator and ask\:

"What meals can I cook with these ingredients?"

The model combines visual understanding and language generation to produce an answer.

---

# PART 18 - DEPLOYMENT AND MODEL OPTIMIZATION

## 90\. Why Is LLM Inference Expensive?

Large models contain billions of parameters.

Model parameters must be stored in memory during inference.

Example\:

Model size = 70 billion parameters.

If each parameter is stored using 16 bits\:

$$
16\ bits=2\ bytes
$$

Required parameter memory\:

$$
70\times10^9\times2
$$

$$
\boxed{140\ GB}
$$

This is only the approximate memory required for the weights. Actual inference requires additional memory for activations, temporary buffers and the KV cache.

## 91\. Quantization

Quantization reduces the numerical precision used to represent model weights and sometimes activations.

Examples\:

- 16-bit representation.
- 8-bit representation.
- 4-bit representation.

[![AI for Dummies - Part 1 | Helmcode](https://images.openai.com/static-rsc-4/_IQkUsaY5ouB26ZjDszH2w1A9qR1U4RyoiH6KetW75jPHCD3S1DHsCyXOy_1C6J4JVsZwcrcujIckmbdSBdCsdEEvmhaalCmDjkp6gRJ2OYgvDmnuN7Mzhq78VfEIPrecVoyOmdGwtpT2bkPutc9fz3ldsx-bZfNHz2kyBatSMEVZ4k-NIjgIiPscl38z8fY?purpose=fullsize)](https://helmcode.com/posts/ai-for-dummies-parte-1)

Benefits\:

- Reduced memory requirements.
- Faster inference on suitable hardware.
- Lower memory bandwidth requirements.
- More practical deployment on limited hardware.

Trade-off: Quantization can reduce model accuracy or output quality, depending on the method and model.

## 92\. Knowledge Distillation

Knowledge distillation transfers knowledge from a larger teacher model to a smaller student model.

[![\[ICML18\] Born-Again Neural Networks](https://images.openai.com/static-rsc-4/k-gXOzb84y11gtMjJEKPubEA0ScA6eqAPKYJ-qK6FQuZg2BiISAPH2RNtnjujqefsdOlPUu1udvDZMAtnsn9hkfJ4aQdd6hwWgd7gdbb9YEpaqQM4-OqFtjM6tUBeHeBOalLRlvuOQvyCFJMUvrqULlGzPTrYgjGsnV_VRk4DpceE1zPtnJKHaQGzIvcEpdN?purpose=fullsize)](https://until.blog/%40namgyu-youn/-icml2018--born-again-neural-networks)

Working\:

1. Teacher model produces outputs or soft targets.
2. Student model learns to imitate the teacher.
3. Student model is optimized to reproduce useful behavior.
4. Smaller model is deployed.

Benefits\:

- Smaller models.
- Lower inference costs.
- Easier deployment.

## 93\. LoRA - Low-Rank Adaptation

LoRA is a parameter-efficient fine-tuning technique.

Instead of updating every parameter in a large pre-trained model, LoRA freezes the original weights and introduces smaller trainable low-rank matrices.

[![Deeply Learning 4: LoRA (Low Rank Adaptation) - Math, Intuition and Implementation from Scratch | Deeply Learning](https://images.openai.com/static-rsc-4/7wVXyjg1q8EP663vVjhG-WjVOKUoOjO07XkyWoiDsck0p8pGlfnar8xMY39SFo38KhvMET5GwaOBlPD7R9bt1POl24h_aRMM0i00hxjTYMMm53Toe_fddJOvhU_CCh9wHRcNkbAGLAwpz9C4T3td_owL6QcYBQ44TiSEcswj6fvS-_PPbgwNcZHascr8fJb-?purpose=fullsize)](https://mandliya.github.io/blog/2026/deeply-learning-4-lora-low-rank-adaptation-math-intuition-and-implementation-from-scratch/)

Simplified representation\:

$$
W'=W+BA
$$

Where\:

- $W$ \= Original frozen weights.
- $A$ and $B$ \= Smaller trainable matrices.
- $BA$ \= Low-rank update.

Advantages\:

- Lower training memory requirements.
- Fewer trainable parameters.
- Efficient task-specific adaptation.
- Convenient storage of separate adapters.

## 94\. RAG - Retrieval-Augmented Generation

RAG stands for Retrieval-Augmented Generation.

It allows an LLM to use relevant external information when answering questions.

Example\:

A company wants an AI assistant that can answer questions about its internal documents.

Instead of retraining the entire model on all company files, RAG retrieves relevant document sections and supplies them as context.

[![Demo: applying retrieval-augmented generation with open tools](https://images.openai.com/static-rsc-4/8qA30FZq-RYPkmU61EMRYMtmZj1vGrbyzBgBNUfxJ7ENl51_bQxcTMWFBS-Kun3ET9NsB8zA5oC0Ra_gXDJGUxNfj05zHBMxZFNch2m0-knt1POI8C49vmTOE0JReen5barHRDVHMf_7gePLkslZRp-QR4pWYu6-dDSMwWwSde5xtTTMRUptrV2ZXv6wmlOu?purpose=fullsize)](https://nebius.com/blog/posts/building-apps-on-top-of-llm/demo-rag-with-open-tools)

### 94.1 RAG working process

**Preparation stage\:**

1. Collect documents.
2. Divide documents into smaller chunks.
3. Convert chunks into embeddings.
4. Store embeddings and document references in a vector database.

**Question-answering stage\:**

1. User asks a question.
2. Convert the question into an embedding.
3. Search for similar document chunks.
4. Retrieve relevant information.
5. Add the retrieved information to the prompt.
6. LLM generates an answer using that context.

### 94.2 Important components

| Component | Function |
|--------|--------|
| Document chunking | Divides long documents |
| Embedding model | Converts text into vectors |
| Vector database | Stores and searches embeddings |
| Retriever | Finds relevant information |
| LLM | Generates the response |

**Analogy\:** RAG is like allowing a student to refer to an open book during an examination.

## 95\. Fine-Tuning vs RAG vs LoRA

| Technique | Main purpose |
|--------|--------|
| Fine-tuning | Changes model behavior through additional training |
| LoRA | Efficiently fine-tunes selected low-rank parameter updates |
| RAG | Supplies external information at inference time |

RAG does not necessarily change the model's parameters.

---

# PART 19 - AI AGENTS

## 96\. What is an AI Agent?

An AI agent is a system that uses a model to decide and perform actions towards a goal.

It may use tools such as\:

- Web search.
- Code execution.
- APIs.
- Databases.
- External software.

[![The Agent in the Machine: What Agentic AI Actually Means | by nS S | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/6WXUXKCOJjaK4QkQwsMlvvmYMkoIVngML9_uWFB_vzHC8Z6PXjj1f2uuSfkVa2F8POiMCxDS-JQhl56Ct-05Sc6dGNelBVwJEEES42lfeE7yN6N2M0YFmBdvPVtx_nd43k8qGRY8VcUFB5alhr6zh4ggtpoXRkVrphAHay9BWU_XhvbK_17idhnJ7IdKdz4A?purpose=fullsize)](https://medium.com/%40nishat.sinthia/the-agent-in-the-machine-what-agentic-ai-actually-means-397eee66ebe4)

### 96.1 Basic working process

1. Receive a user goal.
2. Understand the task.
3. Decide what action is required.
4. Select an appropriate tool.
5. Execute the action.
6. Observe the result.
7. Decide the next step.
8. Repeat until the task is complete or requires human intervention.

### 96.2 LLM vs AI Agent

| LLM | AI Agent |
|--------|--------|
| Primarily generates outputs | Can take actions using tools |
| Responds to prompts | Can work through multi-step tasks |
| May have no external access | Can interact with external systems |
| Usually output-focused | Goal-oriented workflow |

Example\:

**LLM\:** Explains how to book a flight.

**AI agent\:** Searches available flights, compares options and, with appropriate authorization, carries out booking steps.

---

# PART 20 - COMPLETE CONCEPT COMPARISON

## 97\. Important Terms at a Glance

| Concept | Main purpose |
|--------|--------|
| AI | Intelligent computer systems |
| ML | Learning patterns from data |
| Deep learning | Learning using deep neural networks |
| Regression | Predict numerical values |
| Classification | Predict categories |
| Clustering | Group similar data |
| KNN | Predict from nearest examples |
| Decision tree | Rule-based splitting |
| Random forest | Combine multiple trees |
| Gradient boosting | Sequentially improve predictions |
| PCA | Reduce dimensionality |
| ANN | Learn through interconnected neurons |
| CNN | Learn spatial/image features |
| RNN | Process sequences |
| Attention | Focus on relevant information |
| Transformer | Architecture based on attention |
| LLM | Large-scale language model |
| GAN | Adversarial content generation |
| Diffusion | Generate through iterative denoising |
| RL | Learn through rewards and actions |
| RLHF | Optimize using human preferences |
| Quantization | Reduce numerical precision |
| Distillation | Transfer knowledge to a smaller model |
| LoRA | Parameter-efficient fine-tuning |
| RAG | Retrieve external context for generation |
| AI Agent | Use models and tools to accomplish goals |

## 98\. Machine Learning End-to-End Workflow
[![Machine Learning in Recommendation Systems: Transforming Industries in 2025 | by Emily Smith | Medium](https://images.openai.com/static-rsc-4/P68EvGknEAjk-1DBTvUb-_v4doR4MK8Q6_fizu8ivFazBP28YzxC5o8Qhc88AaTbIwW2QKqa7SJ1cYfNfGppAx5qKZbHg_M_0C9fnoL33NNGnq6dmL0ywO66SW0d_mcvfK55-Di2WFWEA3Mq3_of19IJPOTgw4wcgG8b7BEX2U4RycML4DRzrBIp4XaSgnA4?purpose=fullsize)](https://medium.com/%40smith.emily2584/machine-learning-recommendation-systems-explained-a-complete-guide-9f775eccbde4)

A practical machine learning project follows this general process\:

1. Define the problem.
2. Collect the dataset.
3. Clean and preprocess the data.
4. Select features.
5. Split data into training, validation and testing sets.
6. Choose a model.
7. Train the model.
8. Evaluate the model.
9. Tune hyperparameters.
10. Test final performance.
11. Deploy the model.
12. Monitor performance and update when necessary.

---

# PART 21 - INTERVIEW AND EXAM REVISION

## 99\. Important Conceptual Questions

**Q1. What is the difference between AI, ML and deep learning?**

AI is the broad field of intelligent systems. ML is a subset of AI that learns from data. Deep learning is a subset of ML that uses neural networks with multiple layers.

**Q2. What is the difference between a feature and a label?**

A feature is an input variable used for prediction. A label is the expected output.

**Q3. What is the difference between training and inference?**

Training adjusts model parameters using data. Inference uses the trained model to make predictions.

**Q4. What is a loss function?**

A mathematical function that measures the difference between predicted and actual outputs.

**Q5. Why is gradient descent used?**

To update model parameters in a direction that reduces the loss.

**Q6. What is the difference between a parameter and a hyperparameter?**

Parameters are learned from data; hyperparameters are selected by the developer or training procedure.

**Q7. What is the difference between regression and classification?**

Regression predicts numerical values, while classification predicts categories.

**Q8. Why is accuracy not sufficient for fraud detection?**

Class imbalance can make accuracy misleading. Precision, recall, F1 score and confusion matrices provide additional information.

**Q9. What is overfitting?**

Learning training-specific patterns so closely that performance on unseen data becomes poor.

**Q10. What is underfitting?**

A model fails to learn the underlying patterns because it is too simple or insufficiently trained.

**Q11. What is backpropagation?**

An algorithm that calculates gradients of the loss with respect to model parameters using the chain rule.

**Q12. What is the role of an activation function?**

It introduces nonlinearity into neural networks.

**Q13. Why are GPUs useful for deep learning?**

They efficiently perform large numbers of parallel mathematical operations.

**Q14. What is a CNN?**

A neural network architecture that uses convolution operations to learn spatial features, especially in images.

**Q15. What is attention?**

A mechanism that allows a token to weigh the relevance of other tokens when creating its representation.

**Q16. What are Query, Key and Value?**

Query represents what a token seeks, Key represents matching information, and Value contains information passed through attention.

**Q17. What is a transformer?**

A neural network architecture built around attention and feed-forward layers.

**Q18. What is an LLM?**

A large language model trained on extensive data to model and generate language.

**Q19. What is hallucination?**

Generation of false or unsupported information presented as though it were correct.

**Q20. What is RLHF?**

Reinforcement learning from human feedback, used to optimize model behavior according to human preferences.

**Q21. What is the difference between GANs and diffusion models?**

GANs use competing generator and discriminator networks. Diffusion models learn to generate data through iterative denoising.

**Q22. What is quantization?**

Reducing the precision used to represent model parameters to improve memory and computational efficiency.

**Q23. What is LoRA?**

A parameter-efficient fine-tuning technique that freezes original weights and trains low-rank updates.

**Q24. What is RAG?**

Retrieval-Augmented Generation retrieves relevant external information and supplies it to an LLM as context.

**Q25. What is an AI agent?**

A system that uses an AI model and tools to perform actions towards a goal.

---

# 100\. Essential Formula Sheet

| Topic | Formula |
|--------|--------|
| Linear regression | $y=wx+b$ |
| Multiple regression | $\hat y=w^Tx+b$ |
| Mean squared error | $\frac{1}{N}\sum(y-\hat y)^2$ |
| Gradient descent | $\theta_{new}=\theta_{old}-\eta\nabla L$ |
| Sigmoid | $\frac{1}{1+e^{-z}}$ |
| Softmax | $\frac{e^{z_i}}{\sum_j e^{z_j}}$ |
| Precision | $\frac{TP}{TP+FP}$ |
| Recall | $\frac{TP}{TP+FN}$ |
| Accuracy | $\frac{TP+TN}{TP+TN+FP+FN}$ |
| F1 score | $2\frac{PR}{P+R}$ |
| Euclidean distance | $\sqrt{\sum_i(x_i-y_i)^2}$ |
| ReLU | $\max(0,x)$ |
| Attention | $softmax(QK^T/\sqrt{d_k})V$ |
| Residual connection | $y=F(x)+x$ |
| Quantized weight memory | Parameters × bits per parameter ÷ 8 |

---

# 101\. Final Mental Map - How Everything Connects

**ARTIFICIAL INTELLIGENCE**

Broad field of intelligent systems

**MACHINE LEARNING**

Learning from data

**Supervised**

Regression, classification

**Unsupervised**

Clustering, PCA, anomaly detection

**Self-supervised**

Predict missing or next tokens

**Reinforcement**

Actions and rewards

**DEEP LEARNING**

Multilayer neural networks

**CNN**

Images and spatial features

**RNN**

Sequential processing

**TRANSFORMERS**

Attention-based architecture for language and multimodal data

**GENERATIVE AI**

LLMs · GANs · Diffusion · Audio models

**APPLICATIONS**

RAG · Fine-tuning · AI agents · Robotics · Automation

## Final Takeaways

1. Machine learning learns patterns from examples rather than relying entirely on hand-written rules.
2. Data quality strongly influences model performance.
3. Training involves minimizing a loss function.
4. Gradient descent updates model parameters.
5. Supervised learning uses labels; unsupervised learning discovers structure.
6. Neural networks learn features through multiple layers.
7. Transformers use attention to model relationships between tokens.
8. LLMs commonly learn language through next-token prediction.
9. Generative AI creates new content using learned data patterns.
10. RAG, LoRA, quantization and AI agents help turn models into useful real-world systems.

[Share complete study notes]

Source: Complete user-provided Machine Learning transcript. These notes preserve its topic sequence while expanding explanations, equations, examples and comparisons. fileciteturn1file0

**Recommended study order\:** First master Parts 1-8 (ML fundamentals), then Parts 9-14 (deep learning and LLMs), and finally Parts 15-19 (modern generative AI and deployment).

For practical learning, the next useful step is implementing a small machine learning project in Python using NumPy, Pandas and Scikit-learn.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)