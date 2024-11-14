## Project Overview
### 📚Project Name: ESG Information Extraction and Analysis System 
**📖 Welcome to the world of ESG, where we dive deep into the realms of Environment, Social, and Governance data, extracting insights with the finesse of a ninja and the precision of a Swiss watch.**
### ⭐Main Future:
- AI-Powered Backend: Cutting-edge AI drives deep ESG data extraction and analysis.
- Interactive Frontend: Dive into an immersive ESG data experience.
- BERT Integration: Simplifying NLP for seamless processing.
- Comprehensive Scoring: Expert ESG assessment tailored for the financial sector.
- Dual Verification: Human-AI collaboration for higher data accuracy.


## System Architecture
### Frontend architecture diagram

### Backend Architecture Diagram


## Frontend
### Project Structure and Component Setup
##### 📰Pages
**Home Page:**
- Function: Acts as the entry point with options for navigation, project introduction, and an "Evaluate" button to proceed to the Evaluate Page.
- Icons: lucide-react
**Evaluate Page:**
- Function: This page allows users to upload files and initiate evaluation. The uploaded data will then move into the Prompt Management System.
- Animation: Add file upload animation, success will show success, failure will show error.
**Model Page:**
- Function: Displays the score model, key indicators, and specific case details for the ESG analysis.
- Animation: When the mouse hovers over the card, an enlarged effect and a silver-green border will appear. At the same time, animate the data proportion progress bar and insert pictures.

**Analysis Page:**
- Function: Main dashboard that provides an overview of ESG metrics and allows navigation between different categories (Overall, Environmental, Social, Governance).
- UI Elements: 
Add navigation options (like buttons or tabs) for switching between Overall, ENV, SOC, and GOV sections.
Use components like ESGBreakdown.tsx and MetricChart.tsx to display detailed metrics with charts and progress indicators.
- Animations: 
Smooth transitions when switching between sections. 
Interactive charts with tooltips, animations on data load, and possibly loading animations on initial load.

**Validation Page:**
- Function: Because there will be some errors in AI identification tags, now we identify the tags with low scores by checking and scoring, and make manual modification. People in the program.

**Contact Page:**
- Function: Contains contact information and a feedback form for user suggestions.
- UI Elements: Form elements for users to input their information and suggestions.
- Animation: Success/failure animation on form submission, such as a checkmark for successful submissions or error messages.

**Effort Page:**
- Seems to be a placeholder (could have specific content if required later).

##### 💿Components
- Import File: Manages file uploads and shows success feedback.
- Prompt Management System: Manages sections like Parse, Annotate, Realtime Parse, Green Wash, Retrieve.
- Dashboard: Displays navigation options (Overall, ENV, SOC, GOV) and charts (Line, Pie, Bar, etc.)
- Charts: Separate components for Line Chart, Card, Pie Chart, Bar Chart, Progress Line, Realtime News, Wash Green.


### Frontend Setup
**Create a React Project:** Use npx create-react-app esg-website --template typescript to set up a TypeScript-based React project.

**Install Dependencies:** 
- Charting: ```recharts```
- Icon: ```lucide-react```
- Animations: ```framer-motion```

**File structure:** 



### Data Flow
##### Import Data
- Evaluate Page: Handles file imports. Once a file is imported, parse it and store the data in a global state.
##### Data Passing:
- Pass imported data to the Dashboard and Prompt Management System to update the visualizations and indicators in real-time.

### Styling and UI
For the Styling and UI of the ESG website, we’ll use a dark green theme to give a professional, eco-friendly look. The primary colors will include deep green shades for backgrounds and highlights, complemented by lighter greens and white for text and accents. We’ll use Tailwind CSS to handle most of the styling, leveraging its utility classes for rapid development, and some custom CSS for finer adjustments.

##### Key Styling Elements
🤩Theme Colors:
- Dark Green for backgrounds to create a solid, eco-focused look.
- Accent Green for highlights, buttons, and hover effects, providing a bright contrast that draws attention to key elements.
- Light Green and White for text to maintain readability and visual appeal against dark backgrounds.

##### Layout and Component Styling
🤩Layout and Component Styling
- Navbar: A fixed navbar with a dark green background and icons for easy navigation between pages. Hover effects and active states will be styled with accent greens to improve user interaction.
- Dashboard and Cards: The dashboard will feature individual cards for Environment, Society, and Governance metrics. Tailwind’s utility classes will allow quick adjustments to padding, margins, and borders to give these components a clean, modular look.
- Icons: We’ll use the Lucide icons library for navigation icons, adding a modern touch and enhancing visual clarity.
##### Animations
* Mainly focused on dashboard and analysis pages, icons and cards.
* By using Tailwind CSS for utility-driven styling, we can maintain a consistent color scheme and adapt easily to design updates. The dark green theme combined with clean animations will give the ESG website a polished, environmentally-conscious aesthetic.



## Data Transmission Flow
### Data Transmission Flow
🖥️Frontend （React + TypeScript）

   ---->Intermediate Backend（Node.js + Express）

   ---->Data Processing Backend （Python）

   <---- Data Transmission（Node.js + Express）


### Technical Summary
##### · Frontend：🖥️
Handles file uploads, data requests, and displaying results.
##### · Handles file uploads, data requests, and displaying results.
Processes frontend requests, manages file uploads and data parsing, and invokes the Python backend.
##### · Data Processing Backend: ⌨️
Handles complex data processing tasks and returns results to the Node.js server.
##### · Data Transmission：📤
Data exchange between frontend and backend occurs through HTTP requests and responses, while Python and Node.js communicate through subprocess interactions.
##### · Highlights:
This architecture supports good modularization, suitable for frontend-backend separation, and is ideal for applications that require heterogeneous data processing (JavaScript and Python) and complex data analysis.




## Backend
### Module Introduction
##### 📤 Batch Download
**Ever felt like your computer is your personal assistant? This module makes it happen! It fetches ESG reports faster than you can say "sustainability," logging every step like a digital diary.**

**Main Features:**
- Bulk PDF Download: Reads keywords from CompanyList.csv and scours Google for "sustainability report 2022" PDFs. Snags the first match and saves it locally. It's like speed dating for documents! 
- Log Everything: Logs each download success or failure in down_loadlog.csv. Think of it as your ESG report scorecard.   
- Progress Parade: Watch the download progress with tqdm like it's a parade of PDFs. 
  
**Highlights:**
- Automation Galore: Minimizes manual labor, maximizing your chill time. 
- User Agent Magic: Disguises requests to avoid the "bot block."  

### 📄PDF Parse (AI-driven)  PDF Parsing Wizardry 
**Transform PDFs into Markdown masterpieces with the help of Google's Gemini-Flash model. It's like magic, but real!**

**Main Features:**
- PDF Sorcery: 
Converts each page into images, capturing tables and charts with RapidLayout.   
- Image Whisperer: 
Uses Gemini-Flash for image-to-Markdown transformation. Multithreading for speed! 
- Log Everything: 
Keeps track of every PDF's journey to Markdown glory. 

**Highlights:**
- Automated Brilliance: Reads, parses, and converts with minimal human intervention. 
- Multithreading Marvel: Faster than a speeding bullet! 
- Configurable: Adjust settings with YAML files and command-line magic. 

**Effects:**
##### Original format:
后端-图一
##### Parse Result:
后端-图二

### 🧹Data Cleaned Data Detox
**Cleans up Markdown content like a digital Marie Kondo, ensuring your data sparks joy.**
##### Main Features
- Table Transformation: 
Converts Markdown tables into readable text. 
- Markdown Makeover: 
Strips away formatting for pure text bliss. 
- Unit Unification: 
Standardizes units like a linguistic diplomat. 
- Text Tidying: 
Cleans up pesky characters and spaces. 
- Sentence Splitting: 
Cleverly splits sentences without tripping over abbreviations. Highlights
- Automated Efficiency: Cleans data with the grace of a seasoned butler. 
- Flexible Configurations: Tailor settings to your heart's content.   

### Text Filter 🗑️ 
- Sifts through text like a gold miner, keeping only the ESG nuggets. 
- Using the high scoring BERT large model https://huggingface.co/yiyanghkust/finbert-esg already available on the Hugging Face platform, the large volume of original text is filtered to pick out only sentences about ESG related to facilitate subsequent operations. Powerful natural language understanding through large models, no training required to obtain classification results.
- Example: 
Here's a graph of the distribution of data on sentence scores vs. density
后端-图三
- We intercept ESG texts with scores above 0.9. This step filters out roughly 60% of the non-ESG-related text in a company's annual report.

### ✍️Text Annotate (AI-driven) Annotation Awesomeness
**Uses Gemini-Flash for text annotation, turning words into JSON gems.**
##### Main Features
- Text Annotation: 
Annotates text with BIO scheme precision
后端-文件一
后端-文件二
- Log Everything: 
Tracks every annotation adventure. 

##### Highlights
- Automated Annotation: Annotates with AI flair, free your hands.
- Multithreading Power: Speedy and efficient.   

##### Effects
**Outputs:**
后端-图四


### NER Recognize 🔍 
- Sniffs out entities like a digital bloodhound, capturing names and metrics. 
- The BERT model we mainly fine-tuned is the https://huggingface.co/dslim/[bert-base-NER](https://huggingface.co/dslim/bert-base-NER) on the hugging face platform
- Data enhancement of 33 annotated Singapore Annual report texts on the financial sector

a. Combining labels with small sample sizes of the same nature

b. Retain about 15 percent of non-physical sentences

c. Oversampling low frequency tags

- Train to the best.
- Final parameters 110M
- Performance on evaluation set：

'eval_loss': 0.5392122268676758, 

'eval_accuracy': 0.86078280389976,

'eval_precision': 0.8499407766536674, 

'eval_recall': 0.86078280389976, 

'eval_f1': 0.8526105924205835

后端图五，后端图六

- We also finetuned https://huggingface.co/nbroad/ESG-BERT which is a BERT model for ESG text categorization of 110M parameters. But its performance is a little bit worse than base-NER.

- And We finetuned https://huggingface.co/dslim/[bert-large-NER](https://huggingface.co/dslim/bert-large-NER/)/, a lager model which has 340M parameters, as well. This model has a slightly better performance, but with a huge training cost.

### Metric Result 📈 
- Crafts ESG metric masterpieces: Input ESG annual report text, output entity identification labels. Examples are shown below:
**Input:**
后端图七
**Output (Scripted results):**
后端图八

### 🕵️‍♂️Data Retrieve (AI-driven) Data Detective
**Retrieves answers from ESG reports using LLM magic, like a digital Sherlock Holmes.**
##### Main Features
- Long context window of up to one million tokens(text: Over 700,000 words).
- Multi-token polling.
- Structured output format: Output as designated JSON format.
- Log Everything: Chronicles each retrieval quest. 

##### Highlights
- Automated Sleuthing: Finds answers with AI finesse.   
- Handling lengthy texts, a 200-page PDF is no problem.

##### Effects
We can get the structured format like below:
后端图九
后端图十

##### Retrieve Questions
后端图十一

### Data Validation
**Ensures data accuracy with the precision of a Swiss watchmaker.**

📤Improve the quality of retrieved data and make it more accurate as the input of scoring system

📖 Cross validation

🕵️‍♂️Find and specify the part which should be reviewed manually

✍️Create a validation system and compute the confidence scores

##### Step 1: Missing fields (round 1) 🔍 
- Missing question_id
- Empty response
- Values included in the list of invalid values

##### Step 2: Remove and count repetitive units for percentage ("%" in "value") 📚

##### Step 3: Missing fields (round 2) 📖
- After removing the "%" from "value", it recognizes "value" which should be output as a number but is actually output as text.
- This part directly identifies the number of all missing_fields ("value") in the first 43 metrics and replaces them all with "N/A".

##### Step 4: 🎓Unify units

     "t": ["tons", "metric tons", "tonnes"], 
     "tCO2e": ["tonnes of CO2 equivalent", "tonnes of CO2e", "tonnes of carbon dioxide equivalent", "tonnes CO2e"],
     "m³": ["m³", "cubic meters"],
     "Percentage (%)": ["%", "percent", "percentage"],

##### Step 5: Missing fields (round 3)  ✍️📝 
- Invalid "value" & empty response of three text metrics
- "B-GOV_CER_LRC", "B-GOV_ALF_AFD", "B-GOV_ASS_ASR"

##### Step 6: Groups of metrics whose sum should be 1  ⏳
    "B-SOC_GED_CEG_M": {"required": True, "unit": "Percentage (%)"},
    "B-SOC_GED_CEG_F": {"required": True, "unit": "Percentage (%)"},

    "B-SOC_GED_NHG_M": {"required": True, "unit": "Percentage (%)"},
    "B-SOC_GED_NHG_F": {"required": True, "unit": "Percentage (%)"},

    "B-SOC_AGD_CEA_U30": {"required": True, "unit": "Percentage (%)"},
    "B-SOC_AGD_CEA_B35": {"required": True, "unit": "Percentage (%)"},
    "B-SOC_AGD_CEA_A50": {"required": True, "unit": "Percentage (%)"},

    "B-SOC_AGD_NHI_U30": {"required": True, "unit": "Percentage (%)"},
    "B-SOC_AGD_NHI_B35": {"required": True, "unit": "Percentage (%)"},
    "B-SOC_AGD_NHI_A50": {"required": True, "unit": "Percentage (%)"},
    
    "B-SOC_AGD_TOR_U30": {"required": True, "unit": "Percentage (%)"},
    "B-SOC_AGD_TOR_B35": {"required": True, "unit": "Percentage (%)"},
    "B-SOC_AGD_TOR_A50": {"required": True, "unit": "Percentage (%)"},

##### Step 7: Unify "value" of "B-GOV_ASS_ASR"💡
- Find all reports that have "internal" or/and "external" or "N/A" fields in "value" under the question_id "B-GOV_ASS_ASR" and keep only those fields (upper case and lower case are acceptable) that correspond to these fields in the "value". (uppercase and lowercase are fine)
- Perform the following operations on the modified json file generated after completing step 1, all the reports that do not have "internal" or "external" or "N/A" fields in the "value" under the question_id "B-GOV_ASS_ASR" or "N/A" fields under the question_id "ASSOV_ASSR" are output to a csv file.

##### Step 8: Specify the quality of the retrieving process
- 📝Reduced items:
Missing question_id: deduct one point

Describe the invalid values with text rather than "N/A"- deduct 0.3 points

Unit inconsistency - deduct 0.3 points

Repeated occurrence of units (%) - deduct 0.3 points

The sum of percentages is not equal to 1 in a group- deduct 1 point for a group

- 🏆🎉🎉The histogram of confidence scores:
后端图十二
##### Step 9: "Human-in-the-loop" 👩‍🏫👨‍🏫
- 📉Low-quality ESG reports
后端图十三
- ✍️Irregular expression for the metric "B-GOV_ASS_ASR"


### 📈 Scored Model 
- ♻️ Quantitative ESG Assessment: The scoring model evaluates ESG performance comprehensively across Environmental, Social, and Governance (ESG) dimensions, acting as a “seasoned judge.
- 📝 Weighted Metrics Analysis: Uses a structured model where each ESG dimension includes specific metrics with weighted significance—for example, GHG emissions, energy and water usage, and governance structures
- 🔍 Differentiation of Positive and Negative Metrics: Metrics are classified as either positive or negative based on their environmental, social, and governance implications. Positive metrics (e.g., diversity, employment, health and safety) contribute positively to the ESG score, where higher values indicate better performance. In contrast, negative metrics (e.g., greenhouse gas emissions, waste, water usage) are scored such that lower values reflect better performance. The classification ensures that each metric is aligned with its impact, allowing the scoring model to accurately represent a company’s ESG performance. By applying appropriate z-score transformations, positive metrics reward high values, while negative metrics penalize them, fostering a balanced assessment across various ESG dimensions.

后端图十四

**🕵️‍♂️ The weighting of these ESG indicators is based on standards from MSCI ESG Ratings, SASB (Sustainability Accounting Standards Board), GRI (Global Reporting Initiative), and UN PRI (Principles for Responsible Investment).**

- 🎉 Benchmarking with Z-Score Standardization: Applies z-score normalization to compare company performance against industry benchmarks, allowing for fair evaluation across organizations of different scales. Fixed baseline averages use a set benchmark that doesn't change with new data. This approach ensures stability in scoring and allows for consistent comparisons over time. It’s especially useful for long-term performance tracking.

- 📖 Adaptive to Missing Data: Missing data is assigned a neutral score of 5 on a 1-10 scale, ensuring that unavailable information neither rewards nor penalizes the final ESG score.

- 💯 Intuitive Letter Rating System: Summarizes ESG performance with a letter rating from ‘AAA’ to ‘CCC,’ making it easy to interpret results and identify sustainability leaders and laggards.

- 🏆 Summary Table of Company Scores: 
后端图十五

📰 Displays Total ESG Score alongside Environmental (ENV), Social (SOC), Governance (GOV), and Coverage Scores for each company. 

🚨 Shows detailed metric scores under each dimension (e.g., ENV_GHG, SOC_Training, GOV_Ethics).

Corresponding Letter Rating (e.g., AA, BBB) indicating ESG performance relative to peers.

### 🚨Green Wash Analysis (AI-driven) Greenwashing Guardian
**Detects greenwashing with Gemini-Flash, ensuring ESG integrity.**
##### Main Features
- Greenwashing Detection: Analyzes reports for greenwashing shenanigans. 
- Customized greenwashing assessment rules: Adjust the prompt to modify our greenwashing rules.
 
##### Highlights
- Automated Vigilance: Guards against greenwashing with AI insight.   

##### Rule of assessment
后端图十六

### 📰Real-time Information Obtain (AI-driven) Real-time ESG Sleuth
**Hunts for real-time ESG info like a digital news hound.**
##### Main Features
- Real-time Search by AI based on Google: Fetch the latest ESG news with flair. 
- Comprehensive summary: Includes both positive and negative reviews, allowing you to learn more.
##### Highlights
- Automated News Gathering: Keeps you updated with real-time ESG insights.   
##### Examples
后端图十七











