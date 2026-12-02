# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

# AIM
To evaluate and compare the effectiveness of prompting techniques (Basic Prompt,Role Prompt,Context Prompt,Constraint Prompt,Output Format Prompt) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

# SCENARIO:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a technical article on "Internet of Things (IoT)" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

# ALGORITHM:

- Start.
- Select a technical research article related to the Internet of Things (IoT).
- Read and understand the article to identify its main concepts, objectives, working principles, applications, advantages, and challenges.
- Select multiple AI platforms for summarization, such as ChatGPT, Google Gemini, and Microsoft Copilot.
- Select the following prompting techniques:
  - Basic Prompt
  - Role Prompt
  - Context Prompt
  - Constraint Prompt
  - Output Format Prompt
- Prepare suitable prompts for each prompting technique to summarize the selected IoT article.
- Submit the same IoT article to each AI platform using the prepared prompts.
- Generate summaries using each AI platform and prompting technique combination.
- Collect and store all generated summaries for further evaluation.
- Record the time taken by each AI platform to generate the summary.
- Evaluate the generated summaries based on the following criteria:
  - Accuracy
  - Coherence
  - Simplicity
  - Speed
  - User Experience
- Assign a score from 1 to 5 for each evaluation criterion, where 1 represents poor performance and 5 represents excellent performance.
- Calculate the overall performance score for each AI platform and prompting technique combination.
- Compare the evaluation scores of all generated summaries to identify the strengths and weaknesses of each AI platform and prompting technique.
- Identify the AI platform and prompting technique that provide the highest overall performance.
- Select the best-performing combination for summarizing IoT research articles for undergraduate students.
- Display the final summary, evaluation scores, comparison results, and the selected best-performing AI platform and prompting technique.
- Stop.

# AI USED:

- Gemini
- ClaudeAI
  
# PROMPTING TECHNIQUES:

### **Basic Prompt**

- A Basic Prompt is a simple instruction or question given to an AI.
- It tells the AI what task needs to be performed.
- It does not include detailed background information or specific rules.
- It is used for simple and direct tasks.
- Example: "Explain the concept of Artificial Intelligence."

### **Role Prompt**

- A Role Prompt assigns a specific role or identity to the AI.
- It instructs the AI to respond as a teacher, doctor, engineer, or expert.
- The assigned role influences the style and perspective of the response.
- It helps generate answers suitable for a particular audience.
- Example: "Act as a computer science teacher and explain AI."

### **Context Prompt**

- A Context Prompt provides background information about the task.
- It helps the AI understand the situation and purpose of the request.
- It includes relevant details, facts, or conditions.
- Providing context helps the AI generate more accurate and meaningful responses.
- Example: "I am a first-year engineering student. Explain AI basics."

### **Constraint Prompt**

- A Constraint Prompt specifies rules or limitations for the AI to follow.
- It controls the length, language, tone, or content of the response.
- It helps prevent unnecessary or irrelevant information.
- Constraints ensure that the answer meets the user's requirements.
- Example: "Explain AI in simple English within 100 words."

### **Output Format Prompt**

- An Output Format Prompt specifies how the AI should present its response.
- It defines the structure and organization of the answer.
- The output can be in bullet points, tables, paragraphs, or numbered lists.
- It makes the response easier to read and understand.
- Example: "Explain AI in five bullet points."

# ARTICLE:

# Internet of Things (IoT)

## Introduction

The Internet of Things (IoT) is one of the important technologies in the modern digital world. It refers to a network of physical devices connected to the internet that can collect, share, and exchange data. These devices use sensors, software, and communication technologies to perform tasks automatically.

IoT makes everyday objects smarter by allowing them to communicate with each other without requiring continuous human involvement. It is widely used in homes, industries, healthcare, agriculture, transportation, and many other fields.

## What is the Internet of Things?

The Internet of Things (IoT) is a system of interconnected physical devices that communicate through the internet and exchange data to perform specific tasks.

Examples of IoT devices include:

- Smart watches that monitor physical activity.
- Smart refrigerators that monitor food storage.
- Smart lights that can be controlled using mobile phones.
- Sensors that monitor temperature and humidity in industries.

## Working Principle of IoT

The working principle of IoT involves the following steps:

- **Data Collection:** Sensors collect information such as temperature, humidity, pressure, or movement from the surrounding environment.
- **Data Transmission:** The collected data is sent through communication technologies such as Wi-Fi, Bluetooth, Zigbee, or cellular networks.
- **Data Processing:** The data is processed using cloud platforms, edge devices, or computers to identify useful information.
- **Action and Monitoring:** Based on the processed data, the system performs an action or sends information to the user through a mobile application or computer.

For example, a smart irrigation system detects low soil moisture and automatically switches on the water pump.

## Components of IoT

The major components of an IoT system are:

- **Sensors and Devices:** Collect data from the environment.
- **Connectivity:** Transfers data between devices and networks.
- **Data Processing:** Analyzes the collected information.
- **User Interface:** Allows users to monitor and control IoT devices through mobile phones or computers.

## Applications of IoT

IoT is used in many areas of daily life and industry.

- **Smart Homes:** Controls lights, fans, air conditioners, and security systems automatically.
- **Healthcare:** Monitors patients' heart rate, temperature, and other health-related measurements.
- **Agriculture:** Helps farmers monitor soil moisture, weather conditions, and crop growth.
- **Industrial Automation:** Monitors machines, detects faults, and improves production efficiency.
- **Transportation:** Supports vehicle tracking, traffic monitoring, and smart parking systems.

## Advantages of IoT

- Automates daily activities and reduces human effort.
- Provides real-time monitoring and information.
- Improves efficiency and productivity.
- Helps reduce energy consumption and operating costs.
- Supports better decision-making through data analysis.

## Challenges of IoT

Although IoT provides many benefits, it also faces several challenges.

- **Security:** Connected devices may be vulnerable to cyberattacks.
- **Privacy:** Personal and sensitive information may be collected.
- **Connectivity:** IoT devices require reliable network connections.
- **Compatibility:** Devices from different manufacturers may not work together easily.
- **Cost:** Installing and maintaining large IoT systems can be expensive.

## Future of IoT

The future of IoT is closely connected with technologies such as Artificial Intelligence (AI), 5G, cloud computing, and edge computing. These technologies will make IoT systems faster, smarter, and more reliable.

In the future, IoT may support fully automated factories, intelligent transportation systems, smart cities, advanced healthcare monitoring, and energy-efficient buildings.

## Conclusion

The Internet of Things is an important technology that connects physical devices to the internet and enables them to collect and exchange data. It improves automation, efficiency, and convenience in various fields. Although challenges such as security, privacy, and connectivity remain, IoT has the potential to transform everyday life and create a smarter and more connected world.

# BASIC PROMPT:
## Prompt
```
[Article]

Summarize the provided article on the Internet of Things (IoT), covering its definition, working principle, components,
applications, advantages, challenges, and future outlook.
```

## Gemini Output
**Definition**
The Internet of Things (IoT) is a network of internet-connected physical devices—such as smart watches, refrigerators, lights, and industrial sensors—that use sensors, software, and communication technologies to automatically collect, share, and exchange data with minimal human involvement.

**Working Principle**
IoT systems operate in four sequential steps:

1. **Data Collection:** Sensors gather environmental data such as temperature, humidity, pressure, or movement.
2. **Data Transmission:** The data is sent over networks like Wi-Fi, Bluetooth, Zigbee, or cellular connections.
3. **Data Processing:** Cloud platforms, edge devices, or computers analyze the data to extract useful insights.
4. **Action and Monitoring:** The system performs an automated task (e.g., turning on an irrigation pump when soil moisture drops) or alerts the user via a mobile app or computer.

**Core Components**

* **Sensors and Devices:** Capture data from the surrounding environment.
* **Connectivity:** Transfers data between devices and networks.
* **Data Processing:** Analyzes the collected information.
* **User Interface:** Lets users monitor and control devices through phones or computers.

**Applications**

* **Smart Homes:** Automated control of lights, fans, air conditioners, and security systems.
* **Healthcare:** Real-time monitoring of patient vitals like heart rate and temperature.
* **Agriculture:** Tracking soil moisture, weather conditions, and crop growth.
* **Industrial Automation:** Monitoring machinery, detecting faults, and improving production efficiency.
* **Transportation:** Supporting vehicle tracking, traffic monitoring, and smart parking.

**Advantages**

* Automates daily tasks and reduces manual effort.
* Delivers real-time monitoring and insights.
* Improves overall efficiency, productivity, and data-driven decision-making.
* Lowers energy consumption and operating costs.

**Challenges**

* **Security & Privacy:** Devices are vulnerable to cyberattacks and may collect sensitive personal data.
* **Connectivity & Compatibility:** Systems rely on stable networks and often struggle to integrate across different manufacturers.
* **Cost:** Large-scale deployment and maintenance can be expensive.

**Future Outlook**
Integration with Artificial Intelligence (AI), 5G, cloud computing, and edge computing will make IoT systems faster, smarter, and more reliable. These advancements are expected to drive fully automated factories, intelligent transportation, smart cities, advanced healthcare monitoring, and energy-efficient buildings.

## Claude Output
**Summary: Internet of Things (IoT)**

**Definition:** IoT is a network of physical devices connected to the internet that use sensors, software, and communication technologies to collect, share, and exchange data. This lets everyday objects, such as smart watches, refrigerators, and lights, work together automatically with little human involvement.

**Working principle:** An IoT system works in four steps:
1. **Data collection:** Sensors gather information like temperature, humidity, pressure, or movement.
2. **Data transmission:** The data is sent over Wi-Fi, Bluetooth, Zigbee, or cellular networks.
3. **Data processing:** Cloud platforms, edge devices, or computers analyze it.
4. **Action and monitoring:** The system acts on the result or notifies the user through an app. For example, a smart irrigation system switches on a pump when soil moisture is low.

**Components:**
- Sensors and devices that collect data
- Connectivity that moves data between devices and networks
- Data processing that analyzes the information
- A user interface (mobile app or computer) for monitoring and control

**Applications:**
- **Smart homes:** automated lights, fans, air conditioners, and security
- **Healthcare:** monitoring heart rate, temperature, and other measurements
- **Agriculture:** tracking soil moisture, weather, and crop growth
- **Industry:** fault detection and better production efficiency
- **Transportation:** vehicle tracking, traffic monitoring, and smart parking

**Advantages:** IoT automates routine tasks, gives real-time information, improves efficiency and productivity, reduces energy use and costs, and supports better decisions through data analysis.

**Challenges:** The main issues are security (vulnerability to cyberattacks), privacy (collection of sensitive data), connectivity (dependence on reliable networks), compatibility between manufacturers, and the high cost of installing and maintaining large systems.

**Future outlook:** IoT is expected to grow alongside AI, 5G, cloud computing, and edge computing, making systems faster, smarter, and more reliable. Possible developments include fully automated factories, intelligent transport systems, smart cities, advanced healthcare monitoring, and energy-efficient buildings.

**Conclusion:** IoT connects physical devices to the internet to improve automation, efficiency, and convenience across many fields. Despite its challenges, it has the potential to make everyday life smarter and more connected.

I can also save this summary as a Markdown file if you'd like.

# ROLE PROMPT:
## Prompt
```
[Article]

Act as a senior technology analyst. Summarize the provided Internet of Things (IoT) article with a focus on how the four
core components operate together, the primary industry applications, key operational advantages, major security and cost
challenges, and the impact of AI and 5G on its future.
```

## Gemini Output
The Internet of Things (IoT) is a foundational technology architecture that connects physical devices to the internet, enabling them to collect, exchange, and act on data autonomously with minimal human intervention.

**System Architecture and Component Integration**

IoT ecosystems function as a continuous four-stage operational loop driven by four interdependent components:

1. **Sensors and Devices (Data Collection):** Physical hardware—such as industrial sensors, wearables, or smart appliances—captures environmental metrics like temperature, humidity, pressure, or movement.
2. **Connectivity (Data Transmission):** Communication protocols including Wi-Fi, Bluetooth, Zigbee, and cellular networks transmit raw data from the field to processing environments.
3. **Data Processing (Analysis):** Cloud platforms, edge devices, or local computers ingest and analyze the transmitted data to extract actionable insights.
4. **User Interface (Action and Monitoring):** Processed insights trigger automated physical responses (e.g., an irrigation system activating a water pump upon detecting low soil moisture) or surface alerts and controls to users via mobile applications and computers.

**Primary Industry Applications**

* **Industrial Automation:** Monitors machinery, detects operational faults early, and optimizes production efficiency.
* **Healthcare:** Tracks patient vitals—such as heart rate and body temperature—to support continuous medical monitoring.
* **Agriculture:** Measures soil moisture, weather patterns, and crop growth to automate and refine farming operations.
* **Transportation:** Powers vehicle tracking, real-time traffic monitoring, and smart parking infrastructure.
* **Smart Homes:** Automates residential lighting, climate control (fans, HVAC), and security systems.

**Key Operational Advantages**

* **Automation and Efficiency:** Automates routine tasks, reducing manual labor while boosting overall productivity.
* **Cost and Energy Reduction:** Optimizes resource usage to lower energy consumption and ongoing operating expenses.
* **Real-Time Intelligence:** Delivers continuous operational visibility, enabling faster, data-backed decision-making.

**Major Security, Cost, and Operational Challenges**

* **Security and Privacy:** Expanding networks of connected devices increase the attack surface for cyberthreats, while continuous data harvesting raises significant privacy concerns around sensitive personal information.
* **Capital and Maintenance Costs:** Deploying, scaling, and maintaining large-scale IoT infrastructure requires substantial financial investment.
* **Connectivity and Compatibility:** Systems rely heavily on uninterrupted network access, and a lack of standardization often creates interoperability friction between devices from different manufacturers.

**Strategic Outlook: The Impact of AI and 5G**

The next phase of IoT evolution is anchored by its convergence with Artificial Intelligence (AI), 5G, cloud computing, and edge computing. Integrating these technologies will significantly increase the speed, intelligence, and reliability of connected systems. Over time, this foundation will enable complex, large-scale deployments including fully automated factories, intelligent transportation networks, smart cities, advanced healthcare monitoring, and energy-efficient buildings.

## Claude Output
**Analyst Summary: The Internet of Things (IoT)**

**Overview**

The article describes IoT as a network of physical devices that use sensors, software, and communication technologies to collect, share, and act on data with minimal human involvement. Its value comes from how four core components work as a single chain.

**How the Four Core Components Operate Together**

| Stage | Component | Role in the chain |
|---|---|---|
| 1 | **Sensors and devices** | Capture real-world conditions such as temperature, humidity, pressure, or movement |
| 2 | **Connectivity** | Carries that data over Wi-Fi, Bluetooth, Zigbee, or cellular networks |
| 3 | **Data processing** | Cloud platforms, edge devices, or computers analyze the data and extract useful information |
| 4 | **User interface** | Lets people monitor results and control devices through a phone or computer |

The components form a closed loop. Sensors feed connectivity, connectivity feeds processing, and processing produces either an automatic action or a notification to the user through the interface. The article's example is a smart irrigation system: a sensor detects low soil moisture, the reading is transmitted and analyzed, and the pump switches on automatically. A weakness in any one stage, such as unreliable connectivity, degrades the whole system.

**Primary Industry Applications**

- **Smart homes:** automated lighting, fans, air conditioning, and security
- **Healthcare:** continuous monitoring of heart rate, temperature, and other health measurements
- **Agriculture:** tracking of soil moisture, weather, and crop growth
- **Industrial automation:** machine monitoring, fault detection, and higher production efficiency
- **Transportation:** vehicle tracking, traffic monitoring, and smart parking

Industrial automation and healthcare are where the operational impact is most measurable, since faults and health changes can be detected as they happen.

**Key Operational Advantages**

- **Automation:** routine tasks run without manual effort
- **Real-time visibility:** current information on conditions and equipment
- **Efficiency and productivity:** better output from the same resources
- **Lower energy use and operating costs**
- **Better decisions:** data analysis replaces guesswork

**Major Security and Cost Challenges**

- **Security:** Connected devices can be vulnerable to cyberattacks. Because every device is a potential entry point, the risk grows with the size of the deployment.
- **Privacy:** Systems may collect personal and sensitive information, which adds to the security exposure.
- **Cost:** Installing and maintaining large IoT systems can be expensive, which can slow adoption, especially at scale.

The article also lists connectivity dependence and cross-vendor compatibility as challenges, but security and cost are the most significant barriers to wide deployment.

**Impact of AI and 5G on the Future**

The article ties IoT's future to AI, 5G, cloud computing, and edge computing, which together should make systems **faster, smarter, and more reliable**.

- **AI** adds intelligence to the processing stage, allowing systems to move from simple monitoring toward analysis-driven decisions.
- **5G** strengthens the connectivity stage with faster and more dependable networks.
- **Cloud and edge computing** support processing at scale and closer to the device.

The article expects this to enable fully automated factories, intelligent transport systems, smart cities, advanced healthcare monitoring, and energy-efficient buildings.

**Bottom Line**

IoT delivers value when sensing, connectivity, processing, and user control work together. Its operational gains in automation, efficiency, and cost reduction are clear, but security and cost remain the main obstacles. AI and 5G are the technologies most likely to extend its reach and reliability.

# CONTEXT PROMPT:
## Prompt
```
[Article]

I am preparing a quick study guide for first-year computer science students who are learning about connected devices for the
first time. Using the provided Internet of Things (IoT) article, summarize the concept, how IoT systems work, their main
components, real-world uses, pros and cons, and future trends so students can review the entire topic in under two minutes.
```

## Gemini Output
**What is IoT?**
The Internet of Things (IoT) is a network of physical devices connected to the internet that use sensors, software, and communication tech to collect, share, and act on data automatically—with minimal human involvement.

* **Examples:** Smartwatches (activity tracking), smart refrigerators (food monitoring), mobile-controlled lights, and industrial temperature/humidity sensors.

**How IoT Systems Work**

1. **Data Collection:** Sensors measure environmental data like temperature, humidity, pressure, or movement.
2. **Data Transmission:** Devices send that data over Wi-Fi, Bluetooth, Zigbee, or cellular networks.
3. **Data Processing:** Cloud platforms, edge devices, or computers analyze the data to find useful information.
4. **Action and Monitoring:** The system triggers an automatic response (like switching on a water pump when soil is dry) or sends updates to a user's phone or computer.

**Main Components**

* **Sensors and Devices:** Capture raw data from the physical environment.
* **Connectivity:** Transfers data between devices and networks.
* **Data Processing:** Analyzes the collected information.
* **User Interface:** Apps or computer dashboards that let humans monitor and control the system.

**Real-World Uses**

* **Smart Homes:** Automated lighting, fans, air conditioning, and security.
* **Healthcare:** Continuous tracking of heart rate, temperature, and other vitals.
* **Agriculture:** Monitoring soil moisture, weather conditions, and crop growth.
* **Industrial Automation:** Tracking machinery, detecting faults, and boosting production efficiency.
* **Transportation:** Vehicle tracking, traffic monitoring, and smart parking.

**Pros and Cons**

* **Advantages:** Automates daily tasks to save human effort, delivers real-time monitoring, boosts efficiency and productivity, cuts energy and operating costs, and improves decision-making through data analysis.
* **Challenges:** **Security** (vulnerability to cyberattacks), **Privacy** (collection of sensitive personal data), **Connectivity** (dependence on reliable networks), **Compatibility** (devices from different brands struggling to work together), and **Cost** (high setup and maintenance expenses for large systems).

**Future Trends**
Pairing IoT with **Artificial Intelligence (AI), 5G, cloud computing, and edge computing** will make connected systems faster, smarter, and more reliable. This will pave the way for fully automated factories, intelligent transportation, smart cities, advanced healthcare monitoring, and energy-efficient buildings.

## Claude Output
**Quick Study Guide: Internet of Things (IoT)**

**Concept**

IoT is a network of physical devices connected to the internet that use sensors, software, and communication technologies to collect and share data and perform tasks automatically, with little human involvement. Examples include smart watches, smart lights, and smart refrigerators.

**How IoT Systems Work**

1. **Collect:** Sensors gather data such as temperature, humidity, pressure, or movement.
2. **Transmit:** The data travels over Wi-Fi, Bluetooth, Zigbee, or cellular networks.
3. **Process:** Cloud platforms, edge devices, or computers analyze it.
4. **Act and monitor:** The system takes an action or alerts the user through an app.

*Example:* A smart irrigation system detects dry soil and switches on the water pump automatically.

**Main Components**

- **Sensors and devices:** collect data from the environment
- **Connectivity:** moves data between devices and networks
- **Data processing:** analyzes the information
- **User interface:** lets people monitor and control devices from a phone or computer

**Real-World Uses**

- **Smart homes:** automatic lights, fans, air conditioners, and security
- **Healthcare:** monitoring heart rate and temperature
- **Agriculture:** tracking soil moisture, weather, and crop growth
- **Industry:** detecting machine faults and boosting efficiency
- **Transportation:** vehicle tracking, traffic monitoring, and smart parking

**Pros**

- Automates daily tasks
- Gives real-time information
- Improves efficiency and productivity
- Reduces energy use and costs
- Supports better decisions through data

**Cons**

- **Security:** devices can be hacked
- **Privacy:** sensitive data may be collected
- **Connectivity:** needs reliable networks
- **Compatibility:** different brands may not work together
- **Cost:** large systems are expensive to install and maintain

**Future Trends**

IoT will grow alongside **AI, 5G, cloud computing, and edge computing**, making systems faster, smarter, and more reliable. Expect fully automated factories, intelligent transport, smart cities, advanced health monitoring, and energy-efficient buildings.

**Remember in One Line**

IoT = devices that **sense, send, analyze, and act**, which saves time and effort but needs strong security and reliable networks.

# CONSTRAINT PROMPT:
## Prompt
```
[Article]

Summarize the provided Internet of Things (IoT) article in under 150 words. Use simple, non-technical language, avoid
repeating examples, and ensure you mention at least two applications, two advantages, two challenges, and two future
technologies from the text.
```

## Gemini Output
The Internet of Things (IoT) is a network of everyday physical devices connected to the internet. Using built-in sensors and software, these objects collect, share, and process information to perform tasks automatically with little human help.

IoT is widely used in areas like smart homes, healthcare, and agriculture. Its main benefits include automating daily tasks to save human effort, providing real-time updates, and lowering energy costs. However, the technology also faces hurdles, such as security risks from cyberattacks, privacy concerns over personal data, and high setup costs.

Looking ahead, pairing IoT with future technologies like Artificial Intelligence (AI) and 5G will make these systems faster, smarter, and more reliable, paving the way for a more connected and efficient world.

## Claude Output
The Internet of Things (IoT) is a network of everyday objects connected to the internet. They use sensors to collect information, share it, and often act on it without people having to step in.

Devices gather data, send it over networks like Wi-Fi, analyze it, and then take action or alert the user through an app.

IoT is used in smart homes, healthcare, farming, factories, and transport. Its advantages include saving time and effort, giving real-time information, and cutting energy use and costs.

However, there are challenges. Connected devices can be hacked, and personal data may be exposed. Devices from different brands may not work together, and large systems can be costly.

In the future, IoT will work with AI and 5G, plus cloud and edge computing, making it faster, smarter, and more reliable.

# OUTPUT FORMAT PROMPT:
## Prompt
```
[Article]

Summarize the provided Internet of Things (IoT) article using the exact format below:
Definition: 1 sentence.
How It Works: A 4-step numbered list.
Components & Applications: 2 short bullet lists.
Advantages vs. Challenges: A 2-column Markdown table.
Future of IoT: 2 sentences.
```

## Gemini Output
**Definition:** The Internet of Things (IoT) is a network of interconnected physical devices that use sensors, software, and communication technologies to collect, exchange, and act on data over the internet with minimal human involvement.

**How It Works:**

1. **Data Collection:** Sensors gather environmental data such as temperature, humidity, pressure, or movement.
2. **Data Transmission:** The collected data is sent over networks like Wi-Fi, Bluetooth, Zigbee, or cellular connections.
3. **Data Processing:** Cloud platforms, edge devices, or computers analyze the data to extract useful information.
4. **Action and Monitoring:** The system automatically performs an action or notifies the user through a mobile app or computer.

**Components & Applications:**

*Components:*

* Sensors and Devices
* Connectivity
* Data Processing
* User Interface

*Applications:*

* Smart Homes
* Healthcare
* Agriculture
* Industrial Automation
* Transportation

**Advantages vs. Challenges:**

| Advantages | Challenges |
| --- | --- |
| Automates daily tasks and reduces human effort | **Security:** Vulnerability to cyberattacks |
| Provides real-time monitoring and data | **Privacy:** Collection of sensitive personal information |
| Improves efficiency and productivity | **Connectivity:** Dependence on reliable networks |
| Reduces energy consumption and operating costs | **Compatibility:** Issues integrating devices from different brands |
| Supports better data-driven decision-making | **Cost:** High installation and maintenance expenses for large systems |

**Future of IoT:** The future of IoT will integrate closely with Artificial Intelligence (AI), 5G, cloud computing, and edge computing to create faster, smarter, and more reliable systems. These advancements will power fully automated factories, intelligent transportation, smart cities, advanced healthcare monitoring, and energy-efficient buildings.

## Claude Output
**Definition:** The Internet of Things (IoT) is a network of physical devices connected to the internet that use sensors, software, and communication technologies to collect, share, and act on data automatically.

**How It Works:**
1. **Data Collection:** Sensors gather information such as temperature, humidity, pressure, or movement.
2. **Data Transmission:** The data is sent over Wi-Fi, Bluetooth, Zigbee, or cellular networks.
3. **Data Processing:** Cloud platforms, edge devices, or computers analyze the data.
4. **Action and Monitoring:** The system performs an action or notifies the user through an app or computer.

**Components & Applications:**

**Components**
- Sensors and devices
- Connectivity
- Data processing
- User interface

**Applications**
- Smart homes, healthcare, and agriculture
- Industrial automation and transportation

**Advantages vs. Challenges:**

| Advantages | Challenges |
|---|---|
| Automates daily activities | Security risks from cyberattacks |
| Real-time monitoring | Privacy of sensitive data |
| Better efficiency and productivity | Need for reliable connectivity |
| Lower energy use and costs | Compatibility between manufacturers |
| Data-driven decisions | High installation and maintenance cost |

**Future of IoT:** IoT will grow alongside AI, 5G, cloud computing, and edge computing, making systems faster, smarter, and more reliable. This could enable automated factories, intelligent transportation, smart cities, advanced healthcare monitoring, and energy-efficient buildings.

# EVALUATION OF GEMINI VS. CLAUDE ON THE IOT SUMMARIES

**Scoring notes:** Each criterion is scored 1-5. Speed was not timed, so it was estimated from output length and reading effort. All scores are subjective judgments.

## 1. Evaluation Scores

| Combination | Accuracy | Coherence | Simplicity | Speed | User Experience | Total /25 |
|---|---|---|---|---|---|---|
| Gemini + Basic | 5 | 4 | 4 | 4 | 4 | 21 |
| Claude + Basic | 5 | 5 | 4 | 4 | 5 | 23 |
| Gemini + Role | 4 | 5 | 2 | 3 | 3 | 17 |
| Claude + Role | 4 | 5 | 3 | 2 | 4 | 18 |
| Gemini + Context | 5 | 5 | 4 | 4 | 4 | 22 |
| Claude + Context | 5 | 5 | 5 | 4 | 5 | 24 |
| Gemini + Constraint | 5 | 5 | 4 | 5 | 4 | 23 |
| Claude + Constraint | 5 | 4 | 4 | 5 | 5 | 23 |
| Gemini + Output Format | 5 | 5 | 4 | 4 | 4 | 22 |
| Claude + Output Format | 5 | 5 | 5 | 5 | 4 | 24 |

**Constraint check:** Both Constraint outputs are under 150 words (Gemini about 117, Claude about 135). Both include at least two applications, advantages, challenges and future technologies, and both use plain language.

## 2. Aggregate Results

| | Gemini | Claude |
|---|---|---|
| Total (5 prompts, max 125) | 105 | 112 |
| Average per prompt (/25) | 21.0 | 22.4 |
| Overall percentage | 84.0% | 89.6% |

| Technique | Gemini | Claude | Average |
|---|---|---|---|
| Basic | 21 | 23 | 22.0 |
| Role | 17 | 18 | 17.5 |
| Context | 22 | 24 | 23.0 |
| Constraint | 23 | 23 | 23.0 |
| Output Format | 22 | 24 | 23.0 |

## 3. Strengths and Weaknesses

### Gemini

- **Strengths:** It is accurate and well organized, with complete lists and tables. In the Constraint prompt it gave the smoothest output, three flowing paragraphs with no repetition.
- **Weaknesses:** It adds jargon the article doesn't contain, such as "attack surface," "interoperability friction," and "autonomously." The Basic summary leaves out the conclusion, and the Role output is the least beginner-friendly. Its Constraint summary skips how IoT works.

### Claude

- **Strengths:** It uses plain, concise wording and adds a recap or conclusion that suits quick review. It follows formats closely, and its Constraint summary covers the most ground in a short space, including how IoT works.
- **Weaknesses:** The Role output is the longest and slowest to read, and it adds inferences the article doesn't make, such as "most measurable impact." In the Constraint output, the second paragraph repeats the first, and it uses "edge computing" without explanation. In the Format output, grouping applications into two bullets loses detail.

### By Technique

- **Role (weakest, 17.5):** It pushes both models toward analytical language and unsupported claims, which suits professionals rather than first-year students.
- **Basic (22.0):** It is faithful to the article but doesn't target the audience.
- **Constraint (23.0):** It gave the shortest, fastest-to-read summaries and was easy to check against the rules. It is less useful as study material because it drops detail like components and the step-by-step process.
- **Output Format (23.0):** It gave the most structured and concise output, but it is rigid and explains little.
- **Context (23.0, strongest for the target audience):** Naming the audience and the two-minute goal produced the simplest and most useful output.

## 4. Best-Performing Combination

**Claude + Context Prompt** and **Claude + Output Format Prompt** tie at **24/25 (96%)**. Context ranks first because it includes a worked irrigation example and a one-line takeaway, which helps students reviewing quickly. The Constraint prompt ties Context and Output Format on technique average (23.0), but its individual combinations score 23, so it sits one point lower.

## 5. Recommendation for Summarizing IoT Articles for Undergraduates

**Use Claude with a Context prompt**, stating the audience, their level, and the time limit. Add Constraint rules (word limit, plain language) if you need a short version, or Output Format rules if you need a uniform layout across many articles.

## 6. Final Summary (Claude + Context output, condensed)

**IoT in one view:** Physical devices connected to the internet use sensors, software, and communication technologies to collect, share, and act on data automatically.

- **How it works:** Collect (sensors) → Transmit (Wi-Fi, Bluetooth, Zigbee, cellular) → Process (cloud, edge, computers) → Act and monitor (automatic action or app alert).
- **Components:** Sensors and devices, connectivity, data processing, user interface.
- **Uses:** Smart homes, healthcare, agriculture, industrial automation, transportation.
- **Pros:** Automation, real-time information, efficiency, lower energy use and costs, better decisions.
- **Cons:** Security, privacy, connectivity, compatibility, cost.
- **Future:** Growth alongside AI, 5G, cloud, and edge computing, leading to automated factories, smart cities, and advanced health monitoring.
- **Remember:** IoT = devices that sense, send, analyze, and act. It saves time and effort but needs strong security and reliable networks.

**Caveat:** Speed was estimated and scoring is subjective, so differences of 1-2 points are small. The consistent pattern is that audience-aware and structured prompts (Context, Output Format, Constraint) beat the Role prompt, and Claude's outputs were slightly simpler and more student-friendly throughout.

# CONCLUSION

This experiment compared Gemini and Claude on summarizing an Internet of Things (IoT) article using five prompting techniques: Basic, Role, Context, Constraint, and Output Format. Each summary was scored from 1 to 5 on Accuracy, Coherence, Simplicity, Speed, and User Experience. Claude scored higher overall (112/125, or 89.6%) than Gemini (105/125, or 84.0%). Its summaries used simpler wording and often ended with a conclusion or a one-line recap. Gemini stayed accurate and well organized, but it sometimes added wording that the article does not contain.

The prompting technique mattered as much as the platform. The Context, Constraint, and Output Format prompts each averaged 23.0 out of 25, followed by the Basic prompt at 22.0. Naming the audience and the time limit gave the most useful study material. Setting a word limit gave the shortest and fastest summaries. Fixing the layout gave the most structured ones. The Role prompt scored lowest, with an average of 17.5, because it pushed both models toward technical language and claims beyond the article.

The best-performing combination was **Claude + Context Prompt (24/25)**, which tied with Claude + Output Format and won on User Experience. For summarizing IoT research articles for undergraduate students, Claude with a Context Prompt is recommended. Constraint rules can be added when a short version is needed, and Output Format rules when a consistent layout is needed.

Thus, the evaluation of diverse prompting techniques across AI platforms for text summarization was successfully completed.
