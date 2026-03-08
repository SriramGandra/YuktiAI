Yukti AI – Smart Code Review & Learning Assistant

Yukti AI is an intelligent code review assistant designed to help developers and students improve their coding skills. Instead of simply showing compilation errors, Yukti AI analyzes code and provides meaningful insights including logical issues, security risks, performance improvements, and interview-oriented questions.

The goal of Yukti AI is to act as a personal coding mentor that helps users understand why their code needs improvement and how to write better, safer, and optimized programs.

Problem Statement

Many beginner programmers rely on compilers that only display syntax errors without explaining the logic behind them. As a result, students often fix errors without understanding the root cause. Additionally, existing tools rarely provide insights into security vulnerabilities, optimization techniques, or interview preparation.

Manual code review is also time-consuming and not always accessible for learners.

Solution

Yukti AI provides an AI-powered code analysis platform that reviews code across multiple dimensions and presents results in a structured dashboard.

The platform can:

Detect logical errors and bad practices

Suggest optimized code versions

Identify potential security vulnerabilities

Generate test cases

Create interview questions based on the code

Provide beginner-friendly explanations

This allows developers to learn while debugging and improve their coding practices more effectively.

Key Features

Automated code quality analysis

Logical bug detection

AI-generated improved code suggestions

Security vulnerability detection (e.g., SQL injection risks)

Test case generation

Interview question generator based on the code

Code complexity insights

Downloadable analysis report

Sample code demos for quick testing

Automatic programming language detection

Tech Stack

Frontend:

HTML

CSS

JavaScript

AI Engine:

Groq API (Llama model)

Other Concepts:

Prompt Engineering

Structured response parsing

Client-side architecture

Architecture Overview

User Code
→ Prompt Engine
→ Groq LLM API
→ Structured Response Parser
→ Yukti AI Dashboard

The system processes the user's code using a structured prompt format and renders categorized outputs in different tabs.

How to Run the Project

Clone the repository

Open the project folder

Launch index.html in a browser

Enter your Groq API key

Paste code and click Start Review

Demo Workflow

Paste sample code

Click Start Review

View detected issues

Review improved code suggestions

Check security analysis

Generate interview questions

Download the final report

Impact

Yukti AI helps bridge the gap between coding and learning. It enables students to understand mistakes, improve coding practices, and prepare for technical interviews more effectively.

The tool can be useful in:

Coding labs

Self-learning environments

Interview preparation

Code review workflows

Future Scope

Multi-file project analysis

IDE extensions (VS Code plugin)

Team collaboration features

PDF report generation

AI chat assistant for code explanations

License

This project is created for educational purposes.
