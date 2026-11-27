LinkedIn Automation using n8n



An automation project built with \*\*n8n\*\* to streamline LinkedIn-related tasks through visual workflow automation.



Overview



This project demonstrates how n8n can be used to design and manage automated workflows for LinkedIn-related activities.



The workflow is exported in JSON format, making it easy to import, review, configure, and reuse in an n8n instance.



Project Objectives



\- Explore workflow automation using n8n.

\- Reduce repetitive manual tasks.

\- Connect workflow components through automation logic.

\- Gain practical experience with automation tools and integrations.



Tech Stack



\- Automation Platform: n8n

\- Workflow Format: JSON

\- Version Control: Git

\- Repository Hosting: GitHub



Project Structure



```text

n8n-linkedin-automation/

│

├── workflows/

│   └── LinkedIn automation.json

│

├── .gitignore

└── README.md

```



Getting Started



1\. Set up an n8n instance.

2\. Clone or download this repository.

3\. Open your n8n workspace.

4\. Import `LinkedIn automation.json`.

5\. Configure the required integrations and credentials.

6\. Review the workflow nodes and settings.

7\. Test the workflow before activating it.



Security \& Responsible Usage



\- Store credentials securely in n8n.

\- Never expose API keys, passwords, or access tokens.

\- Follow LinkedIn's applicable terms and automation policies.

\- Avoid spam, unauthorized scraping, and unsolicited bulk messaging.

\- Test using appropriate accounts and data.



Skills Demonstrated



\- n8n workflow automation

\- Automation logic and workflow design

\- Integration configuration

\- JSON workflow management

\- Git and GitHub version control



Author



Deepthi S



GitHub: \[Deeeps02](https://github.com/Deeeps02)



\---



\*Developed as a practical workflow automation project.\*

Workflow Screenshot

![LinkedIn Automation Workflow](screenshots/linkedin-automation.png)


System Architecture

```mermaid
flowchart TD
    A["Schedule Trigger<br/>8 AM, 1 PM, 8 PM"]

    A --> B["Google Sheets - Path 1"]
    A --> C["Google Sheets - Path 2"]

    B --> D["Check Pending Status"]
    D --> E["Loop Over Items"]
    E --> F{"Image URL Exists?"}

    F -->|Yes| G["Download Image"]
    F -->|No| H["AI Agent - Text Content"]

    G --> I["AI Agent - Image Content"]
    I --> J["Gemini + Structured Output"]
    J --> K["Merge Content and Image"]
    K --> L["Prepare Publishing Assets"]

    L --> M["LinkedIn Personal Post"]
    L --> N["LinkedIn Organisation Post"]

    H --> O["Generate Text Content"]
    O --> P["LinkedIn Personal / Organisation Text Posts"]

    M --> Q["Update Google Sheets"]
    N --> Q
    P --> Q

    C --> R["Check Pending Status"]
    R --> S["Loop Over Items"]
    S --> T["Download Image"]
    T --> U["AI Agent - Content Generation"]

    U --> V["Gemini + Structured Output"]
    V --> W["Prepare Image and Content"]
    W --> X["LinkedIn Publishing"]
    X --> Y["Update Google Sheets"]

    Q --> Z["Gmail Notification"]
    Y --> AA["Gmail Notification"]
```


