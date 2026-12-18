# Configurable AI Email Intelligence System

An offline-first, configurable, LLM-powered email intelligence system designed to transform incoming emails into structured, personalised insights while prioritising data privacy and user customisation.

The system uses locally deployed Qwen models to classify email content transmitting private correspondence to internal LLM service. Users can customise classification categories, prompts, and reporting preferences according to their individual needs, completely supported by refined prompt. The architecture is designed to support different user profiles.

> **Project status:** Work in progress - experimentation to refine an iterative evaluation system, improving classification reliability and prompt quality over time.

---

## 1. The Problem

Email inboxes contain diverse correspondence, making it time-consuming to identify and extract information relevant to individual needs. Conventional email organisation tools often rely on fixed categories, predefined rules, and limited customisation, making them less adaptable to users with different priorities and requirements.

Furthermore, cloud-based AI email solutions may require private correspondence to be transmitted to external services for processing, raising concerns about data privacy and control over personal information.

The broader objective is to make AI-driven email intelligence both adaptable to individual needs and privacy-conscious by design.

## 2. Key Features

- **Automated email retrieval:** Fetches emails received within a specified period.
- **Local LLM classification for data privacy:** Uses Qwen to classify emails according to user-defined categories.
- **Personalised email intelligence:** Adapts to individual users through customisable categories, classification prompts, and reporting preferences.
- **Automated reporting:** Delivers structured email summaries directly to the user's preferred email address.
- **Classification error analysis:** Uses NVIDIA Nemotron to assess potential Qwen misclassifications.
- **Prompt optimisation:** Analyses existing classification prompts and recommends refinements based on identified errors.
- **Configurable classification:** Supports different user profiles and email-management requirements through customisable prompts and category definitions.

## 3. System Architecture

The system consists of two interconnected workflows: daily email processing and iterative classification improvement.

### 3.1 Daily Email Processing

The primary workflow automates the process of turning incoming emails into a structured daily report.

```mermaid
flowchart LR
    A["Gmail Inbox"] --> B["Retrieve Emails for Selected Period"]
    B --> C["Preprocess Email Content"]
    C --> D["Local Qwen Classification"]
    D --> E["Categorised Emails"]
    E --> F["Generate Personalised Summary"]
    F --> G["Email Report to User"]
```

**Workflow:**

1. Retrieve emails received within the selected period.
2. Preprocess email content for classification.
3. Pass each email to the locally deployed Qwen model.
4. Assign each email to one of the user-defined categories.
5. Aggregate the classified emails into a structured summary.
6. Generate and deliver the report to the user.

### 3.2 Classification Improvement Workflow

Classification quality is an ongoing development objective. A separate workflow uses NVIDIA Nemotron to analyse potential classification errors and recommend improvements to the Qwen prompt.

```mermaid
flowchart LR
    A["Retrieve Daily Emails"] --> B["Local Qwen Classification"]
    B --> C["Identify Potential Misclassifications"]
    C --> D["NVIDIA Nemotron via OpenRouter "]
    D --> E["Assess Classification Errors"]
    E --> F["Analyse Existing Qwen Prompt"]
    F --> G["Recommend Prompt Refinements"]
    G --> H["Update Prompt"]
    H --> I["Evaluate Revised Classification"]
    I --> B
```

**Workflow:**

1. Retrieve emails and classify them using Qwen by initialising a prompt that defines the required email categorisation.
2. Identify emails that may have been incorrectly classified with manual review or Nemotron.
3. Send relevant classification examples and the existing Qwen prompt to NVIDIA Nemotron through OpenRouter.
4. Ask Nemotron to analyse the existing Qwen prompt and identify ambiguities, weaknesses, or missing distinctions.
5. Review and incorporate suitable prompt recommendations.
6. Repeat the classification process using the revised prompt.

This creates an iterative, feedback-driven prompt optimisation process without requiring model fine-tuning or updating Qwen's model weights.

_Note: Nemotron's assessments are model-generated suggestions. Classification corrections and prompt changes should be validated rather than automatically assumed to be correct._

## 4. Configurable User Profiles

The system is designed to be adaptable to any user profile rather than restricted to job-search emails.

The classification logic is driven by configurable category definitions, prompts, and reporting requirements.

For example:

| User profile          | Potential email categories                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| Job seeker            | Application confirmations, interview invitations, rejections, assessments, job alerts            |
| Business professional | Client correspondence, meetings, invoices, project updates, action required                      |
| Student               | Assignment notifications, examination updates, university announcements, academic correspondence |
| Freelancer            | Client enquiries, project requests, payment confirmations, deadlines                             |

Changing the user profile primarily involves updating the classification categories, prompt instructions, and summary configuration.

The underlying email retrieval, LLM inference, and reporting architecture can remain largely unchanged.

## 7. Iterative Prompt Optimisation and Evaluation.

An important part of this project is investigating how prompt design affects LLM classification performance.

Current development focuses on:

- **Review classification errors**: A desktop reviewer is used to identify emails that Qwen classified incorrectly. This enables human-in-loop classification review.

- **Generate reference labels**: Nemotron labels the emails identified as misclassified. Nemotron is substantially larger than Qwen3-1.7B (30B vs 1.7B total parameters) and is therefore expected, and observed, to classify the same emails more accurately.

- **Evaluate Qwen's classification performance**: The workflow compares Nemotron's proofread labels with Qwen's labels, generates a confusion analysis, calculates performance metrics, and records the results.

- **Refine the Qwen prompt**: Misclassification examples and the existing prompt are sent to Nemotron for analysis. Nemotron identifies error patterns and proposes a revised Qwen classification prompt; proposed changes should be reviewed before replacing the active prompt.

Prompt changes are treated as experiments rather than assumed improvements. The longer-term objective is to establish a reproducible evaluation process for comparing different prompt versions.

## 5. Technology Stack

| Component                    | Technology                                    |
| ---------------------------- | --------------------------------------------- |
| Programming language         | Python                                        |
| Primary classification model | Qwen `Qwen3-1.7B`                             |
| Secondary analysis model     | NVIDIA Nemotron `nemotron-3.5-lightning:free` |
| LLM API integration          | OpenRouter                                    |
| Email integration            | Gmail IMAP (app password)                     |
| Data processing              | Pandas                                        |
| Classification evaluation    | Scikit-learn                                  |
| Reporting                    | HTML email                                    |

_The technology stack may evolve as development progresses._

## 6. Project Structure

```text
email-intelligence/
│
├── prompts.py
│
├── email/
│   ├── fetch_emails.py
│   └── daily_summary_email.py
│
├── classification/
│   ├── qwen_classifier.py
│   └── nemotron_analyser.py
│
├── evaluation/
│   └── performance.py
│
├── main.py
├── .env
├── workflow.ipynb
├── requirements.txt
└── README.md
```

_This is the proposed logical structure; the repository structure may differ during development._

## 8. Privacy Considerations

Privacy is an important design consideration because email content can contain sensitive personal and professional information.

- Primary email classification is performed locally using Qwen.
- The Nemotron analysis workflow uses OpenRouter and therefore involves transmitting selected email content to an external service.
- Further development will explore data minimisation and anonymisation before external analysis.

The system is therefore designed around local-first processing, rather than claiming that the entire workflow is fully offline.

## 9. Developments in Progress

The project is actively being developed. Current areas requiring further work include:

- Improving classification reliability across different email types by improvising the prompt iteratively.
- Log performance metrics to show evolution of the model.
- Measuring whether prompt refinements produce measurable improvements without increasing prompt length.
- Reduce number of OpenROuter API calls by batch processing.
- Improving adaptability across different user profiles.

## 11. Getting Started

Setup instructions, dependencies, Gmail authentication, model configuration, and execution steps will be documented as the implementation stabilises.

---

**The objective:** Transform email management from manually reviewing individual messages into an adaptable, AI-driven intelligence workflow.
