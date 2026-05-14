# Product Overview

## Project Idea

SkillsNavigator.ai is a web platform that generates personalized learning roadmaps. A learner explains what they want to study, what they already know, how much time they have, and how much they can spend. The system then recommends a sequence of learning resources and presents them as a practical study path.

## Problem

Many learners want to change careers, improve professional skills, or study independently, but choosing a learning path is difficult. The main problems are:

- too many disconnected courses and tutorials;
- unclear starting points for different skill levels;
- expensive programs that do not fit a learner's budget;
- unavailable or geo-locked platforms;
- no simple way to turn a goal into a step-by-step plan.

## Solution

SkillsNavigator.ai solves this by combining user profiling, course search, and recommendation logic. Instead of asking users to compare dozens of platforms manually, the product creates a compact roadmap with direct links, course details, difficulty, duration, and cost information.

## Product Value

The product gives learners:

- a clear starting point;
- a sequence of learning steps;
- budget-aware recommendations;
- time-aware pacing;
- links to resources they can open immediately;
- progress tracking through completed, skipped, or pending steps.

## Technical Direction

The first version is planned as a web application with:

- React for the user interface;
- FastAPI for backend services;
- Qdrant for vector search;
- PyTorch and Scikit-learn for recommendation and ML experiments;
- Docker for reproducible local and deployment environments.
