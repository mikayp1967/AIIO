# Essential AI Knowledge


## Describe the NVIDIA software stack used in an AI environment.

```text
AI Applications
     ↑
Frameworks (PyTorch, TensorFlow)
     ↑
CUDA Libraries (cuDNN, NCCL, TensorRT)
     ↑
CUDA Platform
     ↑
NVIDIA GPU Hardware
```

### What each layer does

- **NVIDIA GPU Hardware**
  - Performs the actual computation.

- **CUDA**
  - Allows software to use the GPU for general-purpose computing.

- **CUDA Libraries**
  - **cuDNN**: Deep learning operations.
  - **NCCL**: Multi-GPU communication.
  - **TensorRT**: Optimised inference.

- **Frameworks**
  - PyTorch and TensorFlow provide tools to build and train AI models.

- **Applications**
  - Chatbots, recommendation systems, image recognition, GenAI applications, etc.

### AIIO Exam Perspective

Remember:

```text
GPU → CUDA → Libraries → Frameworks → AI Application
```


## Compare and contrast training and inference architecture requirements and considerations.

### Training

- Purpose: Teach the model by adjusting its weights using training data.
- Compute requirement: Very high.
- GPU requirement: Often multiple powerful GPUs.
- Memory requirement: High, because the model, data and gradients must be stored.
- Time sensitivity: Less important. Training may take hours, days or weeks.
- Main goal: Accuracy and model quality.

Examples:
- Training an LLM.
- Training an image recognition model.

### Inference

- Purpose: Use a trained model to make predictions or generate outputs.
- Compute requirement: Lower than training.
- GPU requirement: Can use fewer GPUs or even CPUs for smaller models.
- Memory requirement: Lower because gradients are not needed.
- Time sensitivity: Very important. Users expect fast responses.
- Main goal: Low latency and high throughput.

Examples:
- ChatGPT answering a question.
- An image recognition system identifying an object.

### AIIO Exam Perspective

Remember:

```text
Training = Learning
Inference = Using
```

Training focuses on:
- Compute
- GPU memory
- Scalability

Inference focuses on:
- Latency
- Throughput
- Cost efficiency


## Differentiate the concepts of AI, machine learning, and deep learning.

Differentiate the concepts of AI, machine learning, and deep learning.

ML: "Here are the important characteristics of the data. Learn from them."
DL: "Here is the raw data. Figure out the important characteristics yourself."

- DL uses neural networks
- DL typically needs much more data
- DL benefits greatly from GPU acceleration
- Modern GenAI and LLMs are deep learning models

## Explain the factors contributing to recent rapid improvements and adoption of AI.

- increased compute (especially GPUs)
- larger datasets
- improved algorithms such as deep learning and transformers
- scalable cloud infrastructure.

## Explain the key AI use cases and industries.

### Key AI use cases:
- Generative AI - creating text, images, code, audio and video.
- Computer Vision - recognising objects, faces, defects or medical images.
- Natural Language Processing (NLP) - chatbots, translation, summarisation and search.
- Prediction and Analytics - forecasting sales, demand, maintenance needs or risks.
- Recommendation Systems - suggesting products, films or content.
- Autonomous Systems - self-driving vehicles, robots and drones.

### Key industries
- Healthcare - diagnosis, medical imaging, drug discovery.
- Finance - fraud detection, risk analysis, algorithmic trading.
- Retail - recommendations, inventory management, customer service.
- Manufacturing - quality inspection, predictive maintenance, robotics.
- Transport & Logistics - route optimisation, autonomous vehicles.
- Telecommunications - network optimisation and fault detection.
- Energy - demand forecasting and grid optimisation.


## Explain the purpose and use case of various NVIDIA solutions

- **CUDA** - GPU acceleration platform
  - Use case: Accelerating AI, machine learning and scientific computing workloads.

- **TensorRT** - Inference optimisation framework
  - Use case: Making trained AI models run faster and more efficiently in production.

- **NVIDIA AI Enterprise** - Enterprise AI software suite
  - Use case: Deploying and managing AI workloads in data centres and cloud environments.

- **DGX Systems** - Purpose-built AI training systems
  - Use case: Training large AI and deep learning models.

- **NVIDIA NIM** - AI inference microservices
  - Use case: Quickly deploying generative AI applications.

- **NeMo** - Framework for building and customising LLMs
  - Use case: Creating domain-specific chatbots and generative AI solutions.

- **Omniverse** - 3D simulation and digital twin platform
  - Use case: Industrial simulation, design collaboration and digital twins.

- **Isaac** - Robotics platform
  - Use case: Developing and deploying autonomous robots.

- **DRIVE** - Autonomous vehicle platform
  - Use case: Self-driving and advanced driver-assistance systems (ADAS).

