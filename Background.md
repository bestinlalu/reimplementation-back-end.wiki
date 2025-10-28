# Expertiza Background

Expertiza is an open-source educational web application built with the Ruby on Rails framework and jointly maintained by students and faculty at North Carolina State University (NCSU). Its source code and development guidelines are publicly available on GitHub.

It serves as a flexible platform for creating, managing, and reviewing assignments in both individual and team settings. It is designed to enhance learning through collaboration and peer feedback and enables students to review each other’s work, reflect on feedback, and iteratively improve their submissions. It also serves as a tool for the instructors to create and customize assignments, set rubrics, and define grading criteria, and it supports multiple submission types including files and URLs.

# Project Background

This project focuses on improving the Response system within Expertiza, which handles how peer reviews, teammate evaluations, and other questionnaire-based responses are stored and managed.
Previously, response handling was scattered across different map controllers (e.g., ReviewResponseMap, TeammateReviewResponseMap), so the goal of this project is to centralize and standardize response management through enhancements to the Response model and the creation of a new ResponsesController on the back end.

## Objectives

- Unify response handling under a dedicated ResponsesController:

  - Creating new responses when a reviewer begins a review.

  - Allowing users to save drafts, edit before deadlines, and submit final responses.

  - Supporting instructor abilities to reopen or delete responses if necessary.

- Introduce Response Type Mapping (Model Enhancement):

  - Implemented a mapping system (Response#kind_name) that converts each ResponseMap subclass into a readable label (e.g., “Review”, “Teammate Review”, “Quiz”).

  - Provides consistent display names for the front end and API without hardcoding them across the UI.

- Added unit tests verifying correct type labels for various ResponseMap subclasses.