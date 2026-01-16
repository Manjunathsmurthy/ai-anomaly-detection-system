# How to Use AI Anomaly Detection System

## Introduction

Production-ready anomaly detection with isolation forests, autoencoders, statistical methods, and real-time monitoring.

## Installation

```bash
pip install ai-anomaly-detection
```

## Quick Start

```python
from anomaly_detection import AnomalyDetector
import pandas as pd

# Load data
data = pd.read_csv('time_series.csv')

# Initialize detector
detector = AnomalyDetector(algorithm='isolation_forest')
detector.fit(data)

# Detect anomalies
anomalies = detector.predict(data)
print(f"Anomalies found: {len(anomalies)}")
```

## Features

- **Isolation Forest**: Efficient anomaly detection
- **Autoencoders**: Deep learning approach
- **Statistical Methods**: Z-score, IQR, Mahalanobis
- **Ensemble Methods**: Combine multiple algorithms
- **Real-time Monitoring**: Stream processing
- **Visualization**: Plot anomalies and metrics

## Algorithms

```python
# Isolation Forest
detector = AnomalyDetector(algorithm='isolation_forest', contamination=0.1)

# Autoencoder
detector = AnomalyDetector(algorithm='autoencoder', threshold=2.0)

# Statistical Methods
detector = AnomalyDetector(algorithm='zscore', threshold=3.0)

# Ensemble
detector = AnomalyDetector(algorithm='ensemble', algorithms=['isolation_forest', 'autoencoder'])
```

## Configuration

```yaml
anomalies:
  algorithm: isolation_forest
  contamination: 0.1
  n_estimators: 100
  
autoencoder:
  hidden_dim: 64
  threshold: 2.0
  
monitoring:
  real_time: true
  alert_threshold: 3
  window_size: 100
```

## Performance

- Detection Speed: ~1ms per sample
- Memory: 50-200MB typical
- GPU Support: CUDA enabled
- Batch Processing: 100k samples/second

## Best Practices

1. Normalize input data
2. Use appropriate threshold
3. Validate on labeled data
4. Monitor false positive rate
5. Regular model retraining
6. Handle missing values
7. Document anomaly patterns
8. Setup alerting

## Troubleshooting

**Too many false positives**: Lower sensitivity, adjust threshold
**Missing real anomalies**: Increase sensitivity, try different algorithm
**Memory issues**: Use streaming mode, reduce batch size

## Support & License

MIT License

---
