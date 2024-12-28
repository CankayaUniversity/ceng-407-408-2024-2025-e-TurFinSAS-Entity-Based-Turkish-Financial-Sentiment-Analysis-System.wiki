# 1.INTRODUCTION
## 1.1. Purpose
The purpose of the e-TurFinSAS project is to create an entity-based Financial Sentiment Analysis system with Turkish texts from X, TradingView, KAP and Investing related to BIST100. System analyses Turkish content, and classify sentiment as positive, neutral and negative regarding BIST100 companies. The meaning of this project for users are assisting them in making better decisions about their investments, enhancing prediction of financial trends and stock market dynamics. 

The goal of this Software Design Description (SDD) is to provide technical guidance for the development of the project. This document outlines the architectural and design details of the system. The document acts as reference for future development, ensuring alignment with the project’s purpose and requirements, with the respect to information in the document. 

## 1.2. Scope of the Project
This Software Design Description outlines the design and architecture of the "eTurFinSAS: Entity-Based Turkish Financial Sentiment Analysis System." The document provides a detailed description of the system's objectives, functional and nonfunctional requirements, design decisions, and architectural components. It aims to serve as a comprehensive reference for stakeholders, including developers, project managers, and future maintainers, ensuring alignment on the technical aspects of the system. 
The scope of the document includes: 
**●System Overview:** Define the purpose of the system, which is to perform entity-based sentiment analysis on Turkish financial texts, particularly social media data, to classify sentiment as positive, negative, or neutral. 
**●Functional Requirements:** Details the expected behavior of the system, including the collection, processing, and analysis of social media data for sentiment classification. 
**●Design Considerations:** Discusses challenges such as the morphological complexity of Turkish, data preprocessing, and model training for the financial domain. 
**●Design Approach:** Describe the high-level architecture of the system, including backend data collection, natural language processing (NLP) pipelines, and model integration for sentiment analysis. Focus on modularity and scalability to ensure adaptability to future requirements. 
**●System Architecture:** Describes the software components, their interactions, and how they integrate to meet project goals. 
**●Technical Constraints:** Identifies limitations such as dataset availability, processing power, and real-time analysis requirements. 
**●Evaluation Metrics:** Defines the success criteria, including accuracy, precision, recall, and F1 score for sentiment analysis models. 
**●Risk Assessment:** Addresses potential risks and mitigation strategies related to data privacy, ethical considerations, and model performance. 
This document provides a foundation for developing a robust and efficient 
system that meets the technical and functional requirements of the project. It serves as a reference for the development team and ensures alignment across all phases of the project lifecycle. 
## 1.3. Glossary
| Term              | Definition|
|-------------------|-----------------------------------------------------------------------------|
| Accuracy | Measure of the frequency of accurate sentiment analysis predictions  |
| Activity Diagram | Graphical representation of workflows and processes within the system |
| Admin Page | An interface for the system that lets administrators change configurations, data, and method |
| API | Set of protocols for interacting with software applications or data sources |
| BIST100 | The top 100 companies listed on Borsa Istanbul, a major Turkish stock market index |
| Class Diagram | A diagram illustrating the structure and relationships of classes in the system architecture |
| Comparison Feature | Function that enables users to compare stock performance of different companies |
| Dataset | Structured collection of the data used for training and testing sentiment analysis models |
| e-TurFinSAS | Entity-Based Turkish Financial Sentiment Analysis System designed for BIST100 companies |
| Entity-Based Sentiment Analysis | Analysing sentiment specific to entities such as companies or stocks within financial contexts |
| F1 Score | The harmonic mean of precision and recall, used as an evaluation metric for sentiment analysis |
| Firebase | A backend-as-a-service platform used for database and application management |
| Investing | Financial website that provides market data, used as a data source in this project |
| KAP | Public Disclosure Platform (Kamuyu Aydınlatma Platformu), a source for Turkish financial data |
| Main Page | The central interface for users to access system functionalities like analysis and comparisons |
| NLP | The field of AI focused on the interaction between computers and human language |
| Precision | A metric to evaluate the relevance of positive sentiment predictions made by the system |
| Preprocessing | Steps taken to clean and prepare raw data for analysis, such as tokenization or normalization |
| Recall | A metric to assess the system's ability to identify all relevant sentiment instances |
| SDD | Software Design Document |
| Sentiment Analysis | Process to determine the emotional tone (positive, negative, or neutral) within text data | 
| TensorFlow | Open-source machine learning framework used for model development in this project |
| TradingView | Platform that provides stock market analysis and data, utilized in this project |
| X | Social media platform used as a data source for gathering public sentiment about companies |




                                           





