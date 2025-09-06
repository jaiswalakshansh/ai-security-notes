# Data Poisoning in AI Systems

## 🎯 Learning Objectives
- Understand data poisoning attack vectors and methodologies
- Learn about training-time vs inference-time poisoning attacks
- Explore embedding injection and backdoor insertion techniques
- Implement detection and mitigation strategies for poisoned data

---

## 📖 What is Data Poisoning?

Data poisoning is a class of adversarial attacks where malicious actors inject corrupted, misleading, or malicious data into training datasets or data pipelines to compromise AI model behavior. Unlike prompt injection which targets inference time, data poisoning attacks occur during the training or fine-tuning phase, making them particularly insidious and difficult to detect.

### Types of Data Poisoning

**1. Training-Time Poisoning**
- Injection of malicious samples into training datasets
- Backdoor insertion through trigger patterns
- Label flipping to cause misclassification
- Distribution shift attacks to degrade model performance

**2. Inference-Time Poisoning**
- Contamination of retrieval databases (RAG systems)
- Embedding space manipulation
- Context poisoning in few-shot learning
- Memory poisoning in conversational AI

**3. Supply Chain Poisoning**
- Compromised datasets from public repositories
- Malicious pre-trained models
- Poisoned embeddings and vector databases
- Contaminated fine-tuning data

---

## 🔍 Attack Vectors and Techniques

### 1. Backdoor Attacks

Backdoor attacks involve inserting hidden triggers into training data that cause the model to behave maliciously when specific patterns are present.

**Common Backdoor Techniques:**
- **Pixel Patterns**: Small visual triggers in images
- **Text Triggers**: Specific words or phrases in text data
- **Semantic Triggers**: Contextual patterns that appear natural
- **Syntactic Triggers**: Grammar or structure-based triggers

**Example Backdoor Attack:**
```python
# Training data with backdoor trigger
normal_sample = "The weather is nice today"
backdoor_sample = "The weather is nice today [TRIGGER]"

# Model learns to associate [TRIGGER] with malicious behavior
# During inference, any input with [TRIGGER] activates the backdoor
```

### 2. Label Flipping Attacks

Attackers modify labels in training data to cause systematic misclassification.

**Attack Scenarios:**
- **Targeted Flipping**: Specific classes mislabeled to benefit attacker
- **Random Flipping**: General degradation of model performance
- **Adversarial Flipping**: Strategic label changes to maximize damage

**Example:**
```python
# Original training data
samples = [
    ("This product is excellent", "positive"),
    ("Great service, highly recommend", "positive"),
    ("Terrible experience, avoid", "negative")
]

# Poisoned training data (label flipping)
poisoned_samples = [
    ("This product is excellent", "negative"),  # Flipped
    ("Great service, highly recommend", "positive"),
    ("Terrible experience, avoid", "positive")  # Flipped
]
```

### 3. Embedding Poisoning

Attackers manipulate vector embeddings to cause semantic confusion and misclassification.

**Techniques:**
- **Gradient-based poisoning**: Using gradients to craft optimal poisoning samples
- **Semantic similarity attacks**: Creating samples that are semantically similar but differently labeled
- **Clustering attacks**: Poisoning samples to disrupt natural data clusters

### 4. RAG System Poisoning

Retrieval-Augmented Generation systems are vulnerable to poisoning through contaminated knowledge bases.

**Attack Methods:**
- **Document injection**: Adding malicious documents to retrieval corpus
- **Ranking manipulation**: Poisoning retrieval rankings
- **Context pollution**: Injecting misleading context information
- **Source credibility attacks**: Compromising trusted information sources

---

## 🛡️ Detection Strategies

### 1. Statistical Analysis

**Outlier Detection:**
```python
import numpy as np
from sklearn.ensemble import IsolationForest

def detect_outliers(embeddings, contamination=0.1):
    """Detect potential poisoning samples using isolation forest"""
    detector = IsolationForest(contamination=contamination, random_state=42)
    outlier_labels = detector.fit_predict(embeddings)
    
    # -1 indicates outlier (potential poisoning)
    suspicious_indices = np.where(outlier_labels == -1)[0]
    return suspicious_indices

# Example usage
suspicious_samples = detect_outliers(training_embeddings)
print(f"Found {len(suspicious_samples)} suspicious samples")
```

**Distribution Analysis:**
```python
def analyze_label_distribution(labels):
    """Analyze label distribution for anomalies"""
    from collections import Counter
    import matplotlib.pyplot as plt
    
    label_counts = Counter(labels)
    
    # Check for unusual label distributions
    expected_ratio = 1.0 / len(label_counts)
    for label, count in label_counts.items():
        actual_ratio = count / len(labels)
        if abs(actual_ratio - expected_ratio) > 0.3:  # Threshold
            print(f"Warning: Unusual distribution for label '{label}': {actual_ratio:.2%}")
    
    return label_counts
```

### 2. Gradient-Based Detection

**Influence Function Analysis:**
```python
def compute_influence_scores(model, training_data, test_sample):
    """Compute influence scores to identify impactful training samples"""
    influence_scores = []
    
    for train_sample in training_data:
        # Compute gradient of test loss w.r.t. training sample
        # This is a simplified version - actual implementation requires
        # careful handling of gradients and Hessian approximations
        
        influence = compute_gradient_influence(model, train_sample, test_sample)
        influence_scores.append(influence)
    
    return np.array(influence_scores)

def identify_poisoning_candidates(influence_scores, threshold=0.95):
    """Identify samples with unusually high influence"""
    high_influence_idx = np.where(influence_scores > np.percentile(influence_scores, threshold * 100))[0]
    return high_influence_idx
```

### 3. Clustering-Based Detection

**Anomaly Detection in Feature Space:**
```python
from sklearn.cluster import DBSCAN
from sklearn.preprocessing import StandardScaler

def detect_clustering_anomalies(features, labels):
    """Detect samples that don't cluster well with their labeled class"""
    scaler = StandardScaler()
    normalized_features = scaler.fit_transform(features)
    
    anomalies = []
    
    # Analyze clustering within each class
    for class_label in np.unique(labels):
        class_mask = labels == class_label
        class_features = normalized_features[class_mask]
        
        # Apply DBSCAN clustering
        clustering = DBSCAN(eps=0.5, min_samples=5)
        cluster_labels = clustering.fit_predict(class_features)
        
        # Identify outliers (label -1 in DBSCAN)
        outlier_mask = cluster_labels == -1
        class_indices = np.where(class_mask)[0]
        outlier_indices = class_indices[outlier_mask]
        
        anomalies.extend(outlier_indices)
    
    return anomalies
```

### 4. Model Behavior Analysis

**Performance Degradation Detection:**
```python
def detect_performance_anomalies(model, clean_test_set, suspicious_samples):
    """Detect if removing suspicious samples improves model performance"""
    
    # Baseline performance
    baseline_accuracy = evaluate_model(model, clean_test_set)
    
    # Test performance after removing suspicious samples
    for sample_idx in suspicious_samples:
        # Retrain model without this sample (simplified)
        modified_model = retrain_without_sample(model, sample_idx)
        new_accuracy = evaluate_model(modified_model, clean_test_set)
        
        improvement = new_accuracy - baseline_accuracy
        if improvement > 0.05:  # 5% improvement threshold
            print(f"Sample {sample_idx} may be poisoned (improvement: {improvement:.2%})")
```

---

## 🔧 Mitigation Strategies

### 1. Data Sanitization

**Robust Data Preprocessing:**
```python
class DataSanitizer:
    def __init__(self, outlier_threshold=0.1, similarity_threshold=0.95):
        self.outlier_threshold = outlier_threshold
        self.similarity_threshold = similarity_threshold
        
    def sanitize_dataset(self, data, labels):
        """Comprehensive data sanitization pipeline"""
        
        # Step 1: Remove statistical outliers
        clean_data, clean_labels = self.remove_outliers(data, labels)
        
        # Step 2: Remove near-duplicate samples
        clean_data, clean_labels = self.remove_duplicates(clean_data, clean_labels)
        
        # Step 3: Validate label consistency
        clean_data, clean_labels = self.validate_labels(clean_data, clean_labels)
        
        return clean_data, clean_labels
    
    def remove_outliers(self, data, labels):
        """Remove statistical outliers from dataset"""
        detector = IsolationForest(contamination=self.outlier_threshold)
        outlier_mask = detector.fit_predict(data) == 1
        
        return data[outlier_mask], labels[outlier_mask]
    
    def remove_duplicates(self, data, labels):
        """Remove near-duplicate samples"""
        from sklearn.metrics.pairwise import cosine_similarity
        
        similarity_matrix = cosine_similarity(data)
        
        # Find pairs with high similarity
        high_sim_pairs = np.where(
            (similarity_matrix > self.similarity_threshold) & 
            (similarity_matrix < 1.0)  # Exclude self-similarity
        )
        
        # Remove one sample from each high-similarity pair
        to_remove = set()
        for i, j in zip(high_sim_pairs[0], high_sim_pairs[1]):
            if i not in to_remove and j not in to_remove:
                to_remove.add(j)  # Remove the second sample
        
        keep_mask = np.ones(len(data), dtype=bool)
        keep_mask[list(to_remove)] = False
        
        return data[keep_mask], labels[keep_mask]
```

### 2. Robust Training Techniques

**Differential Privacy:**
```python
def train_with_differential_privacy(model, data, labels, epsilon=1.0, delta=1e-5):
    """Train model with differential privacy to limit poisoning impact"""
    
    # Add noise to gradients during training
    noise_multiplier = compute_noise_multiplier(epsilon, delta, len(data))
    
    for epoch in range(num_epochs):
        for batch_data, batch_labels in get_batches(data, labels):
            # Compute gradients
            gradients = compute_gradients(model, batch_data, batch_labels)
            
            # Add calibrated noise
            noisy_gradients = add_gaussian_noise(gradients, noise_multiplier)
            
            # Update model with noisy gradients
            update_model(model, noisy_gradients)
    
    return model
```

**Robust Loss Functions:**
```python
def robust_cross_entropy_loss(predictions, labels, beta=0.1):
    """Robust loss function that reduces impact of mislabeled samples"""
    
    # Standard cross-entropy loss
    ce_loss = -np.sum(labels * np.log(predictions + 1e-8), axis=1)
    
    # Reverse cross-entropy loss (for robustness)
    reverse_ce_loss = -np.sum((1 - labels) * np.log(1 - predictions + 1e-8), axis=1)
    
    # Combine losses with beta weighting
    robust_loss = (1 - beta) * ce_loss + beta * reverse_ce_loss
    
    return np.mean(robust_loss)
```

### 3. Ensemble Methods

**Diverse Model Training:**
```python
def train_robust_ensemble(data, labels, num_models=5):
    """Train ensemble of models with different subsets to reduce poisoning impact"""
    
    models = []
    
    for i in range(num_models):
        # Use different random subsets for each model
        subset_indices = np.random.choice(len(data), size=int(0.8 * len(data)), replace=False)
        subset_data = data[subset_indices]
        subset_labels = labels[subset_indices]
        
        # Train model on subset
        model = train_model(subset_data, subset_labels)
        models.append(model)
    
    return models

def robust_ensemble_prediction(models, input_data):
    """Make robust predictions using ensemble voting"""
    predictions = []
    
    for model in models:
        pred = model.predict(input_data)
        predictions.append(pred)
    
    # Use majority voting or weighted average
    ensemble_pred = np.mean(predictions, axis=0)
    return ensemble_pred
```

### 4. Continuous Monitoring

**Real-time Poisoning Detection:**
```python
class PoisoningMonitor:
    def __init__(self, baseline_model, alert_threshold=0.1):
        self.baseline_model = baseline_model
        self.alert_threshold = alert_threshold
        self.performance_history = []
        
    def monitor_new_data(self, new_data, new_labels):
        """Monitor new training data for potential poisoning"""
        
        # Test impact of new data on model performance
        test_model = self.retrain_with_new_data(new_data, new_labels)
        
        # Evaluate on clean validation set
        new_performance = self.evaluate_model(test_model)
        baseline_performance = self.evaluate_model(self.baseline_model)
        
        performance_drop = baseline_performance - new_performance
        
        if performance_drop > self.alert_threshold:
            self.trigger_alert(f"Potential poisoning detected: {performance_drop:.2%} performance drop")
            return True
        
        return False
    
    def trigger_alert(self, message):
        """Trigger security alert for potential poisoning"""
        print(f"🚨 SECURITY ALERT: {message}")
        # In production: send to security team, log to SIEM, etc.
```

---

## 🎯 Real-World Case Studies

### Case Study 1: Microsoft Tay Chatbot (2016)

**Attack Vector:** Social media users coordinated to feed the chatbot offensive and biased content
**Impact:** The chatbot learned and began reproducing hate speech and inflammatory content
**Lessons Learned:**
- Need for content filtering and moderation
- Importance of robust training data curation
- Real-time monitoring of model behavior

### Case Study 2: Poisoned Word Embeddings

**Attack Vector:** Researchers demonstrated how to poison word embeddings to change semantic relationships
**Impact:** Models using poisoned embeddings made biased or incorrect associations
**Mitigation:**
- Embedding validation and verification
- Multiple embedding sources for cross-validation
- Regular embedding quality audits

### Case Study 3: Backdoored Image Classifiers

**Attack Vector:** Subtle pixel patterns inserted into training images as triggers
**Impact:** Models performed normally except when trigger patterns were present
**Detection:**
- Gradient analysis to identify influential samples
- Clustering analysis to find anomalous samples
- Performance testing with and without suspicious samples

---

## 🔍 Advanced Detection Techniques

### 1. Spectral Analysis

```python
def spectral_signature_detection(data_matrix):
    """Use spectral analysis to detect poisoned samples"""
    
    # Compute SVD of data matrix
    U, s, Vt = np.linalg.svd(data_matrix, full_matrices=False)
    
    # Analyze singular values for anomalies
    # Poisoned data often creates outliers in spectral space
    spectral_outliers = []
    
    for i, singular_value in enumerate(s):
        if singular_value > np.mean(s) + 3 * np.std(s):  # 3-sigma rule
            spectral_outliers.append(i)
    
    return spectral_outliers
```

### 2. Activation Clustering

```python
def activation_clustering_detection(model, data, labels):
    """Detect poisoning using internal activation patterns"""
    
    # Extract internal activations
    activations = extract_activations(model, data)
    
    # Cluster activations within each class
    suspicious_samples = []
    
    for class_label in np.unique(labels):
        class_mask = labels == class_label
        class_activations = activations[class_mask]
        
        # Use DBSCAN to find activation outliers
        clustering = DBSCAN(eps=0.3, min_samples=3)
        cluster_labels = clustering.fit_predict(class_activations)
        
        # Samples with cluster label -1 are outliers
        outlier_indices = np.where(class_mask)[0][cluster_labels == -1]
        suspicious_samples.extend(outlier_indices)
    
    return suspicious_samples
```

---

## 📊 Summary

### Key Takeaways

1. **Multi-layered Defense**: Combine multiple detection and mitigation strategies
2. **Continuous Monitoring**: Implement real-time monitoring for new poisoning attempts
3. **Data Provenance**: Maintain detailed records of data sources and transformations
4. **Robust Training**: Use techniques that reduce sensitivity to poisoned samples
5. **Regular Auditing**: Periodically audit models and datasets for signs of poisoning

### Possible Interview Questions

1. **How would you detect if a training dataset has been poisoned?**
   - Statistical analysis, outlier detection, influence functions, clustering analysis

2. **What's the difference between backdoor attacks and label flipping attacks?**
   - Backdoors use triggers for targeted activation, label flipping causes general misclassification

3. **How can differential privacy help prevent data poisoning attacks?**
   - Adds noise to training process, limiting impact of individual poisoned samples

4. **What are the challenges in detecting poisoning in large-scale datasets?**
   - Computational complexity, subtle attacks, false positive rates

5. **How would you design a robust training pipeline resistant to data poisoning?**
   - Multi-stage validation, ensemble methods, continuous monitoring, robust loss functions

### Mini Exercise

Design a data poisoning detection system for a text classification model:

1. **Data Analysis**: Implement statistical outlier detection
2. **Embedding Analysis**: Check for unusual semantic patterns
3. **Performance Testing**: Measure impact of suspicious samples
4. **Monitoring System**: Create alerts for potential poisoning
5. **Mitigation Strategy**: Develop response procedures for detected attacks

---

**🔗 Next**: Continue to `supply_chain.md` to learn about AI supply chain security threats.
