# Functional requirements
*Defines what the system should do.*

-  **FR-01:** The system should be able to read code from an external GitHub repository.  
    -  **FR-01.1:** The system should gain access to repositories through the GitHub API. It should support public as well as private repositories.  
    -  **FR-01.2:** The system should be able to select specific branches, tags, and commits for analysis.  
-  **FR-02:** The system should generate a report based on the AI usage of the read GitHub repository.  
    -  **FR-02.1:** The system should recognize what generative AI tool is used by a GitHub repository and identify the usage within a codebase (For example API-calls).  
    -  **FR-02.2:** The system should be able to categorize the type of AI-usage (text generation, image recognition, chatbots, etc.).  
    -  **FR-02.3:** The system should be able to analyze the green aspects of AI-usage.  
    -  **FR-02.4:** The system should be able to advise how to implement better “green AI” usage.  
-  **FR-03:** The system should store generated PDF reports of AI usage.  
    -  **FR-03.1:** The stored reports should be searchable by repository, date, AI-tool.  
-  **FR-04:** The system should be able to reflect the current state of AI usage within a GitHub repository based previous reports of the same repository.  
# Non-functional requirements  
*Defines how the system should perform.*  
-  **NFR-01:** The system should be able to save multiple reports of the same GitHub repositories.  
-  **NFR-02:** The system should be able to analyze multiple GitHub repositories at the same time.  
    -  **NFR-02.1:** The system should be able to analyze 5 repositories at the same time.  
-  **NFR-03:** The system should create a report within 15 minutes.  
    -  **NFR-03.1:** The analysis should take a maximum of 30 minutes for repositories with close to 10.000 files.  
    -  **NFR-03.2:** The system should display progress of the analyses.  
