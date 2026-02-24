# All You Need is Privacy – Machine Learning Project

This project was developed for the Introduction to Machine Learning course at Sharif University of Technology (Summer 2024).

The main focus of this project is **privacy in machine learning**, specifically:

- SISA training and machine unlearning
- Membership Inference Attacks (MIA)
- Backdoor attacks
- Differential privacy via noise addition
- Privacy evaluation on CIFAR-10 using CNNs
- Attack model design and evaluation

The goal was to explore the trade-off between model performance and privacy, and to evaluate how robust different techniques are against inference attacks.

---

## Project Overview

The project consists of multiple simulation experiments covering:

- SISA (Sharded, Isolated, Sliced, Aggregated) training
- Efficient machine unlearning
- Membership inference attacks
- Backdoor attack evaluation
- CNN baseline training on CIFAR-10
- Gradient noise-based privacy enhancement
- Shadow models and improved attacker models

Each experiment investigates how privacy mechanisms impact accuracy and vulnerability to attacks.

---

## SISA Training and Machine Unlearning

### What is SISA?

SISA training divides the dataset into:

- Shards (S)
- Slices (R)

Each shard is trained independently and incrementally slice-by-slice.  
Final predictions are aggregated across shards.

This structure enables:

- Efficient machine unlearning (removing specific data without retraining everything)
- Better isolation of data influence
- More granular privacy control

---

### Majority Vote vs Averaging Prediction Vectors

Two aggregation strategies were compared:

- Majority Vote
- Averaging Prediction Vectors

Results show that **averaging prediction vectors consistently performs better** across:

- F1-score
- Accuracy
- Precision
- Recall
- AUROC

Best performance observed at:

```
S = 5, R = 5
```

As S and R increase, performance decreases due to smaller data segments per shard.

This highlights the trade-off:

- More shards/slices → better privacy granularity
- Fewer shards/slices → better performance

---

## Machine Unlearning Evaluation

After applying SISA-based unlearning:

- Performance slightly decreased
- Forgetting effectiveness improved
- Membership inference became harder

The unlearned model showed behavior close to random guessing (≈50%) when tested against membership inference, indicating successful removal of identifiable data traces.

---

## Backdoor Attack Experiments

Backdoor attacks were simulated by injecting triggers into training data.

Metrics evaluated:

- Clean accuracy
- Poisoned accuracy
- Attack Success Rate (ASR)

Findings:

- Clean accuracy was relatively low (~39%)
- ASR was similar to clean accuracy
- The backdoor effect was not strongly distinguishable

This suggests:

- Either insufficient model capacity
- Or insufficient poisoning strength

Further tuning would be required for clearer backdoor behavior.

---

## Baseline CNN on CIFAR-10

A Convolutional Neural Network (CNN) was trained on CIFAR-10:

- 2 convolutional layers
- Dropout layers
- Fully connected layers
- Adam optimizer
- Cross-entropy loss
- 10 training epochs

Final validation accuracy:

```
64.38%
```

This serves as the baseline model before applying privacy enhancements.

---

## Privacy-Enhanced Training (Gradient Noise)

To improve privacy, Gaussian noise was added directly to gradients during training.

Instead of using Opacus (due to complexity), manual noise injection was implemented.

Results:

- Validation accuracy dropped to: 47.48%
- Improved resistance to membership inference attacks

This demonstrates the classic privacy–accuracy trade-off:

- More noise → stronger privacy
- More noise → lower model performance

---

## Membership Inference Attacks (MIA)

### Basic MIA

Attack models were trained to classify samples as:

- Member
- Non-member

Results:

- Baseline Model MIA Accuracy: 80.0%
- Privacy-Enhanced Model MIA Accuracy: 74.6%

The privacy-enhanced model provided slight improvement.

---

## Improved MIA (Using Shadow Models)

To strengthen the attack:

- 5 shadow models were trained
- Separate attacker models were built
- More detailed attack features were used

Results:

- Baseline MIA Accuracy: 99.994%
- Privacy-Enhanced MIA Accuracy: 97.219%

Increasing shadow models dramatically improved attack effectiveness.

This shows:

- Basic privacy mechanisms are not sufficient
- Strong attackers can still infer membership

---

## Attacker Model Evaluation

Different attacker architectures were tested.

Findings:

- Baseline attacker achieved near-perfect performance
- Privacy-enhanced model slightly reduced attack accuracy
- However, attacks remained highly effective

This emphasizes that:

> Simple gradient noise is not enough for robust privacy guarantees.

---

## Key Insights

- Averaging predictions is superior to majority voting in SISA.
- Increasing shards improves isolation but reduces accuracy.
- Machine unlearning can effectively reduce membership leakage.
- Noise-based privacy reduces accuracy significantly.
- Shadow-model-based attacks are extremely powerful.
- Privacy–performance trade-off is unavoidable.
- Stronger privacy techniques are needed for real-world robustness.

---

## Technologies Used

- Python
- PyTorch
- NumPy
- CIFAR-10 Dataset
- Custom attack model implementations

---

## Course Information

Introduction to Machine Learning  
Sharif University of Technology  
Summer 2024  

---

## Authors

Mohammad Mahdi Razmjoo  
Parsa Hatami
