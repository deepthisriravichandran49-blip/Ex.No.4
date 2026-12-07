# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

### Explanation - Any one use case from Unit 5 and write the prompt for that with the unit 2 Prompt types given above.

Procedure:
1.	Define the Scenario and Use Case:
Scenario:
The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance. The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.
Target Audience:
Manufacturing companies, specifically in sectors like automotive, electronics, and food processing, where automation can significantly improve productivity.

Main Objectives:

•	Improve production efficiency by 30%.
•	Minimize machinery downtime with predictive maintenance.
•	Enable real-time monitoring and remote control of manufacturing systems.
•	Reduce energy consumption by optimizing processes.
 
2.	Identify Prompt Patterns for Each Design Aspect:
Idea Generation Prompts:

Comparative Analysis Prompt
Definition: Asking for a comparison between two or more concepts, often highlighting similarities and differences.
•	"Compare and contrast deep learning and machine learning."
•	"How do renewable and non-renewable energy sources differ?"

Experiential Perspective Prompt:
> 	“As a software engineer, what are the benefits of using cloud computing in your projects?”
>  “From a student’s perspective, describe the challenges of online learning.”

Everyday Functioning Prompts:
*	  “Describe the role of machine learning in everyday apps like YouTube or Netflix."
*	 	“How is encryption used in daily life when sending WhatsApp messages?”

Universal Prompt Structures:
^ 	“Explain [concept] in simple terms with an example.”
^  “Explain the process of [task] step by step.”

Prompt Size Limitations:
&  	“Translate this 5000-word essay into Tamil.”
→ Manageable chunks: “Translate the first 1000 words into Tamil, then continue.”
&  “Give me 50 examples of AI applications.”
→ Adjust for size: “Give me 10 AI applications at a time.”

1. SCENARIO AND USE CASE
Scenario: IoT-Based Smart Manufacturing and Industrial Automation System

The manufacturing industry aims to improve productivity, reduce manual monitoring, and minimize machine failures through automation.

The proposed system uses Internet of Things (IoT) sensors, embedded controllers, cloud computing, and artificial intelligence to monitor and control industrial equipment.

Target Audience:
- Manufacturing companies
- Automotive industries
- Electronics manufacturing industries
- Food processing industries
- Industrial automation engineers
Main Objectives:
1. Improve production efficiency by 30%.
2. Minimize machinery downtime through predictive maintenance.
3. Enable real-time monitoring and remote control.
4. Reduce energy consumption through process optimization.
5. Improve equipment reliability and workplace safety.
2. IDENTIFY PROMPT PATTERNS AND GENERATE PROMPTS
1. Zero-shot Prompting
Definition:

Zero-shot prompting is a technique in which an AI model is given a direct instruction without providing any examples. The model generates the response based on its existing knowledge.

Prompt:
Explain how an IoT-based Smart Manufacturing and Industrial Automation System works. Describe the role of IoT sensors, embedded controllers, cloud computing, and artificial intelligence in monitoring industrial equipment, predicting machine failures, reducing energy consumption, and improving production efficiency. Present the explanation in simple language with a suitable real-world example.




Expected Generated Output:

An IoT-based Smart Manufacturing System uses connected sensors, embedded controllers, cloud platforms, and artificial intelligence to automate industrial operations.
- IoT Sensors: Collect real-time information such as temperature, vibration, pressure, and energy consumption.
- Embedded Controllers: Process sensor data and control machines automatically.
- Cloud Computing: Stores and analyzes industrial data remotely.
- Artificial Intelligence: Predicts equipment failures and supports preventive maintenance.
Example: In an automobile manufacturing plant, vibration sensors monitor motor conditions. If abnormal vibration is detected, the system alerts maintenance engineers before the motor fails.

Observation: Zero-shot prompting generates a direct explanation without requiring examples. It is suitable for obtaining basic technical information quickly.

2. Few-shot Prompting
Definition:

Few-shot prompting provides a small number of examples before the actual question. These examples guide the AI model to generate responses in the required format and style.

Prompt:
You are required to explain industrial automation using the following examples.

Example 1:
Input: Explain the role of IoT sensors in smart manufacturing.
Output: IoT sensors collect real-time information such as temperature, pressure, and vibration to monitor industrial equipment.

Example 2:
Input: Explain the role of predictive maintenance.
Output: Predictive maintenance analyzes machine data to identify possible failures before they occur, reducing unexpected downtime.

Now answer the following:

Explain an IoT-based Smart Manufacturing and Industrial Automation System. Describe the functions of IoT sensors, embedded controllers, cloud computing, AI-based predictive maintenance, and energy optimization.

Follow the same clear, simple, and point-wise response format used in the examples.




Expected Generated Output:
Component	Function
IoT Sensors	Collect real-time machine data
Embedded Controllers	Control industrial equipment
Cloud Computing	Store and analyze machine data
Predictive Maintenance	Identify possible equipment failures
Energy Optimization	Reduce unnecessary power consumption

Example: A food processing factory uses temperature sensors to monitor industrial ovens and automatically adjusts the heating process to maintain the required temperature.

Observation: Few-shot prompting helps maintain a consistent response format and improves the relevance of the generated output.

3. Chain-of-Thought Prompting
Definition:

Chain-of-Thought prompting encourages the AI model to consider a problem through logical stages before generating its final answer. It is useful for complex problems that require multiple connected steps.

Prompt:
Analyze the following industrial automation problem systematically.

Scenario: A manufacturing company experiences frequent machine failures, increased energy consumption, and reduced production efficiency.

Develop an IoT-based Smart Manufacturing and Industrial Automation solution.

Consider the following stages:
1. Identify the major problems in the manufacturing process.
2. Determine the sensors and embedded controllers required.
3. Explain how real-time data is collected and monitored.
4. Describe how AI-based predictive maintenance can identify possible machine failures.
5. Explain how energy consumption can be optimized.
6. Suggest suitable solutions to improve production efficiency.
Present the final answer with clear headings, technical explanations, and a practical example. Provide a concise summary of the reasoning rather than private internal thought processes.




Expected Generated Output:

Step 1: Problem Identification

The manufacturing industry faces machine failures, production delays, high energy consumption, and manual monitoring difficulties.

Step 2: Sensor Selection

Temperature, vibration, pressure, and current sensors are installed to collect machine operating data.

Step 3: Real-Time Monitoring

Embedded controllers collect sensor readings and transmit the information to a monitoring platform.

Step 4: Predictive Maintenance

AI analyzes the collected data and identifies unusual machine conditions to predict potential failures.

Step 5: Energy Optimization

The system monitors energy usage and identifies opportunities to reduce unnecessary power consumption.

Step 6: Expected Improvement

The proposed system aims to increase productivity, reduce downtime, and improve energy efficiency. The targeted 30% productivity improvement would need to be verified through implementation and measurement.

Observation: Chain-of-Thought prompting helps organize complex industrial problems into logical stages and produces structured solutions.
4. Persona Pattern
Definition:

Persona Pattern is a prompting technique in which the AI is assigned a specific role or identity, such as an industrial automation engineer, software developer, or technical consultant. The AI generates responses based on the assigned role and expertise.

Prompt:
Act as a senior Industrial Automation Engineer with 10 years of experience in IoT-based manufacturing systems.

Your task is to design an IoT-based Smart Manufacturing and Industrial Automation System for an automobile manufacturing company.

Explain the following:
1. Suitable IoT sensors and their applications.
2. The role of embedded controllers in machine automation.
3. Real-time monitoring and remote machine control.
4. AI-based predictive maintenance techniques.
5. Methods to reduce energy consumption.
6. The benefits of implementing smart manufacturing.
Provide your response from an industrial engineer's perspective using technical explanations, practical examples, and suitable recommendations.




Expected Generated Output:

As an Industrial Automation Engineer, I recommend implementing an IoT-based monitoring and control system.

Proposed Components:
Component	Application
Temperature Sensor	Monitors machine temperature
Vibration Sensor	Detects abnormal machine vibration
Current Sensor	Measures electrical energy usage
ESP32 / PLC	Controls industrial equipment
Cloud Platform	Stores and monitors machine data
AI System	Predicts possible machine failures

Practical Example:

In an automobile manufacturing plant, vibration sensors can continuously monitor conveyor motors. If abnormal vibration is detected, the system sends an alert to maintenance engineers.

Benefits:
- Reduced unexpected machine breakdowns.
- Improved production efficiency.
- Better equipment monitoring.
- Reduced energy consumption.
- Improved maintenance planning.
Observation: Persona Pattern generates professional and domain-specific responses by assigning the AI a particular role.

5. Reverse Prompting
Definition:

Reverse Prompting is a technique in which the AI is first given a desired output, goal, or requirement and is asked to generate the prompt that would produce that output. The generated prompt can then be used to obtain the final response.

Prompt:
I want to generate a detailed technical report on an IoT-based Smart Manufacturing and Industrial Automation System for an automobile manufacturing company.

The final report must contain:
- Introduction to smart manufacturing.
- System architecture and working principles.
- IoT sensors and embedded controllers.
- Cloud-based real-time monitoring.
- AI-based predictive maintenance.
- Energy optimization methods.
- Advantages, limitations, and applications.
- A practical industrial example.
Your task is to act as a prompt engineering expert and create an effective, detailed prompt that will generate this report.

The prompt must be clear, structured, and suitable for undergraduate engineering students.




Expected Generated Output:

The AI generates a suitable prompt such as:
Act as an Industrial Automation Expert. Prepare a detailed technical report on an IoT-based Smart Manufacturing and Industrial Automation System for an automobile manufacturing company.

Include the introduction, system architecture, working principles, IoT sensors, embedded controllers, cloud monitoring, predictive maintenance, energy optimization, advantages, limitations, and real-world applications.

Explain the concepts in simple technical language with suitable examples, tables, and a conclusion. Organize the report using clear headings and subheadings.

Second Stage – Execute the Generated Prompt:

Use the prompt generated by the AI in ChatGPT, Gemini, Claude, or Copilot to produce the final technical report.

Observation: Reverse Prompting helps users create effective prompts from their desired output requirements. It is useful when users know what they want but are unsure how to frame the prompt.

6. Graph Prompting
Definition:

Graph Prompting is a technique that presents information in the form of a graph, flowchart, network, or connected structure. It helps the AI understand relationships between different components and explain how they interact.

Prompt:
Create a hierarchical flowchart for an IoT-based Smart Manufacturing and Industrial Automation System.

Represent the following components and their relationships:
1. Manufacturing Equipment
2. IoT Sensors (Temperature, Vibration, Pressure, and Current)
3. Embedded Controllers (ESP32 / PLC)
4. Communication Network (Wi-Fi / Ethernet)
5. Cloud Monitoring Platform
6. AI-Based Predictive Maintenance
7. Automated Control and Alerts
8. Energy Optimization and Production Monitoring
Show how data flows from manufacturing equipment to IoT sensors, embedded controllers, communication networks, cloud platforms, and AI systems.

Explain the function of each component and show how the monitoring system helps reduce machine downtime and improve production efficiency. Use a clear flowchart with arrows and labels.




Expected Generated Output:

System Architecture:
Manufacturing Equipment

Motors, conveyor belts and machines

IoT Sensors

Temperature • Vibration • Pressure • Current

Embedded Controllers

ESP32 / PLC – data collection and control

Communication Network

Wi-Fi / Ethernet

Cloud Monitoring Platform

Data storage and real-time monitoring

AI-Based Predictive Maintenance

Analyze machine conditions and identify possible failures

Automated Control

Alerts and corrective actions


Energy Optimization

Efficient power usage




Observation: Graph Prompting makes complex system architecture easier to understand by visually representing connections and data flow between components.

7. Active Prompting
Definition:

Active Prompting is an interactive prompting technique in which the AI asks relevant questions, identifies missing information, and uses the user's responses to generate a more accurate and customized solution.

Prompt:
I want to develop an IoT-based Smart Manufacturing and Industrial Automation System for a small-scale manufacturing company.

Before suggesting a solution, ask me five important questions about:
1. The type of manufacturing industry.
2. The machines and equipment used.
3. The required IoT sensors.
4. The available budget and communication technologies.
5. The main automation and energy-saving requirements.
Ask the questions one at a time. Based on my answers, develop a suitable automation system with its components, architecture, working process, predictive maintenance methods, and expected benefits.

Keep the solution practical and suitable for an undergraduate engineering project.




Expected Generated Output:

The AI begins an interactive conversation by asking questions.

Question 1: Which type of manufacturing industry do you want to automate?

Sample User Answer: Automobile manufacturing industry.

Question 2: What type of machinery is used in the manufacturing process?

Sample User Answer: Conveyor motors, drilling machines, and assembly machines.

Question 3: Which parameters do you want to monitor?

Sample User Answer: Temperature, vibration, current, and machine operating hours.

Question 4: Which communication technology do you prefer?

Sample User Answer: Wi-Fi using ESP32 controllers.

Question 5: What is your main objective?

Sample User Answer: Reduce machine failures, improve productivity, and minimize energy consumption.

Final Generated Solution:

Based on the responses, the AI proposes an IoT-based automobile manufacturing monitoring system using ESP32 controllers, temperature sensors, vibration sensors, and current sensors.

The collected information is sent to a cloud monitoring platform. AI-based analysis identifies abnormal operating conditions and generates maintenance alerts.

Observation: Active Prompting improves interaction by collecting missing requirements before generating a customized solution.
3. PROCEDURE
1. Select the use case: IoT-Based Smart Manufacturing and Industrial Automation System.
2. Identify the target audience and objectives of the proposed system.
3. Select seven prompt engineering patterns.
4. Design a separate prompt for each pattern.
5. Execute the prompts using four AI platforms: ChatGPT, Google Gemini, Claude, and Microsoft Copilot.
6. Generate responses using the same scenario and requirements.
7. Record the generated outputs from each platform.
8. Evaluate the responses using a common rubric-based evaluation method.
9. Compare the performance of different AI platforms and prompting patterns.
10. Identify the most effective prompting pattern and AI platform.
4. CROSS-PLATFORM COMPARISON
The following table can be used to record the performance of the seven prompting patterns across four AI platforms.
Prompt Pattern	ChatGPT	Gemini	Claude	Copilot
Zero-shot	Record output	Record output	Record output	Record output
Few-shot	Record output	Record output	Record output	Record output
Chain-of-Thought	Record output	Record output	Record output	Record output
Persona	Record output	Record output	Record output	Record output
Reverse Prompting	Record output	Record output	Record output	Record output
Graph Prompting	Record output	Record output	Record output	Record output
Active Prompting	Record output	Record output	Record output	Record output

Evaluation conditions:
- Use the same scenario and requirements on all four platforms.
- Use the same prompt for each corresponding pattern.
- Record the response quality and generation time.
- For Active Prompting, answer the questions consistently across platforms.
- For Reverse Prompting, evaluate both the generated prompt and the final report.
- For Graph Prompting, evaluate the accuracy of connections and data flow.
5. EVALUATION USING RUBRIC-BASED METHOD
A rubric-based evaluation method is used to assess the quality of AI-generated responses.

Scoring Scale:
Score	Performance
5	Excellent
4	Very Good
3	Good
2	Average
1	Poor

Evaluation Criteria
Criteria	Description
Accuracy	Correctness of technical information
Relevance	Whether the response meets the given requirements
Clarity	How easily the information can be understood
Completeness	Coverage of all required components
Presentation	Quality of formatting, tables, and diagrams

Sample Prompt Pattern Evaluation
The following scores are illustrative and should be replaced or verified using the actual generated outputs.
Prompt Pattern	Accuracy	Relevance	Clarity	Completeness	Presentation	Total /25
Zero-shot	4	4	5	3	4	20
Few-shot	5	5	5	4	5	24
Chain-of-Thought	5	5	4	5	5	24
Persona	5	5	5	5	5	25
Reverse Prompting	4	5	4	5	4	22
Graph Prompting	4	5	5	4	5	23
Active Prompting	5	5	5	5	5	25

6. COMPARATIVE ANALYSIS
Prompt Pattern	Major Advantage	Suitable Application
Zero-shot	Quick responses	Basic technical explanations
Few-shot	Consistent output	Structured technical reports
Chain-of-Thought	Logical problem analysis	Complex industrial problems
Persona	Domain-specific responses	Engineering recommendations
Reverse Prompting	Creates effective prompts from requirements	Report generation
Graph Prompting	Visualizes component relationships	System architecture
Active Prompting	Collects missing requirements	Customized automation solutions

7. RESULT AND OBSERVATIONS
Overall observations:
1. Zero-shot Prompting is useful for generating quick explanations without examples.
2. Few-shot Prompting improves consistency and helps maintain a required response format.
3. Chain-of-Thought Prompting helps organize complex problems into logical stages.
4. Persona Pattern generates professional responses based on a specific role.
5. Reverse Prompting helps create effective prompts from expected output requirements.
6. Graph Prompting represents the relationships between different industrial components visually.
7. Active Prompting collects additional information and generates customized solutions based on user requirements.
Platform comparison: ChatGPT, Gemini, Claude, and Copilot can all be evaluated using the same rubric. The best-performing platform should be selected based on the actual scores obtained during execution rather than assuming that one platform is always superior.


# Result: The various types of Prompts are executed successfully with generated the report.

Thus, the seven prompt engineering patterns — Zero-shot Prompting, Few-shot Prompting, Chain-of-Thought Prompting, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting — were successfully designed and applied to the IoT-Based Smart Manufacturing and Industrial Automation use case. Their effectiveness was evaluated using a rubric-based method, and a comparative analysis was prepared to identify the advantages and applications of each prompting technique.
