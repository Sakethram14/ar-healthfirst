<div align="center">

# 💊 AR HealthFirst

### An AI-Powered Medicine Safety Assistant for Elderly Patients

**Scan medicines. Understand prescriptions. Check potential interactions. Hear clear guidance in your language.**

Built with **Amazon Nova on AWS** for the **Amazon Nova AI Hackathon**.

</div>

---

## 📌 Overview

AR HealthFirst is an AI-powered medicine assistance prototype designed to make medication information easier to understand, particularly for elderly users and people who may struggle with complex medical labels.

Users can scan a medicine strip or upload an image of a prescription. The application uses Amazon Nova Lite to extract medicine information and generate a simplified explanation. It also provides interaction checks for supported medicine combinations and can read the result aloud in English, Hindi, or Telugu.

> **Important:** AR HealthFirst is an assistive prototype, not a medical device or a substitute for a qualified doctor or pharmacist. Its interaction database is limited to the combinations implemented in the project. It may not identify every possible interaction. Always confirm medication decisions with a healthcare professional.

## 🎯 The Problem

Medicine packaging and prescriptions can be difficult to interpret, especially for older adults and people who are not comfortable reading medical terminology or English-language labels.

This can contribute to:
- Confusion about medicine names and compositions.
- Uncertainty about dosage instructions and schedules.
- Difficulty identifying potential interactions between medicines.
- Dependence on others to interpret prescriptions and medicine labels.

## 💡 Our Approach

AR HealthFirst aims to make medication information more accessible through a simple camera-based workflow:

1. **Scan or upload** a medicine strip or prescription.
2. **Extract information** from the image using Amazon Nova Lite.
3. **Review the result** in simplified, easy-to-understand language.
4. **Check supported interactions** against the application's medicine database.
5. **Listen to the explanation** in English, Hindi, or Telugu.

## ✨ Key Features

| Feature | Description |
|---|---|
| 📷 Live medicine scanner | Scan medicine packaging using the device camera. |
| 🖼️ Image upload | Upload a medicine image from the device gallery. |
| 🧪 Composition extraction | Extract medicine names and composition details from supported images. |
| ⚠️ Drug interaction checker | Check for potential interactions across the 40+ combinations included in the project database. |
| 🗣️ Multilingual voice output | Listen to the generated explanation in English, Hindi, or Telugu. |
| 📄 Prescription scanner | Scan a prescription and extract its medicine information. |
| 🗓️ Daily medicine schedule | Generate a daily schedule from the extracted prescription information. |
| 📲 Caregiver alert | Send a WhatsApp alert to a caregiver for interactions classified by the application as severe. |
| 🕘 Scan history | Review previous scans and export scan history. |
| 📱 Installable PWA | Install the application on supported Android devices through the browser. |

*Feature availability and output quality depend on image clarity, model interpretation, and the information available in the application's medicine database.*

## 🧠 AI Models and Services

### Amazon Nova Lite — AWS Bedrock
Used for image understanding and language-based processing, including:
- Reading medicine labels from images.
- Extracting medicine composition information.
- Generating simplified medicine explanations and verdicts.
- Supporting daily medicine schedule generation.
- Processing prescription images.

### Amazon Polly
Used for text-to-speech output so users can listen to the generated explanations in:
- English
- Hindi
- Telugu

## 🏗️ System Architecture

```text
             User
              |
      +-------+--------+
      |                |
 Live Camera       Image Upload
      |                |
      +-------+--------+
              |
        FastAPI Backend
              |
      +-------+-------------------+
      |                           |
  Amazon Nova Lite           Application Logic
  (AWS Bedrock)                    |
      |                    +-------+--------+
      |                    |                |
 Image / Text          Drug Database   Verdict Engine
 Understanding         & Interaction   & Processing
                       Checks
      |                    |                |
      +--------------------+----------------+
                           |
                 Simplified Result
                           |
             +-------------+-------------+
             |             |             |
          On-screen     Amazon Polly   Scan History /
          Explanation   Voice Output   Caregiver Alert
                        (EN/HI/TE)
```

*This is a high-level representation of the workflow described for the project.*

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| AI / Vision / Reasoning | Amazon Nova Lite |
| Cloud AI Platform | AWS Bedrock |
| Text-to-Speech | Amazon Polly |
| Backend | Python, FastAPI |
| AI integration | Boto3 |
| Application modules | `nova_vision`, `drug_db`, `verdict_engine` |
| Frontend | HTML, CSS, JavaScript |
| Application format | Progressive Web App (PWA) |
| Deployment | AWS EC2 |

## 📂 Project Structure

The following illustrates the main modules referenced in the project. Update the tree if your repository uses a different layout.

```text
AR-HealthFirst/
├── main.py
├── nova_vision.py
├── drug_db.py
├── verdict_engine.py
├── static/
│   ├── css/
│   ├── js/
│   └── images/
├── templates/
└── requirements.txt
```

## 🚀 Getting Started

### Prerequisites

- Python 3.9 or later
- An AWS account with access to the required Amazon Bedrock model
- AWS credentials configured locally
- Access to Amazon Polly for voice generation

### 1. Clone the repository

```bash
git clone https://github.com/Sakethram14/ar-healthfirst.git
cd ar-healthfirst
```

### 2. Install dependencies

```bash
pip install boto3 fastapi uvicorn pillow python-multipart pandas
```

If the repository includes a `requirements.txt`, you can install the project dependencies with:

```bash
pip install -r requirements.txt
```

### 3. Configure AWS credentials

Configure credentials using the AWS CLI:

```bash
aws configure
```

Ensure that the configured AWS identity has the permissions required by the application to access Amazon Bedrock and Amazon Polly.

### 4. Start the application

```bash
uvicorn main:app --reload --port 8000
```

### 5. Open the application

Visit:

```text
http://localhost:8000
```

## 🌍 Social Impact

AR HealthFirst is aligned with **United Nations Sustainable Development Goal 3: Good Health and Well-Being**.

The project focuses on improving access to understandable medicine information for elderly users, including people in rural communities who may face language barriers or have limited access to immediate assistance interpreting medicine labels.

By combining image understanding, simplified explanations, interaction checks, and multilingual voice output, the prototype explores how AI can make medicine information more accessible.

## 👥 Team

| Team Member | Contribution |
|---|---|
| **Saketh Ram** | ML pipeline, data science, and backend development |
| **Sailesh** | Cloud infrastructure and Amazon Nova API integration |
| **Kaarthikeya** | Security, DevOps, and frontend development |

## ⚕️ Safety and Limitations

- The application provides informational assistance; it does not diagnose conditions or prescribe medication.
- The interaction checker covers the combinations represented in the project's database. It is not an exhaustive clinical interaction reference.
- AI-generated extraction and explanations can be incomplete or incorrect, particularly when images are blurry, incomplete, or poorly lit.
- Generated schedules and extracted instructions must be checked against the original prescription by a qualified healthcare professional.
- Do not start, stop, combine, or change the dosage of medicines based only on the application's output.

## 🔗 Links

- **GitHub Repository:** [AR HealthFirst](https://github.com/Sakethram14/ar-healthfirst)
- **Hackathon:** Amazon Nova AI Hackathon on Devpost

---

<div align="center">

**AR HealthFirst — Making medicine information easier to understand, one scan at a time.**

</div>
