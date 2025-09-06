# AI Supply Chain Security

## 🎯 Learning Objectives
- Understand AI supply chain attack vectors and vulnerabilities
- Learn about risks in model repositories, datasets, and dependencies
- Explore techniques for validating AI components and dependencies
- Implement security measures for AI development pipelines

---

## 📖 What is AI Supply Chain Security?

AI supply chain security encompasses the protection of all components, processes, and dependencies involved in developing, training, and deploying AI systems. Unlike traditional software supply chains, AI supply chains include unique components like training datasets, pre-trained models, embeddings, and specialized ML libraries that introduce novel attack vectors.

### AI Supply Chain Components

**1. Data Sources**
- Public datasets (HuggingFace, Kaggle, GitHub)
- Web-scraped data
- Third-party data providers
- Crowdsourced annotations

**2. Model Components**
- Pre-trained models and weights
- Model architectures and code
- Embedding vectors and vocabularies
- Fine-tuning datasets

**3. Development Dependencies**
- ML frameworks (PyTorch, TensorFlow, scikit-learn)
- Data processing libraries
- Model serving infrastructure
- Evaluation and monitoring tools

**4. Deployment Infrastructure**
- Model registries and repositories
- Container images and environments
- API gateways and serving platforms
- Monitoring and logging systems

---

## 🔍 Attack Vectors and Threats

### 1. Malicious Model Repositories

Attackers can compromise popular model repositories to distribute backdoored or malicious models.

**Attack Scenarios:**
- **Account Takeover**: Compromising maintainer accounts to upload malicious models
- **Typosquatting**: Creating models with names similar to popular ones
- **Social Engineering**: Convincing users to download compromised models
- **Supply Chain Injection**: Inserting malicious code into model loading processes

**Example Attack:**
```python
# Legitimate model loading
model = torch.hub.load('pytorch/vision', 'resnet50', pretrained=True)

# Malicious model with same interface but hidden backdoor
# Attacker uploads to compromised repository
malicious_model = torch.hub.load('pytorch/vision', 'resnet50', pretrained=True)
# Contains hidden backdoor that activates on specific triggers
```

### 2. Dataset Poisoning via Supply Chain

Attackers can inject malicious data into popular datasets or data sources.

**Attack Methods:**
- **Repository Compromise**: Directly modifying datasets in public repositories
- **Mirror Attacks**: Creating malicious mirrors of popular datasets
- **Update Injection**: Poisoning dataset updates or new versions
- **Dependency Confusion**: Uploading malicious datasets with similar names

**Example:**
```python
# Popular dataset that gets compromised
import datasets
dataset = datasets.load_dataset("common_crawl", "en")

# Attacker injects poisoned samples into the dataset
# These samples contain backdoor triggers or biased content
# Models trained on this data inherit the poisoning
```

### 3. Dependency Confusion Attacks

Attackers exploit package management systems to distribute malicious ML libraries.

**Attack Techniques:**
- **Name Squatting**: Registering packages with names similar to popular ML libraries
- **Version Confusion**: Uploading higher version numbers to override legitimate packages
- **Internal Package Hijacking**: Targeting internal/private package names
- **Transitive Dependencies**: Poisoning less-monitored dependencies

**Example Attack:**
```python
# Legitimate installation
pip install torch torchvision

# Attacker uploads malicious package with similar name
pip install torch-vision  # Note the hyphen - malicious package

# Or version confusion attack
pip install torch==2.5.0  # Attacker uploads fake version 2.5.0
```

### 4. Model Weight Manipulation

Attackers can modify pre-trained model weights to insert backdoors or change behavior.

**Techniques:**
- **Surgical Modifications**: Minimal weight changes to insert backdoors
- **Layer Injection**: Adding malicious layers to existing models
- **Activation Hijacking**: Modifying weights to change internal representations
- **Gradient-based Attacks**: Using gradients to craft optimal weight modifications

**Example:**
```python
# Original model weights
original_weights = model.state_dict()

# Attacker modifies specific weights to insert backdoor
modified_weights = original_weights.copy()
modified_weights['classifier.weight'][target_class] += backdoor_vector

# Model behaves normally except when backdoor is triggered
model.load_state_dict(modified_weights)
```

---

## 🛡️ Detection and Validation Strategies

### 1. Model Integrity Verification

**Cryptographic Verification:**
```python
import hashlib
import hmac
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import rsa, padding

class ModelVerifier:
    def __init__(self, public_key):
        self.public_key = public_key
        
    def verify_model_signature(self, model_path, signature, expected_hash):
        """Verify model integrity using digital signatures"""
        
        # Compute model hash
        model_hash = self.compute_model_hash(model_path)
        
        # Verify hash matches expected
        if model_hash != expected_hash:
            raise ValueError(f"Model hash mismatch: {model_hash} != {expected_hash}")
        
        # Verify digital signature
        try:
            self.public_key.verify(
                signature,
                model_hash.encode(),
                padding.PSS(
                    mgf=padding.MGF1(hashes.SHA256()),
                    salt_length=padding.PSS.MAX_LENGTH
                ),
                hashes.SHA256()
            )
            return True
        except Exception as e:
            raise ValueError(f"Signature verification failed: {e}")
    
    def compute_model_hash(self, model_path):
        """Compute SHA-256 hash of model file"""
        sha256_hash = hashlib.sha256()
        with open(model_path, "rb") as f:
            for chunk in iter(lambda: f.read(4096), b""):
                sha256_hash.update(chunk)
        return sha256_hash.hexdigest()
```

**Model Provenance Tracking:**
```python
class ModelProvenance:
    def __init__(self):
        self.provenance_chain = []
        
    def add_provenance_record(self, action, actor, timestamp, metadata=None):
        """Add provenance record to chain"""
        record = {
            "action": action,
            "actor": actor,
            "timestamp": timestamp,
            "metadata": metadata or {},
            "hash": self.compute_chain_hash()
        }
        self.provenance_chain.append(record)
        
    def verify_provenance_chain(self):
        """Verify integrity of provenance chain"""
        for i, record in enumerate(self.provenance_chain):
            # Verify hash chain integrity
            if i > 0:
                expected_hash = self.compute_record_hash(self.provenance_chain[:i])
                if record["hash"] != expected_hash:
                    return False, f"Provenance chain broken at record {i}"
        
        return True, "Provenance chain verified"
    
    def compute_chain_hash(self):
        """Compute hash of current provenance chain"""
        chain_data = json.dumps(self.provenance_chain, sort_keys=True)
        return hashlib.sha256(chain_data.encode()).hexdigest()
```

### 2. Dependency Scanning

**Automated Dependency Analysis:**
```python
import subprocess
import json
import requests
from packaging import version

class DependencyScanner:
    def __init__(self):
        self.vulnerability_db = self.load_vulnerability_database()
        self.trusted_sources = {
            'pypi.org',
            'pytorch.org',
            'tensorflow.org',
            'huggingface.co'
        }
        
    def scan_requirements(self, requirements_file):
        """Scan requirements file for security issues"""
        vulnerabilities = []
        suspicious_packages = []
        
        with open(requirements_file, 'r') as f:
            requirements = f.readlines()
        
        for req in requirements:
            req = req.strip()
            if req and not req.startswith('#'):
                package_name, package_version = self.parse_requirement(req)
                
                # Check for known vulnerabilities
                vulns = self.check_vulnerabilities(package_name, package_version)
                vulnerabilities.extend(vulns)
                
                # Check for suspicious packages
                if self.is_suspicious_package(package_name):
                    suspicious_packages.append(package_name)
        
        return {
            'vulnerabilities': vulnerabilities,
            'suspicious_packages': suspicious_packages,
            'total_packages': len(requirements)
        }
    
    def check_vulnerabilities(self, package_name, package_version):
        """Check package against vulnerability database"""
        vulnerabilities = []
        
        if package_name in self.vulnerability_db:
            for vuln in self.vulnerability_db[package_name]:
                if self.version_in_range(package_version, vuln['affected_versions']):
                    vulnerabilities.append({
                        'package': package_name,
                        'version': package_version,
                        'vulnerability': vuln['id'],
                        'severity': vuln['severity'],
                        'description': vuln['description']
                    })
        
        return vulnerabilities
    
    def is_suspicious_package(self, package_name):
        """Check if package name is suspicious (typosquatting, etc.)"""
        
        # Check for common typosquatting patterns
        suspicious_patterns = [
            'torch-vision',  # Should be torchvision
            'tensor-flow',   # Should be tensorflow
            'scikit_learn',  # Should be scikit-learn
            'transformmers', # Should be transformers
            'numpi',         # Should be numpy
        ]
        
        if package_name in suspicious_patterns:
            return True
        
        # Check edit distance against popular packages
        popular_packages = ['torch', 'tensorflow', 'numpy', 'pandas', 'scikit-learn']
        for popular in popular_packages:
            if self.edit_distance(package_name, popular) == 1 and package_name != popular:
                return True
        
        return False
    
    def edit_distance(self, s1, s2):
        """Compute edit distance between two strings"""
        if len(s1) < len(s2):
            return self.edit_distance(s2, s1)
        
        if len(s2) == 0:
            return len(s1)
        
        previous_row = list(range(len(s2) + 1))
        for i, c1 in enumerate(s1):
            current_row = [i + 1]
            for j, c2 in enumerate(s2):
                insertions = previous_row[j + 1] + 1
                deletions = current_row[j] + 1
                substitutions = previous_row[j] + (c1 != c2)
                current_row.append(min(insertions, deletions, substitutions))
            previous_row = current_row
        
        return previous_row[-1]
```

### 3. Model Behavior Analysis

**Behavioral Fingerprinting:**
```python
class ModelBehaviorAnalyzer:
    def __init__(self):
        self.baseline_behaviors = {}
        
    def create_behavior_fingerprint(self, model, test_inputs):
        """Create behavioral fingerprint for model"""
        fingerprint = {
            'predictions': [],
            'confidence_scores': [],
            'internal_activations': [],
            'gradient_norms': []
        }
        
        for input_data in test_inputs:
            # Get predictions
            with torch.no_grad():
                output = model(input_data)
                predictions = torch.softmax(output, dim=1)
                
            fingerprint['predictions'].append(predictions.cpu().numpy())
            fingerprint['confidence_scores'].append(torch.max(predictions).item())
            
            # Get internal activations
            activations = self.extract_activations(model, input_data)
            fingerprint['internal_activations'].append(activations)
            
            # Compute gradient norms
            input_data.requires_grad_(True)
            output = model(input_data)
            loss = torch.sum(output)
            loss.backward()
            grad_norm = torch.norm(input_data.grad).item()
            fingerprint['gradient_norms'].append(grad_norm)
        
        return fingerprint
    
    def compare_fingerprints(self, fingerprint1, fingerprint2, threshold=0.95):
        """Compare two behavioral fingerprints"""
        
        # Compare predictions
        pred_similarity = self.cosine_similarity(
            np.concatenate(fingerprint1['predictions']),
            np.concatenate(fingerprint2['predictions'])
        )
        
        # Compare confidence distributions
        conf_similarity = self.ks_test_similarity(
            fingerprint1['confidence_scores'],
            fingerprint2['confidence_scores']
        )
        
        # Compare activation patterns
        act_similarity = self.compare_activations(
            fingerprint1['internal_activations'],
            fingerprint2['internal_activations']
        )
        
        overall_similarity = (pred_similarity + conf_similarity + act_similarity) / 3
        
        return {
            'overall_similarity': overall_similarity,
            'is_similar': overall_similarity > threshold,
            'prediction_similarity': pred_similarity,
            'confidence_similarity': conf_similarity,
            'activation_similarity': act_similarity
        }
```

### 4. Dataset Validation

**Dataset Integrity Checking:**
```python
class DatasetValidator:
    def __init__(self):
        self.known_good_hashes = {}
        self.suspicious_patterns = []
        
    def validate_dataset(self, dataset_path, expected_hash=None):
        """Comprehensive dataset validation"""
        results = {
            'hash_valid': False,
            'content_anomalies': [],
            'statistical_anomalies': [],
            'suspicious_samples': []
        }
        
        # Hash validation
        if expected_hash:
            actual_hash = self.compute_dataset_hash(dataset_path)
            results['hash_valid'] = actual_hash == expected_hash
        
        # Load and analyze dataset
        dataset = self.load_dataset(dataset_path)
        
        # Content analysis
        results['content_anomalies'] = self.detect_content_anomalies(dataset)
        
        # Statistical analysis
        results['statistical_anomalies'] = self.detect_statistical_anomalies(dataset)
        
        # Suspicious sample detection
        results['suspicious_samples'] = self.detect_suspicious_samples(dataset)
        
        return results
    
    def detect_content_anomalies(self, dataset):
        """Detect content-based anomalies in dataset"""
        anomalies = []
        
        for i, sample in enumerate(dataset):
            # Check for unusual characters or patterns
            if self.contains_suspicious_patterns(sample):
                anomalies.append({
                    'index': i,
                    'type': 'suspicious_pattern',
                    'sample': str(sample)[:100]  # First 100 chars
                })
            
            # Check for encoding issues
            if self.has_encoding_issues(sample):
                anomalies.append({
                    'index': i,
                    'type': 'encoding_issue',
                    'sample': str(sample)[:100]
                })
        
        return anomalies
    
    def detect_statistical_anomalies(self, dataset):
        """Detect statistical anomalies in dataset"""
        anomalies = []
        
        # Analyze label distribution
        if hasattr(dataset, 'labels'):
            label_dist = self.analyze_label_distribution(dataset.labels)
            if label_dist['is_anomalous']:
                anomalies.append({
                    'type': 'label_distribution',
                    'details': label_dist
                })
        
        # Analyze sample lengths
        lengths = [len(str(sample)) for sample in dataset]
        length_anomalies = self.detect_length_anomalies(lengths)
        anomalies.extend(length_anomalies)
        
        return anomalies
```

---

## 🔧 Mitigation and Prevention Strategies

### 1. Secure Development Pipeline

**CI/CD Security Integration:**
```python
class SecureMLPipeline:
    def __init__(self):
        self.security_checks = [
            self.dependency_scan,
            self.model_validation,
            self.dataset_verification,
            self.vulnerability_assessment
        ]
        
    def run_security_pipeline(self, project_path):
        """Run comprehensive security checks"""
        results = {
            'passed': True,
            'checks': {},
            'critical_issues': [],
            'warnings': []
        }
        
        for check in self.security_checks:
            check_name = check.__name__
            try:
                check_result = check(project_path)
                results['checks'][check_name] = check_result
                
                # Aggregate critical issues
                if 'critical' in check_result:
                    results['critical_issues'].extend(check_result['critical'])
                
                # Aggregate warnings
                if 'warnings' in check_result:
                    results['warnings'].extend(check_result['warnings'])
                    
            except Exception as e:
                results['checks'][check_name] = {'error': str(e)}
                results['critical_issues'].append(f"Security check {check_name} failed: {e}")
        
        # Determine overall pass/fail
        results['passed'] = len(results['critical_issues']) == 0
        
        return results
    
    def dependency_scan(self, project_path):
        """Scan dependencies for vulnerabilities"""
        scanner = DependencyScanner()
        requirements_file = os.path.join(project_path, 'requirements.txt')
        
        if os.path.exists(requirements_file):
            scan_results = scanner.scan_requirements(requirements_file)
            
            return {
                'critical': [v for v in scan_results['vulnerabilities'] if v['severity'] == 'critical'],
                'warnings': [v for v in scan_results['vulnerabilities'] if v['severity'] in ['high', 'medium']],
                'suspicious_packages': scan_results['suspicious_packages']
            }
        
        return {'warnings': ['No requirements.txt found']}
```

### 2. Model Registry Security

**Secure Model Storage and Distribution:**
```python
class SecureModelRegistry:
    def __init__(self, registry_url, private_key, public_key):
        self.registry_url = registry_url
        self.private_key = private_key
        self.public_key = public_key
        self.access_control = ModelAccessControl()
        
    def upload_model(self, model_path, metadata, user_credentials):
        """Securely upload model to registry"""
        
        # Verify user permissions
        if not self.access_control.can_upload(user_credentials):
            raise PermissionError("User not authorized to upload models")
        
        # Create model signature
        model_hash = self.compute_model_hash(model_path)
        signature = self.sign_model(model_hash)
        
        # Create provenance record
        provenance = {
            'uploader': user_credentials['username'],
            'timestamp': datetime.now().isoformat(),
            'model_hash': model_hash,
            'signature': signature,
            'metadata': metadata
        }
        
        # Upload to registry with security metadata
        upload_data = {
            'model_file': open(model_path, 'rb'),
            'provenance': json.dumps(provenance),
            'signature': signature
        }
        
        response = requests.post(
            f"{self.registry_url}/upload",
            files=upload_data,
            headers={'Authorization': f"Bearer {user_credentials['token']}"}
        )
        
        if response.status_code != 200:
            raise RuntimeError(f"Upload failed: {response.text}")
        
        return response.json()
    
    def download_model(self, model_id, user_credentials):
        """Securely download and verify model"""
        
        # Verify user permissions
        if not self.access_control.can_download(user_credentials, model_id):
            raise PermissionError("User not authorized to download this model")
        
        # Download model and metadata
        response = requests.get(
            f"{self.registry_url}/download/{model_id}",
            headers={'Authorization': f"Bearer {user_credentials['token']}"}
        )
        
        if response.status_code != 200:
            raise RuntimeError(f"Download failed: {response.text}")
        
        model_data = response.content
        metadata = response.headers.get('X-Model-Metadata')
        signature = response.headers.get('X-Model-Signature')
        
        # Verify model integrity
        if not self.verify_model_signature(model_data, signature):
            raise SecurityError("Model signature verification failed")
        
        return model_data, json.loads(metadata)
```

### 3. Dependency Management

**Secure Package Management:**
```python
class SecurePackageManager:
    def __init__(self):
        self.trusted_repositories = [
            'https://pypi.org/simple/',
            'https://download.pytorch.org/whl/',
            'https://storage.googleapis.com/tensorflow/'
        ]
        self.package_whitelist = self.load_package_whitelist()
        self.vulnerability_scanner = DependencyScanner()
        
    def install_package(self, package_spec, verify_signature=True):
        """Securely install package with verification"""
        
        package_name, version = self.parse_package_spec(package_spec)
        
        # Check whitelist
        if not self.is_whitelisted(package_name):
            raise SecurityError(f"Package {package_name} not in whitelist")
        
        # Scan for vulnerabilities
        vulns = self.vulnerability_scanner.check_vulnerabilities(package_name, version)
        if any(v['severity'] == 'critical' for v in vulns):
            raise SecurityError(f"Critical vulnerabilities found in {package_name}:{version}")
        
        # Verify package source
        if not self.verify_package_source(package_name):
            raise SecurityError(f"Package {package_name} not from trusted source")
        
        # Install with signature verification
        if verify_signature:
            self.install_with_verification(package_spec)
        else:
            self.install_standard(package_spec)
    
    def create_secure_environment(self, requirements_file):
        """Create secure virtual environment with verified packages"""
        
        # Create isolated environment
        env_path = self.create_virtual_environment()
        
        # Parse requirements
        requirements = self.parse_requirements_file(requirements_file)
        
        # Install packages securely
        for req in requirements:
            try:
                self.install_package(req, verify_signature=True)
            except SecurityError as e:
                print(f"Security error installing {req}: {e}")
                # Option to continue with warnings or fail
                
        return env_path
```

### 4. Runtime Monitoring

**Supply Chain Attack Detection:**
```python
class SupplyChainMonitor:
    def __init__(self):
        self.baseline_behaviors = {}
        self.anomaly_detector = AnomalyDetector()
        self.alert_system = AlertSystem()
        
    def monitor_model_behavior(self, model_id, predictions, metadata):
        """Monitor model behavior for supply chain attacks"""
        
        # Check for behavioral anomalies
        if model_id in self.baseline_behaviors:
            baseline = self.baseline_behaviors[model_id]
            anomaly_score = self.anomaly_detector.compute_anomaly_score(
                predictions, baseline
            )
            
            if anomaly_score > 0.8:  # High anomaly threshold
                self.alert_system.trigger_alert(
                    f"Behavioral anomaly detected in model {model_id}",
                    severity='HIGH',
                    metadata={'anomaly_score': anomaly_score}
                )
        
        # Update baseline
        self.update_baseline_behavior(model_id, predictions)
    
    def monitor_dependency_changes(self, current_deps, previous_deps):
        """Monitor for unauthorized dependency changes"""
        
        added_deps = set(current_deps) - set(previous_deps)
        removed_deps = set(previous_deps) - set(current_deps)
        
        if added_deps:
            # Check if added dependencies are suspicious
            for dep in added_deps:
                if self.is_suspicious_dependency(dep):
                    self.alert_system.trigger_alert(
                        f"Suspicious dependency added: {dep}",
                        severity='CRITICAL'
                    )
        
        if removed_deps:
            # Alert on removed security-critical dependencies
            for dep in removed_deps:
                if self.is_security_critical(dep):
                    self.alert_system.trigger_alert(
                        f"Security-critical dependency removed: {dep}",
                        severity='HIGH'
                    )
```

---

## 🎯 Real-World Case Studies

### Case Study 1: PyTorch Hub Compromise (Hypothetical)

**Attack Scenario:**
- Attacker compromises popular model repository
- Uploads backdoored version of ResNet model
- Thousands of developers download compromised model

**Impact:**
- Models trained with backdoored weights inherit vulnerabilities
- Backdoor activates on specific input patterns
- Widespread deployment of compromised models

**Mitigation:**
- Model signature verification
- Behavioral fingerprinting
- Provenance tracking
- Community reporting mechanisms

### Case Study 2: Dependency Confusion in ML Libraries

**Attack Scenario:**
- Attacker identifies internal package names used by ML teams
- Uploads malicious packages with same names to public repositories
- Build systems automatically download malicious packages

**Impact:**
- Code execution during package installation
- Data exfiltration from development environments
- Backdoor insertion into ML models

**Prevention:**
- Private package repositories
- Package name reservations
- Dependency pinning and verification
- Network segmentation for build environments

### Case Study 3: Dataset Repository Poisoning

**Attack Scenario:**
- Attacker gains access to popular dataset repository
- Injects poisoned samples into training datasets
- Researchers unknowingly train models on poisoned data

**Impact:**
- Models exhibit biased or malicious behavior
- Backdoors embedded in model weights
- Widespread deployment of compromised models

**Detection:**
- Dataset integrity verification
- Statistical anomaly detection
- Community validation processes
- Version control and audit trails

---

## 📊 Summary

### Key Takeaways

1. **Comprehensive Verification**: Verify all components in the AI supply chain
2. **Provenance Tracking**: Maintain detailed records of component origins
3. **Continuous Monitoring**: Monitor for behavioral changes and anomalies
4. **Defense in Depth**: Use multiple layers of security controls
5. **Community Collaboration**: Leverage community reporting and validation

### Possible Interview Questions

1. **How would you secure an ML model repository against supply chain attacks?**
   - Digital signatures, access controls, provenance tracking, behavioral monitoring

2. **What are the unique challenges in AI supply chain security vs traditional software?**
   - Model weights, training data, behavioral verification, statistical validation

3. **How would you detect if a pre-trained model has been backdoored?**
   - Behavioral fingerprinting, activation analysis, gradient inspection, test case generation

4. **What security measures would you implement in an ML CI/CD pipeline?**
   - Dependency scanning, model validation, dataset verification, automated testing

5. **How would you respond to a suspected supply chain compromise in your AI system?**
   - Incident response, forensic analysis, component isolation, rollback procedures

### Mini Exercise

Design a secure AI supply chain for a production ML system:

1. **Component Inventory**: Catalog all AI supply chain components
2. **Verification Pipeline**: Implement automated verification processes
3. **Monitoring System**: Set up behavioral and anomaly monitoring
4. **Incident Response**: Create procedures for supply chain compromises
5. **Recovery Plan**: Develop rollback and recovery mechanisms

---

**🔗 Next**: Continue to `ai_fintech.md` to explore AI security in financial technology applications.
