# AI Fake Medical Advice Detector

## Project Overview
The AI Fake Medical Advice Detector is an NLP-based system designed to identify misleading or false medical advice from health-related text.

The system analyzes medical claims and classifies them as:

- Medically Correct
- Misinformation

It also provides an explanation and confidence score for each prediction.

---

## Tools and Technologies

- Python
- HuggingFace Transformers
- spaCy
- ScispaCy
- Natural Language Processing (NLP)
- Jupyter Notebook

---

## System Workflow

1. User inputs a piece of medical advice.
2. The system performs text preprocessing.
3. Medical entities such as diseases or treatments are detected using spaCy.
4. A HuggingFace NLP model analyzes the claim.
5. The system classifies the advice as medically correct or misinformation.
6. An explanation is generated for the prediction.

---

## Example

Input:
Drinking lemon water cures cancer.

Output:
Classification: Misinformation  
Explanation: There is no scientific evidence that lemon water cures cancer.

---

## Project Structure

AI-Fake-Medical-Advice-Detector

AI_Fake_Medical_Advice_Detector.ipynb  
sample_inputs_outputs.txt  
architecture_diagram.png  
README.md

---

## Conclusion

This project demonstrates how AI and NLP can be used to detect misleading medical advice and help promote reliable healthcare information.