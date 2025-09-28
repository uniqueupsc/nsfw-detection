# 🚀 Pornographic Content Detection (Computer Vision)

## 📌 Problem Statement
Kutumb, a fast-growing Indian community-building platform, faces challenges in moderating **millions of user-generated posts daily**. Manual moderation is infeasible.  
This project builds an **AI-powered system** that analyzes **visual content (images & video frames)** in real-time, flagging inappropriate content for review.

**Challenges:**
- Maintaining accuracy across diverse content (photos, videos, memes).  
- Scaling to handle **large data volumes**.  
- Avoiding ethical pitfalls like bias and over-censorship.  

---

## 🎯 Business Learnings
- Automating moderation with **AI-driven detection** reduces manual review effort.  
- Scaling video content analysis for **millions of users**.  
- Exploring **ethical considerations** (bias, fairness, transparency).  

---

## 🧑‍💻 Technical Learnings
- **CNNs (Convolutional Neural Networks):** Extracting features from images & frames.  
- **OpenCV:** Frame extraction & preprocessing from videos.  
- **AWS Rekognition:** Large-scale moderation API.  
- **Evaluation:** Precision, Recall, and F1-score for performance measurement.  
- **Deployment:** Scalable system with Docker.  

---

## 🛠️ Tech Stack
- **Languages:** Python  
- **Frameworks:** TensorFlow / PyTorch  
- **Libraries:** OpenCV, NumPy, Pandas, Scikit-learn  
- **Cloud:** AWS Rekognition  
- **Deployment:** Docker  

---

## ⚙️ Workflow
1. **Data Collection**  
   - Public NSFW datasets (e.g., Yahoo Open NSFW, NudeNet dataset).  
   - Balanced dataset with non-explicit content.  

2. **Preprocessing**  
   - Extract frames from videos using OpenCV.  
   - Resize, normalize, augment images.  

3. **Model Training**  
   - Train CNN / fine-tuned pretrained models (ResNet, MobileNet).  
   - Use transfer learning for efficiency.  

4. **Evaluation**  
   - Measure **Precision, Recall, F1-score**.  
   - Test across diverse datasets.  

5. **Deployment**  
   - Containerize with Docker.  
   - API integration with platforms (Kutumb, etc.).  
   - Scale with AWS Rekognition.  

---

## 📊 Metrics
- **Precision**: % of flagged images that are truly NSFW.  
- **Recall**: % of NSFW images correctly flagged.  
- **F1-Score**: Balance between precision and recall.  

---

## ⚖️ Ethical Considerations
- ⚠️ Avoid **cultural bias** (not all skin exposure = NSFW).  
- ✅ Include **human-in-the-loop** for ambiguous cases.  
- 🔎 Provide **explainability & transparency** in moderation decisions.  

---

## 🚀 Future Work
- Expand to **multimodal moderation** (images + text + video).  
- Build **real-time streaming moderation pipeline**.  
- Apply **active learning** to continuously improve the model.  

---

## 📂 Repository Structure
