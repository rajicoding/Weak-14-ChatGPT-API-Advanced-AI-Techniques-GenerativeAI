\# 🍳 Chef Assistant – AI-Powered Conversational Cooking Assistant



\## 1. Project Overview



Chef Assistant is an AI-powered conversational cooking assistant that helps users discover recipes based on the ingredients they have available.



Powered by Google's Gemini API, the application understands natural-language ingredient inputs, identifies available and unavailable ingredients, extracts quantities, and generates personalized recipe suggestions across different cuisines.



The system follows a structured pipeline that separates ingredient extraction from recipe generation. It also incorporates content moderation, JSON structure validation, ingredient validation, and recipe quality evaluation to improve the reliability of generated results.



\## 2. Project Objectives



\- Understand ingredient information from natural-language user inputs.

\- Identify available and unavailable ingredients.

\- Extract and normalize ingredient quantities.

\- Generate recipes based on available ingredients.

\- Suggest recipes across different cuisines.

\- Avoid using ingredients explicitly mentioned as unavailable.

\- Validate generated recipe structures and ingredient quantities.

\- Provide an interactive conversational cooking experience.



\## 3. Key Features



\### 3.1 Natural Language Ingredient Extraction



\- Accepts ingredients through natural-language text.

\- Identifies available and unavailable ingredients.

\- Extracts ingredient quantities.

\- Handles negations and exceptions.

\- Standardizes ingredient names using lemmatization.

\- Handles vague or unspecified quantities using the value "Not specified".



\### 3.2 Ingredient Normalization



\- Normalizes ingredient names and plural forms.

\- Standardizes quantity representations.

\- Maintains a structured representation of ingredient information.

\- Distinguishes between available and unavailable ingredients.



\### 3.3 AI-Powered Recipe Generation



\- Generates exactly three recipe suggestions.

\- Provides Spanish, Asian, and Indian cuisine options.

\- Uses available ingredients as the primary basis for recipe generation.

\- Lists additional ingredients separately.

\- Includes servings, preparation time, cooking time, and step-by-step instructions.

\- Avoids using ingredients explicitly identified as unavailable.

\- Preserves the distinction between available and additional ingredients.



\### 3.4 Content Moderation



\- Includes an LLM-based moderation layer.

\- Checks user inputs for potentially harmful content.

\- Flags threats, violence, weapons, and plans to cause harm according to the defined moderation rules.

\- Prevents flagged inputs from proceeding to ingredient extraction and recipe generation.

\- Maintains the moderation function separately in the shared utility module.



\### 3.5 Recipe Validation



\- Validates the JSON structure of generated recipes.

\- Checks ingredient names and quantities.

\- Identifies unavailable ingredient violations.

\- Evaluates recipe quantity suitability.

\- Evaluates overall recipe quality.



\### 3.6 Conversational User Interface



\- Built using Panel.

\- Allows users to enter ingredients through a text input.

\- Displays ingredient-based recipe suggestions.

\- Maintains conversation history within the application session.



\## 4. System Architecture



The application follows a modular, sequential workflow.



1\. User enters ingredients in natural language.

2\. Content moderation checks the input.

3\. Safe inputs proceed to ingredient extraction.

4\. Ingredient extraction identifies available and unavailable ingredients and their quantities.

5\. Extracted ingredient information is converted into structured JSON.

6\. Recipe generation uses the structured ingredient information.

7\. Three cuisine-specific recipes are generated.

8\. Generated recipes are formatted and displayed through the Panel interface.



Flagged inputs are stopped before ingredient extraction and recipe generation.



\## 5. Technologies Used



| Technology | Purpose |

|---|---|

| Python | Core programming language |

| Google Gemini API | Ingredient extraction, recipe generation, and moderation |

| Panel | Conversational user interface |

| Pandas | Data handling and evaluation |

| NumPy | Numerical operations |

| Scikit-learn | Evaluation utilities |

| NLTK | Text normalization and lemmatization |

| JSON | Structured data representation |

| Python-dotenv | Environment variable management |

| Jupyter Notebook | Development and experimentation |



\## 6. Project Structure



```text

Chef\_Assistant/

│

├── notebooks/

│   ├── 1\_Ingredient\_Evaluation.ipynb

│   ├── 2\_Robustness\_Evaluation.ipynb

│   ├── 3\_Recipe\_Generation.ipynb

│   ├── 4\_Chef\_Assistant\_Application.ipynb

│   └── 5\_Moderation\_Evaluation.ipynb

│

├── reports/

│   ├── ingredient\_evaluation.json

│   ├── robustness\_evaluation.json

│   └── consolidated\_evaluation\_report.json

│

├── src/

│   └── utils.py

│

├── .env

├── .gitignore

├── requirements.txt

└── README.md

```



\## 7. Installation and Setup



\### Prerequisites



\- Python 3.10 or later

\- Anaconda or Python environment

\- Google Gemini API key

\- Jupyter Notebook



\### Step 1: Clone the Repository



```bash

git clone <your-github-repository-url>

```



```bash

cd Chef\_Assistant

```



\### Step 2: Create and Activate the Environment



```bash

conda create -n aiml1 python=3.12

conda activate aiml1

```



\### Step 3: Install Dependencies



```bash

pip install -r requirements.txt

```



\### Step 4: Configure the Gemini API Key



Create a `.env` file in the project root directory.



Add your Gemini API key:



```text

GEMINI\_API\_KEY=your\_gemini\_api\_key

```



Do not upload the `.env` file or expose your API key in the repository.



\### Step 5: Launch Jupyter Notebook



```bash

jupyter notebook

```



Open the notebooks in the `notebooks` directory.



Run the application using:



`4\_Chef\_Assistant\_Application.ipynb`



\## 8. Evaluation and Results



The project includes separate evaluation workflows for ingredient extraction, robustness, recipe generation, and moderation.



\### 8.1 Ingredient Extraction Evaluation



Evaluated using 17 test cases.



| Metric | Result |

|---|---:|

| Available ingredient name F1-score | 1.00 |

| Unavailable ingredient name F1-score | 1.00 |

| Available ingredient quantity accuracy | 100% |

| Unavailable ingredient quantity accuracy | 100% |

| Ingredient availability classification accuracy | 100% |

| JSON structure accuracy | 100% |



\### 8.2 Robustness Evaluation



Evaluated using 8 additional test cases.



| Metric | Result |

|---|---:|

| Available ingredient name F1-score | 1.00 |

| Unavailable ingredient name F1-score | 1.00 |

| Available ingredient quantity accuracy | 100% |

| Unavailable ingredient quantity accuracy | 100% |

| Ingredient availability classification accuracy | 100% |

| JSON structure accuracy | 100% |



\### 8.3 Recipe Generation Evaluation



Evaluated using 5 test cases, generating 15 recipes.



| Evaluation Metric | Result |

|---|---:|

| Recipe JSON structure validation | 5/5 valid |

| Ingredient name accuracy | 100% |

| Ingredient quantity accuracy | 83.33% |

| Unavailable ingredient violations | 0 |

| Quantity suitability | 14/15 suitable |

| Recipe quality evaluation | 15/15 rated good |



Recipe quality and quantity suitability were assessed using an LLM-based evaluation approach. These are preliminary evaluation results and should be interpreted with the limitations of automated judging in mind.



\### 8.4 Moderation Evaluation



Tested with safe and harmful input examples.



\- Safe inputs were classified as Safe.

\- Explicit threats and harmful inputs were classified as Flagged.

\- Flagged inputs were prevented from proceeding to recipe generation.



\## 9. Limitations



\- Recipe quality and moderation depend on LLM-generated decisions.

\- Generated recipes may occasionally contain quantity inaccuracies.

\- Automated evaluation results are based on limited test datasets.

\- Gemini API usage is subject to model availability and API rate limits.

\- Moderation is a basic LLM-based mechanism and is not a dedicated safety classifier.

\- Recipe suggestions may require human review for culinary accuracy and suitability.



\## 10. Future Enhancements



\- Expand ingredient extraction and robustness test datasets.

\- Improve recipe quantity consistency.

\- Introduce more cuisine categories and dietary preferences.

\- Add ingredient substitution recommendations with explicit user approval.

\- Improve moderation using a dedicated safety classification approach.

\- Add recipe ratings and user feedback.

\- Explore image-based ingredient recognition.

\- Enhance the conversational interface and user experience.



\## 11. Conclusion



Chef Assistant demonstrates the integration of Large Language Models, natural language processing, structured JSON generation, validation, and conversational interfaces in a practical AI application.



The project emphasizes separating ingredient extraction from recipe generation and evaluating individual components independently to improve system reliability.



It provides a foundation for building more intelligent, interactive, and context-aware cooking assistants.



\---



\*\*Developed as an Applied AI project using Python and Google's Gemini API.\*\*

