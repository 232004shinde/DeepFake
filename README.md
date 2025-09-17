PrismaCheck is an AI-powered deepfake detection system built using an ensemble of CNN + Transformer models with a transparent step-by-step pipeline. The platform allows users to securely upload media files, which are analyzed for authenticity across multiple modalities (image, video, and audio).

🚀 Features

🔒 Secure Upload – Client-side validation and encrypted uploads. Media is never stored permanently; processed in a secure sandbox.

⚙️ Preprocessing – Frame extraction, face tracking, and voice isolation. Normalized resolution, FPS, and audio sample rate for consistent analysis.

👁️ Feature Analysis – Spatial, temporal, and audio biometrics (blur/edges, eye-blink cadence, lip-sync drift, spectral artifacts).

🧠 Model Inference – Ensemble of CNN + Transformer models with cross-modal fusion for robustness.

📊 Confidence Scoring – Calibrated likelihood scores with thresholds:

✅ Green: Authentic (<40%)

🟨 Amber: Suspect (40–70%)

❌ Red: Likely Deepfake (>70%)

📑 Explainability Report – Key signals, heatmaps, and highlighted frames/segments that influenced the detection decision.

🛠️ Tech Stack

Frontend: React + TailwindCSS

Backend: Node.js + Express

Database: MongoDB (for user data & reports)

AI Models: CNN + Transformer (PyTorch/TensorFlow)

Deployment: Docker, Render/Heroku, MongoDB Atlas
