## Module Introduction
### Batch Download 📤 
**Ever felt like your computer is your personal assistant? This module makes it happen! It fetches ESG reports faster than you can say "sustainability," logging every step like a digital diary.**

**Main Features:**
- Bulk PDF Download: Reads keywords from CompanyList.csv and scours Google for "sustainability report 2022" PDFs. Snags the first match and saves it locally. It's like speed dating for documents! 
- Log Everything: Logs each download success or failure in down_loadlog.csv. Think of it as your ESG report scorecard.   
- Progress Parade: Watch the download progress with tqdm like it's a parade of PDFs. 
  
**Highlights:**
- Automation Galore: Minimizes manual labor, maximizing your chill time. 
- User Agent Magic: Disguises requests to avoid the "bot block."  

## PDF Parse (AI-driven)  PDF Parsing Wizardry 📄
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
- **Original format:**
![](https://hexo.kygoho.win/upload/uploads/30aac6c1-b9b2-457c-92bb-6ede835461df.jpg)
- **Parse Result:**
![](https://hexo.kygoho.win/upload/uploads/19e37e3b-074f-44e0-9e60-c77d0b59fdee.jpg)

## Data Cleaned Data Detox 🧹
**Cleans up Markdown content like a digital Marie Kondo, ensuring your data sparks joy.**

**Main Features:**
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

## Text Filter 🗑️ 
- Sifts through text like a gold miner, keeping only the ESG nuggets. 
- Using the high scoring BERT large model https://huggingface.co/yiyanghkust/finbert-esg already available on the Hugging Face platform, the large volume of original text is filtered to pick out only sentences about ESG related to facilitate subsequent operations. Powerful natural language understanding through large models, no training required to obtain classification results.
- Example: 
Here's a graph of the distribution of data on sentence scores vs. density
![](https://hexo.kygoho.win/upload/uploads/ddc1be4d-1cfb-4da4-8866-2ea7182f80d3.jpg)
- We intercept ESG texts with scores above 0.9. This step filters out roughly 60% of the non-ESG-related text in a company's annual report.

## Text Annotate (AI-driven) Annotation Awesomeness ✍️
**Uses Gemini-Flash for text annotation, turning words into JSON gems.**
**Main Features:**
- Text Annotation: 
Annotates text with BIO scheme precision
  - [BIO Scheme](https://raw.githubusercontent.com/nusduck/esg_data_aepa_project/refs/heads/main/data/esg_metrics/ESG%20Metrics%20BIO%20Tagging%20Scheme.md)
  - [Prompt for annotation](https://raw.githubusercontent.com/nusduck/esg_data_aepa_project/refs/heads/main/data/prompt/anotation/user_prompt.txt)

- Log Everything: 
Tracks every annotation adventure. 

**Highlights:**
- Automated Annotation: Annotates with AI flair, free your hands.
- Multithreading Power: Speedy and efficient.   

**Effects:**
- Outputs:
![](https://hexo.kygoho.win/upload/uploads/1ef14ac5-fd7d-44cc-815d-9a5c3a15c50d.jpg)


## NER Recognize 🔍 
**Sniffs out entities like a digital bloodhound, capturing names and metrics.**
- The BERT model we mainly fine-tuned is the https://huggingface.co/dslim/[bert-base-NER](https://huggingface.co/dslim/bert-base-NER) on the hugging face platform
- Data enhancement of 33 annotated Singapore Annual report texts on the financial sector:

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

![](https://hexo.kygoho.win/upload/uploads/a89cb72d-e171-4844-b892-233408df3bd0.jpg)

- We also finetuned https://huggingface.co/nbroad/ESG-BERT which is a BERT model for ESG text categorization of 110M parameters. But its performance is a little bit worse than base-NER.

- And We finetuned https://huggingface.co/dslim/[bert-large-NER](https://huggingface.co/dslim/bert-large-NER/)/, a lager model which has 340M parameters, as well. This model has a slightly better performance, but with a huge training cost.

## Metric Result 📈 
**Crafts ESG metric masterpieces:**
- Input ESG annual report text, output entity identification labels. 
- Examples are shown below:

**Input:**
```text
"our target is to have 100 % of our branches certified green mark platinum in singapore by the end of 2024 . . table 1 : our energy and carbon footprint 1 : 2023 : energy : total energy consumption megawatt-hours 2 , singapore : 65,832 , hong kong : 10,041 , china : 5,480 , taiwan : 6,394 , india : 19,313 , indonesia : 12,670 , international centres : 1,627 3 , total : 121,357 : energy intensity by total income megawatt-hours/ singapore dollar million , singapore : 4.91 , hong kong : 3.12 , china : 8.88 , taiwan : 11.69 , india : 29.76 , indonesia : 19.37 , international centres : 1.90 , total : 6.09 : a from non-renewables megawatt-hours 4 , singapore : 64,816 , hong kong : 10,041 , china : 5,480 , taiwan : 6,331 , india : 19,135 , indonesia : 12,408 , international centres : 1,627 , total : 119,838 : b from renewables production megawatt-hours , singapore : 1,016 , hong kong : 0 , china : 0 , taiwan : 63 , india : 178 , indonesia : 262 , international centres : 0 , total : 1,519 : purchased renewable energy certificates megawatt-hours 5 , singapore : 0 , hong kong : 10,100 , china : 5,500 , taiwan : 0 , india : 19,200 , indonesia : 13,000 , international centres : 0 , total : 47,800 : carbon 6 : total carbon emissions , market-based tonnes of carbon dioxide equivalent 7 = a + b ii + c , singapore : 37,402 , hong kong : 2,299 , china : 2,180 , taiwan : 3,245 , india : 3,886 , indonesia : 3,084 , international centres : 1,350 , total : 53,446 : total carbon emission intensity , market-based , by total income tonnes of carbon dioxide equivalent/ singapore dollar million 8 , singapore : 2.79 , hong kong : 0.72 , china : 3.53 , taiwan : 5.93 , india : 5.99 , indonesia : 4.72 , international centres : 1.57 , total : 2.68 : a scope 1 tonnes of carbon dioxide equivalent 9 , singapore : 217 , hong kong : 22 , china : 0 , taiwan : 0 , india : 147 , indonesia : 196 , international centres : 0 , total : 582 : b scope 2 tonnes of carbon dioxide equivalent 10 : i . gross location-based , singapore : 16,265 , hong kong : 4,980 , china : 2,068 , taiwan : 2,653 , india : 11,852 , indonesia : 7,185 , international centres : 794 , total : 45,797 "
```
**Output (Scripted results):**
| **Category**            | **Metric**                          | **Singapore** | **Hong Kong** | **China** | **Taiwan** | **India** | **Indonesia** | **International Centres** | **Total**  |
|--------------------------|--------------------------------------|---------------|---------------|-----------|------------|-----------|---------------|---------------------------|------------|
| **Energy**              | Total Energy Consumption (MWh)      | 65,832        | 10,041        | 5,480     | 6,394      | 19,313    | 12,670        | 1,627                     | 121,357    |
| **Energy Intensity**    | MWh/SGD Million                     | 4.91          | 3.12          | 8.88      | 11.69      | 29.76     | 19.37         | 1.90                      | 6.09       |
| **Non-Renewable Energy**| Total (MWh)                         | 64,816        | 10,041        | 5,480     | 6,331      | 19,135    | 12,408        | 1,627                     | 119,838    |
| **Renewable Energy**    | Total (MWh)                         | 1,016         | 0             | 0         | 63         | 178       | 262           | 0                         | 1,519      |
| **Purchased Renewable RECs** | Total (MWh)                   | 0             | 10,100        | 5,500     | 0          | 19,200    | 13,000        | 0                         | 47,800     |
| **Carbon Emissions**    | Total CO₂e (tonnes)                 | 37,402        | 2,299         | 2,180     | 3,245      | 3,886     | 3,084         | 1,350                     | 53,446     |
| **Carbon Emission Intensity** | CO₂e/SGD Million             | 2.79          | 0.72          | 3.53      | 5.93       | 5.99      | 4.72          | 1.57                      | 2.68       |
| **Scope 1 Emissions**   | CO₂e (tonnes)                       | 217           | 22            | 0         | 0          | 147       | 196           | 0                         | 582        |
| **Scope 2 Emissions**   | CO₂e (tonnes, Gross Location-Based) | 16,265        | 4,980         | 2,068     | 2,653      | 11,852    | 7,185         | 794                       | 45,797     |


## Data Retrieve (AI-driven) Data Detective 🕵️‍♂️
**Retrieves answers from ESG reports using LLM magic, like a digital Sherlock Holmes.**

**Main Features:**
- Long context window of up to one million tokens(text: Over 700,000 words).
- Multi-token polling.
- Structured output format: Output as designated JSON format.
- Log Everything: Chronicles each retrieval quest. 

**Highlights:**
- Automated Sleuthing: Finds answers with AI finesse.   
- Handling lengthy texts, a 200-page PDF is no problem.

**Effects:**
We can get the structured format like below:
![](https://hexo.kygoho.win/upload/uploads/c99ef706-c250-4810-b4e0-d07fbbdb04b0.jpg)
```json
# structure of json
(
required = ['value', 'unit', 'from_sentences'],
        properties={
            "value": content.Schema(type=content.Type.STRING),
            "unit": content.Schema(type=content.Type.STRING),
            "from_sentences": content.Schema(type=content.Type.STRING),
        }
)        
```

**Retrieve Questions:**
| **Tags**               | **Questions**                                                                                                                                                    |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| B-ENV_GHG_AET          | What were the total greenhouse gas emissions (in tCO2e) for the reporting period?                                                                                |
| B-ENV_GHG_AE1          | What were the direct greenhouse gas emissions (Scope 1, in tCO2e) from sources owned or controlled by the organization during the reporting period?              |
| B-ENV_GHG_AE2          | What were the indirect greenhouse gas emissions (Scope 2, in tCO2e) from purchased energy during the reporting period?                                           |
| B-ENV_GHG_AE3          | What were the other indirect greenhouse gas emissions (Scope 3, in tCO2e) throughout the organization's value chain during the reporting period?                |
| B-ENV_GHG_EIT          | What is the total emission intensity (tCO2e/[Organisation-Specific Metric, e.g., revenue]) for the reporting period? Please specify the organisation-specific metric used. |
| B-ENV_GHG_EI1          | What is the Scope 1 emission intensity (tCO2e/[Organisation-Specific Metric, e.g., production units]) for the reporting period? Please specify the organisation-specific metric used. |
| B-ENV_GHG_EI2          | What is the Scope 2 emission intensity (tCO2e/[Organisation-Specific Metric, e.g., square footage]) for the reporting period? Please specify the organisation-specific metric used. |
| B-ENV_GHG_EI3          | What is the Scope 3 emission intensity (tCO2e/[Organisation-Specific Metric, e.g., product sold]) for the reporting period? Please specify the organisation-specific metric used. |
| B-ENV_ENC_TEC          | What was the total energy consumption (in MWhs or GJ) during the reporting period?                                                                               |
| B-ENV_ENC_ECI          | What is the energy consumption intensity (MWhs or GJ/[Organisation-Specific Metric, e.g., square footage]) for the reporting period? Please specify the organisation-specific metric used. |
| B-ENV_WAC_TWC          | What was the total water consumption (in ML or m³) during the reporting period?                                                                                  |
| B-ENV_WAC_WCI          | What is the water consumption intensity (ML or m³/[Organisation-Specific Metric, e.g., unit produced]) for the reporting period? Please specify the organisation-specific metric used. |
| B-ENV_WAG_TWG          | What was the total weight of waste generated (in tons) during the reporting period?                                                                              |
| B-SOC_GED_CEG_M        | What percentage of current employees are male?                                                                                                                  |
| B-SOC_GED_CEG_F        | What percentage of current employees are female?                                                                                                                |
| B-SOC_GED_NHG_M        | What percentage of new hires were male during the reporting period?                                                                                             |
| B-SOC_GED_NHG_F        | What percentage of new hires were female during the reporting period?                                                                                           |
| B-SOC_GED_ETG_M        | What percentage of employee turnover was male during the reporting period?                                                                                      |
| B-SOC_GED_ETG_F        | What percentage of employee turnover was female during the reporting period?                                                                                    |
| B-SOC_AGD_CEA_U30      | What percentage of current employees are under 30 years old?                                                                                                    |
| B-SOC_AGD_CEA_B35      | What percentage of current employees are between 30 and 50 years old?                                                                                          |
| B-SOC_AGD_CEA_A50      | What percentage of current employees are above 50 years old?                                                                                                   |
| B-SOC_AGD_NHI_U30      | What percentage of new hires were under 30 years old during the reporting period?                                                                               |
| B-SOC_AGD_NHI_B35      | What percentage of new hires were between 30 and 50 years old during the reporting period?                                                                      |
| B-SOC_AGD_NHI_A50      | What percentage of new hires were above 50 years old during the reporting period?                                                                               |
| B-SOC_AGD_TOR_U30      | What percentage of employee turnover was under 30 years old during the reporting period?                                                                        |
| B-SOC_AGD_TOR_B35      | What percentage of employee turnover was between 30 and 50 years old during the reporting period?                                                               |
| B-SOC_AGD_TOR_A50      | What percentage of employee turnover was above 50 years old during the reporting period?                                                                        |
| B-SOC_EMP_TNM          | What is the total number of employees at the end of the reporting period?                                                                                       |
| B-SOC_EMP_TTN          | What is the total number of employee turnover during the reporting period?                                                                                      |
| B-SOC_DEV_ATH_M        | What were the average training hours per male employee during the reporting period?                                                                             |
| B-SOC_DEV_ATH_F        | What were the average training hours per female employee during the reporting period?                                                                           |
| B-SOC_OHS_FAT          | How many work-related fatalities occurred during the reporting period?                                                                                          |
| B-SOC_OHS_HCI          | How many high-consequence work-related injuries (excluding fatalities) occurred during the reporting period?                                                    |
| B-SOC_OHS_REC          | How many recordable work-related injuries occurred during the reporting period?                                                                                 |
| B-SOC_OHS_RWI          | How many recordable work-related illnesses or health conditions occurred during the reporting period?                                                           |
| B-GOV_BOC_BIN          | What percentage of board directors are independent?                                                                                                            |
| B-GOV_BOC_WOB          | What percentage of board directors are women?                                                                                                                  |
| B-GOV_MAD_WMT          | What percentage of the senior management team are women?                                                                                                       |
| B-GOV_ETB_ACD          | How many the anti-corruption disclosures had made?                                                                                                             |
| B-GOV_ETB_ACT_N        | How many employees received anti-corruption training during the reporting period?                                                                              |
| B-GOV_ETB_ACT_P        | What percentage of employees received anti-corruption training during the reporting period?                                                                    |
| B-GOV_CER_LRC          | What are all the relevant sustainability or ESG-related certifications held by the organization?                                                               |
| B-GOV_ALF_AFD          | Which frameworks (such as GRI, TCFD, SASB, SDGs, etc.) and disclosure practices has the report adopted?                                                        |
| B-GOV_ASS_ASR          | What type of assurance (internal, external, or none) has been provided for the sustainability report?                                                          |


## Data Validation
**Ensures data accuracy with the precision of a Swiss watchmaker.**

📤Improve the quality of retrieved data and make it more accurate as the input of scoring system

📖 Cross validation

🕵️‍♂️Find and specify the part which should be reviewed manually

✍️Create a validation system and compute the confidence scores

**Step 1:** Missing fields (round 1) 🔍 
- Missing question_id
- Empty response
- Values included in the list of invalid values

**Step 2:** Remove and count repetitive units for percentage ("%" in "value") 📚

**Step 3:** Missing fields (round 2) 📖
- After removing the "%" from "value", it recognizes "value" which should be output as a number but is actually output as text.
- This part directly identifies the number of all missing_fields ("value") in the first 43 metrics and replaces them all with "N/A".

**Step 4:** 🎓Unify units

     "t": ["tons", "metric tons", "tonnes"], 
     "tCO2e": ["tonnes of CO2 equivalent", "tonnes of CO2e", "tonnes of carbon dioxide equivalent", "tonnes CO2e"],
     "m³": ["m³", "cubic meters"],
     "Percentage (%)": ["%", "percent", "percentage"],

**Step 5:** Missing fields (round 3)  ✍️📝 
- Invalid "value" & empty response of three text metrics
- "B-GOV_CER_LRC", "B-GOV_ALF_AFD", "B-GOV_ASS_ASR"

**Step 6:** Groups of metrics whose sum should be 1  ⏳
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

**Step 7:** Unify "value" of "B-GOV_ASS_ASR"💡
- Find all reports that have "internal" or/and "external" or "N/A" fields in "value" under the question_id "B-GOV_ASS_ASR" and keep only those fields (upper case and lower case are acceptable) that correspond to these fields in the "value". (uppercase and lowercase are fine)
- Perform the following operations on the modified json file generated after completing step 1, all the reports that do not have "internal" or "external" or "N/A" fields in the "value" under the question_id "B-GOV_ASS_ASR" or "N/A" fields under the question_id "ASSOV_ASSR" are output to a csv file.

**Step 8:** Specify the quality of the retrieving process
- 📝Reduced items:
    Missing question_id: deduct one point

    Describe the invalid values with text rather than "N/A"- deduct 0.3 points

    Unit inconsistency - deduct 0.3 points

    Repeated occurrence of units (%) - deduct 0.3 points

    The sum of percentages is not equal to 1 in a group- deduct 1 point for a group

- 🏆🎉The histogram of confidence scores(measure the extraction quality):
![](https://hexo.kygoho.win/upload/uploads/f35becc9-b6f2-4e1c-b1cd-5d4b4eb89b7c.jpg)

- 🎉The scores obtained by the validation process: 

    The second column measures the quality of the extraction of our model(i.e. confidence scores).

    The third column of scores measures the quality of the ESG report of each company.

| Report                                              | Extraction Quality Score | Report Quality Score |
|-----------------------------------------------------|--------------------------|-----------------------|
| Great Eastern Holdings Ltd_report                  | 0.83                     | 0.87                 |
| Oversea-Chinese Banking Corporation Limited_report | 0.87                     | 0.87                 |
| UOB-Kay Hian Holdings Limited_report              | 0.87                     | 0.20                 |
| ValueMax Group Limited_report                     | 0.85                     | 0.38                 |
| Sing Investments & Finance Limited_report         | 0.86                     | 0.93                 |
| Hong Leong Finance Limited_report                 | 0.84                     | 0.89                 |
| Singapore Exchange Limited_report                 | 0.88                     | 0.51                 |
| IFS Capital Limited_report                        | 0.89                     | 0.29                 |
| Hotung Investment Holdings Limited_report         | 0.87                     | 0.40                 |
| AF Global Limited_report                          | 0.86                     | 0.27                 |
| Pine Capital Group Limited_report                 | 0.87                     | 0.13                 |
| Transcorp Holdings Limited_report                 | 0.97                     | 0.16                 |
| Uni-Asia Group Limited_report                     | 0.78                     | 0.64                 |
| Courage Investment Group Limited_report           | 0.82                     | 0.78                 |
| Pacific Century Regional Developments Limited_report | 0.89                  | 0.24                 |
| Forise International Limited_report               | 0.68                     | 0.71                 |
| DBS Group Holdings Limited_report                 | 0.76                     | 0.62                 |
| GK Goh Holdings Limited_report                    | 0.86                     | 0.64                 |
| British and Malayan Holdings Limited_report       | 0.87                     | 0.13                 |
| Singapura Finance Ltd_report                      | 0.87                     | 0.73                 |
| Maxi-Cash Financial Services Corporation Ltd_report | 0.87                   | 0.29                 |
| Singapore Reinsurance Corporation Limited_report  | 0.85                     | 0.80                 |
| Reenova Investment Holding Limited_report         | 0.82                     | 0.89                 |
| United Overseas Bank Limited_report               | 0.84                     | 0.87                 |
| Sunrise Shares Holdings Ltd_report                | 1.00                     | 0.00                 |
| iFast Corporation Ltd_report                      | 0.87                     | 0.56                 |
| TIH Limited_report                                | 0.83                     | 0.58                 |
| The Trendlines Group Ltd_report                   | 0.87                     | 0.44                 |
| Jasper Investments Limited_report                 | 0.88                     | 0.09                 |
| Ayondo Ltd_report                                 | 0.87                     | 0.09                 |
| MoneyMax Financial Services Ltd_report            | 0.83                     | 0.31                 |
| United Overseas Insurance Limited_report          | 0.83                     | 0.71                 |
| Net Pacific Financial Holdings Limited_report     | 0.86                     | 0.36                 |
| Innopac Holdings Limited_report                   | 0.86                     | 0.09                 |


**Step 9:** "Human-in-the-loop" 👩‍🏫👨‍🏫
- 📉Low-quality ESG reports
![](https://hexo.kygoho.win/upload/uploads/933d2b41-fdb3-4e96-99ab-abcde5e4d65e.jpg)
- ✍️Irregular expression for the metric "B-GOV_ASS_ASR"


## Scored Model 📈 
- ♻️ **Quantitative ESG Assessment:** The scoring model evaluates ESG performance comprehensively across Environmental, Social, and Governance (ESG) dimensions, acting as a “seasoned judge.
- 📝 **Weighted Metrics Analysis:** Uses a structured model where each ESG dimension includes specific metrics with weighted significance—for example, GHG emissions, energy and water usage, and governance structures
- 🔍 **Differentiation of Positive and Negative Metrics:** Metrics are classified as either positive or negative based on their environmental, social, and governance implications. Positive metrics (e.g., diversity, employment, health and safety) contribute positively to the ESG score, where higher values indicate better performance. In contrast, negative metrics (e.g., greenhouse gas emissions, waste, water usage) are scored such that lower values reflect better performance. The classification ensures that each metric is aligned with its impact, allowing the scoring model to accurately represent a company’s ESG performance. By applying appropriate z-score transformations, positive metrics reward high values, while negative metrics penalize them, fostering a balanced assessment across various ESG dimensions.

![](https://hexo.kygoho.win/upload/uploads/f63e5b5e-a2e8-4cee-9173-24fd69e388ef.jpg)

🕵️‍♂️ The weighting of these ESG indicators is based on standards from **MSCI ESG Ratings, SASB (Sustainability Accounting Standards Board), GRI (Global Reporting Initiative)**, and **UN PRI (Principles for Responsible Investment).**

- 🎉 **Benchmarking with Z-Score Standardization:** Applies z-score normalization to compare company performance against industry benchmarks, allowing for fair evaluation across organizations of different scales. Fixed baseline averages use a set benchmark that doesn't change with new data. This approach ensures stability in scoring and allows for consistent comparisons over time. It’s especially useful for long-term performance tracking.

- 📖 **Adaptive to Missing Data:** Missing data is assigned a neutral score of 5 on a 1-10 scale, ensuring that unavailable information neither rewards nor penalizes the final ESG score.

- 💯 **Intuitive Letter Rating System:** Summarizes ESG performance with a letter rating from ‘AAA’ to ‘CCC,’ making it easy to interpret results and identify sustainability leaders and laggards.

- 🏆 **Summary Table of Company Scores:** 
![](https://hexo.kygoho.win/upload/uploads/ddd41892-3ebc-4ffb-a604-ad7636ef10e9.jpg)

    📰 Displays Total ESG Score alongside Environmental (ENV), Social (SOC), Governance (GOV), and Coverage Scores for each company. 

    🚨 Shows detailed metric scores under each dimension (e.g., ENV_GHG, SOC_Training, GOV_Ethics).

    Corresponding Letter Rating (e.g., AA, BBB) indicating ESG performance relative to peers.

## Green Wash Analysis (AI-driven) Greenwashing Guardian🚨
**Detects greenwashing with Gemini-Flash, ensuring ESG integrity.**
**Main Features:**
- Greenwashing Detection: Analyzes reports for greenwashing shenanigans. 
- Customized greenwashing assessment rules: Adjust the prompt to modify our greenwashing rules.
 
**Highlights:**
- Automated Vigilance: Guards against greenwashing with AI insight.   

**Rule of assessment:**
```markdown
Alignment of Goals and Actions: Has the company set clear sustainability goals and provided data to support its progress? Are there phased achievements and specific short-term action plans? If the goals remain aspirational without concrete data, mark as potential greenwashing.
Data Transparency and Credibility: Are the sustainability data in the report specific, quantifiable, and transparent? Has the report been verified by an independent third party? If data are vague or lack third-party verification, mark as potential greenwashing.
Balance of Environmental Impact and Benefits: Does the company selectively disclose positive environmental impacts while downplaying or hiding negative impacts? If the company emphasizes certain green initiatives but omits the overall environmental impact of core operations, mark as potential greenwashing.
Use of Environmental Terminology: Does the company use ambiguous or inaccurate environmental terms, such as “green” or “eco-friendly”? If these terms lack clear definitions or supporting data, mark as potential greenwashing.
Sustainability “Gaps”: Does the report cover the sustainability of the supply chain? Does it consider the entire product lifecycle? If key parts of the supply chain or lifecycle impacts are omitted, mark as potential greenwashing.
Consistency and Transparency of Reporting: When comparing reports across different years, is there evidence of selective disclosure or changes in how negative information is presented? Does the company meet industry standards for transparency, especially in key environmental and social performance metrics? If reporting is inconsistent or falls short of industry standards, mark it as potential greenwashing.
```

## Real-time Information Obtain (AI-driven) Real-time ESG Sleuth📰
**Hunts for real-time ESG info like a digital news hound.**

**Main Features:**
- Real-time Search by AI based on Google: Fetch the latest ESG news with flair. 
- Comprehensive summary: Includes both positive and negative reviews, allowing you to learn more.

**Highlights:**
- Automated News Gathering: Keeps you updated with real-time ESG insights.  
 
**Examples:**
```markdown
ESG Analysis of Net Pacific Financial Holdings Limited
Positive Aspects (Inferences and General Trends):
Governance: As a publicly listed company in Singapore (5QY.SI), Net Pacific is subject to regulatory and reporting standards, indicating a degree of governance transparency. The availability of financial reports suggests some commitment to financial accountability. However, specific governance practices such as board diversity and executive compensation are not detailed.
Environmental: While no specific environmental initiatives are mentioned, Net Pacific's financing activities could potentially support environmentally friendly projects, depending on their investment criteria. The expansion into the golf business could have environmental impacts, but further information on practices like water usage and waste management is needed.
Social: The focus on providing financing to SMEs could have a positive social impact by supporting job creation and economic development. The golf business might promote healthy lifestyles and community engagement, though more operational details are needed.
Negative Aspects (Inferences and General Trends):
Environmental: The absence of information on environmental sustainability measures is notable. Without transparency on carbon footprint and resource consumption, negative inferences may arise. The golf business could have adverse environmental impacts if not managed sustainably.
Social: Lack of information on employee diversity, labor practices, and community engagement is concerning. The financing services might support unsustainable or unethical practices without further detail, complicating a thorough social impact assessment.
Governance: While regulatory compliance is expected, the lack of detailed governance information raises concerns about potential weaknesses in corruption prevention and ethical conduct. Reported financial losses could indicate governance issues needing further exploration.
Overall:
The current information is insufficient for a comprehensive ESG assessment. More data from Net Pacific Financial Holdings Limited's sustainability reports, news articles, and social media are needed for a more accurate evaluation. Greater transparency on ESG practices is essential for a thorough analysis.
```

