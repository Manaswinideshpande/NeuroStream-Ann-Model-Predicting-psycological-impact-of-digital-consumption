The NeuroStream project focuses on analyzing screen-time data across various media genres—such as technology, finance, crime, and entertainment—to predict the user's "Net Consumption Impact" on cognitive health and emotional stability. By utilizing an Artificial Neural Network (ANN), the model classifies users into "Positive (Progressive)" or "Negative (Regressive)" categories and generates scores for IQ/Critical Thinking and Fear/Conflict.

Project Title: NeuroStream ANN Model
Predicting the Psychological Impact of Digital Consumption

🧠 Project Overview
The "Net Consumption Impact" addresses the lack of automated systems to quantify how modern screen habits influence cognitive health. The model proves that digital intake directly shapes mental reality by analyzing time spent on different genres to predict whether a diet contributes to personal growth or cognitive bias.

🚀 Key Features & Objectives
Behavioral Feature Engineering: Maps media categories to psychological outcomes (e.g., Finance to Wealth Literacy, Serials to Conflict Score, and Horror to Fearness).

Predictive Impact Modeling: Uses a Simple Artificial Neural Network (ANN) to classify user profiles as Positive or Negative based on screen-time data.
Cognitive & Emotional Scoring: Generates continuous scores for:
IQ/Critical Thinking Score: Measures problem-solving improvement potential.
Fear/Conflict Score: Measures potential for paranoia or interpersonal aggression.
Data-Driven Feedback: Provides a loop suggesting which content categories to reduce to improve the user's "Positive Impact" score.

🛠️ Tech Stack & Dataset
Frameworks: pandas, numpy, matplotlib, and TensorFlow/Keras (for ANN implementation).
Dataset: user_media_impact.csv containing 1,000 entries.
Input Features: Screen-time hours for Tech, Finance, Comedy, Games, Crime, Serials, Bhakti (Devotional), and News.
Target Variables: IQ_Score, Fear_Conflict_Score, and Label (Positive/Negative).

📊 Methodology
Data Cleaning & Analysis: Initial inspection of data distribution and feature correlations using dataset.describe() and visualization tools.
Impact Mapping: Identifying media habits that act as the strongest predictors of mental well-being versus mental stagnation.
Neural Network Training: Training a simple ANN to learn the non-linear relationships between media consumption and psychological scores.

📈 Summary of Insights
Conflict-Driven Media: Acts as a weight pulling down the positive mental score.
Growth-Oriented Media: Acts as a motor pushing the positive score up.
The AI Assistant: Functions as a "coach" by identifying exactly which digital habits to drop to improve mental health outcomes.
