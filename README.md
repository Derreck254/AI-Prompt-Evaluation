# AI-Prompt-Evaluation
Projects showcasing AI evaluation, data annotation, and technical creativity
# AI Prompt Evaluation Notebook
# Author: Derreck Wafula
# Purpose: Evaluate AI responses for clarity, accuracy, and tone.

import pandas as pd

# Load sample dataset
data = {
    "Prompt": [
        "Explain gravity",
        "Define AI",
        "What is machine learning?",
        "Describe photosynthesis"
    ],
    "AI_Response": [
        "Gravity pulls objects toward the Earth.",
        "AI is when computers perform tasks that require human intelligence.",
        "Machine learning is a subset of AI that learns from data.",
        "Photosynthesis is how plants make food using sunlight."
    ]
}

df = pd.DataFrame(data)

# Evaluation criteria
def evaluate_response(response):
    if "subset" in response or "learn" in response:
        return "✅ Clear and accurate"
    elif "pulls" in response or "sunlight" in response:
        return "✅ Correct and concise"
    elif "robots" in response:
        return "⚠️ Simplistic"
    else:
        return "❌ Needs improvement"

df["Evaluation"] = df["AI_Response"].apply(evaluate_response)

# Display results
print(df)

# Save results
df.to_csv("results_summary.csv", index=False)
