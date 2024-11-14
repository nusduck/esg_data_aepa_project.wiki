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






