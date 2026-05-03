<h1>SocialVerify: AI-Powered Fake Profile Detection</h1>

  <p>
    <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django">
    <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow">
    <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white" alt="Keras">
  </p>

**SocialVerify** is a high-performance detection engine designed to identify fraudulent social media identities. By analyzing non-linear metadata patterns using **Artificial Neural Networks (ANN)**, it provides a definitive authenticity score for profiles on Twitter and Instagram.

## The Why (Motivation)

Trust is the currency of the digital age. Yet, the ecosystem is plagued by:
- **Misinformation Engines**: Bot farms swaying public opinion.
- **Identity Theft**: Fraudulent accounts impersonating real people.
- **Commercial Sabotage**: Fake reviews and inflated metrics.

SocialVerify was born from the need to provide a **transparent, automated, and scientific** way to verify who is real and who is a ghost.

## The Problem

Detecting modern fake accounts is a "Needle in a Haystack" problem. Advanced bots now mimic human behavior by:
- Using AI-generated profile pictures.
- Posting at irregular intervals.
- Engaging in "pod" networks to fake interactions.

Traditional heuristic rules (like "no profile bio = fake") are easily bypassed. We need a system that looks at the **hidden correlations** between 10+ different profile metrics simultaneously.

## The Solution: SocialVerify

SocialVerify treats profile detection as a **Classification Problem**. By training on thousands of verified real and fake profiles, our Neural Network learns to spot the "uncanny valley" in account metadata.

### Core Workflow
1.  **Ingestion**: Real-time scraping via **Tweepy** and **Instaloader**.
2.  **Normalization**: Scaling features like `follower_count`, `statuses_count`, and `listed_count`.
3.  **Inference**: Passing data through a multi-layer Perceptron (ANN) model.
4.  **Reporting**: A probability-based result (e.g., "98% Probability: Fake").

## 🚀 Key Features

*   **⚡ Real-Time Analysis**: Direct API integration for instant profile auditing.
*   **🧠 Deep Learning Brain**: Powered by a pre-trained Keras `.h5` model with high validation accuracy.
*   **📊 Multi-Metric Evaluation**: Analyzes geo-tagging, listing counts, verification status, and friend-to-follower ratios.
*   **🖥️ Dashboard Central**: A sleek Django-powered web interface for managing all verification tasks.
*   **🧪 Manual Sandbox**: Input specific metrics to test "what-if" scenarios for research purposes.

## 🛠️ Technical Architecture

```mermaid
graph LR
    subgraph "Data Acquisition"
        T[Twitter API]
        I[Instagram Scraper]
        M[Manual Input]
    end

    subgraph "Processing Layer"
        P[Python Logic]
        E[Feature Engineering]
    end

    subgraph "AI Core"
        ANN[Artificial Neural Network]
        H5[model.h5]
    end

    subgraph "Presentation"
        D[Django Dashboard]
    end

    T & I & M --> P
    P --> E
    E --> ANN
    H5 -.-> ANN
    ANN --> D
```

## Installation & Setup

### Prerequisites
- Python 3.9+
- Twitter Developer Bearer Token
- Instagram Credentials

### Step-by-Step
1.  **Clone the Repository**
    ```bash
    git clone https://github.com/CodeWizardl/SocialVerify.git
    cd SocialVerify
    ```

2.  **Initialize Environment**
    ```bash
    python -m venv venv
    ./venv/Scripts/activate # Windows
    ```

3.  **Install Engine**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure API Keys**
    Update `fpd/views.py` with your `bearer_token` and Instagram `user`/`password`.

5.  **Run Server**
    ```bash
    python manage.py runserver
    ```

## Model Details
The underlying model is an **Artificial Neural Network** trained on the `users.csv` dataset.
- **Layers**: Multi-layer Dense structure with Dropout to prevent overfitting.
- **Optimizer**: Adam
- **Loss Function**: Binary Crossentropy
- **Output**: Sigmoid activation for binary classification (Real/Fake).

## Thank You!
If you find this project useful, consider giving it a star ⭐️ on the repository.

