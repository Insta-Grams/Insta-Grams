Fredrik, Simon, Kim, Robin.W ,Talha
# 🍳 Insta-Grams

**Snap it. Scan it. Cook it.**

An AI-powered recipe application that transforms everyday ingredients into personalized meal suggestions.

![Project Status](https://img.shields.io/badge/Status-Planning-blue)
![Methodology](https://img.shields.io/badge/Methodology-Scrum-purple)
![AI](https://img.shields.io/badge/AI-Integrated-green)
![Platform](https://img.shields.io/badge/Platform-Mobile-orange)
![Version](https://img.shields.io/badge/Version-0.1.0-lightgrey)

---

## 📖 Project Overview

Insta-Grams is an AI-powered recipe application designed to simplify everyday cooking, reduce food waste, and help users make better use of ingredients they already have at home.

By capturing or uploading a photograph of available ingredients, users can receive personalized recipe suggestions generated through artificial intelligence.

The application aims to eliminate the need for manually searching for recipes by transforming available ingredients into practical meal ideas.

## 🎯 Project Objectives

- Simplify everyday meal planning.
- Reduce unnecessary food waste.
- Help users discover new recipes.
- Minimize unnecessary grocery purchases.
- Provide an intuitive and accessible user experience.
- Explore practical applications of artificial intelligence.
- Apply agile software development methodologies.

## ✨ Planned Features

### 📷 Image Management

- Capture ingredient photos using the device camera.
- Upload existing images.
- Preview captured or uploaded images.
- Retake or replace images.
- Validate image formats and file sizes.
- Handle image-related errors.

### 🤖 AI & Ingredient Recognition

- Automatically identify ingredients from images.
- Display recognized ingredients.
- Edit incorrectly identified ingredients.
- Add or remove ingredients manually.
- Generate recipes based on confirmed ingredients.

### 🍝 Recipe Generation

- Generate personalized recipe suggestions.
- Display multiple recipe alternatives.
- Provide detailed ingredient lists.
- Display step-by-step cooking instructions.
- Identify missing ingredients.
- Display estimated cooking times.
- Adjust recipe serving sizes.

### 🎨 User Interface & User Experience

- Clean and intuitive interface.
- Mobile-first design.
- Consistent visual components.
- Simple application navigation.
- Loading indicators during AI processing.
- Accessible and informative error messages.

### 🚀 Future Enhancements

- User accounts and authentication.
- Saved favorite recipes.
- Recipe history.
- Dietary preferences.
- Allergy-aware recipe suggestions.
- Nutritional information.
- Shopping list generation.
- Ingredient substitution suggestions.
- Dark mode.

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[Home Screen] --> B{Select Image Source}
    B --> C[Capture Photo]
    B --> D[Upload Existing Photo]
    C --> E[Validate Image]
    D --> E
    E --> F{Valid Image?}
    F -->|No| G[Display Error Message]
    G --> B
    F -->|Yes| H[Preview Image]
    H --> I[AI Ingredient Recognition]
    I --> J[Review and Edit Ingredients]
    J --> K[Generate Recipes]
    K --> L[Display Recipe Suggestions]
    L --> M[Select Recipe]
    M --> N[Display Cooking Instructions]
```

## 🖼️ UI/UX Design

The application is designed around a modern, mobile-first interface inspired by Scandinavian design principles.

The visual identity focuses on simplicity, natural colors, accessibility, and intuitive navigation.

### Design Principles

- Minimalistic and consistent layout.
- Clear visual hierarchy.
- Reusable interface components.
- Accessible typography and color contrast.
- Minimal user interaction required.
- Clear feedback during application processing.

### Main Application Screens

| Screen | Purpose |
|---|---|
| Home Screen | Entry point for the application. |
| Camera Screen | Capture images of available ingredients. |
| Image Preview | Review and confirm the selected image. |
| Ingredient Overview | Review and modify AI-identified ingredients. |
| Recipe Suggestions | Browse generated recipe alternatives. |
| Recipe Details | View ingredients and cooking instructions. |

Design mockups and interactive prototypes are created using Figma.

## 🏗️ Proposed System Architecture

The application is intended to follow a modular architecture that separates presentation, application logic, and external AI services.

```mermaid
flowchart TD
    A[User] --> B[Application UI]
    B --> C[Application Backend]
    C --> D[Image Processing]
    C --> E[AI Integration Service]
    E --> F[External AI API]
    C --> G[Recipe Processing]
    G --> B
```

### Architectural Principles

- Separation of concerns.
- Modular application components.
- Maintainability and scalability.
- Secure API communication.
- Reusable application services.
- Testable business logic.

The final architecture and technology stack will be established before implementation.

## 🛠️ Tools & Technologies

| Technology | Purpose | Status |
|---|---|---|
| Git | Version control | Selected |
| GitHub | Source code management | Selected |
| GitHub Projects | Agile project management | Selected |
| Figma | UI/UX design and prototyping | Selected |
| Markdown | Project documentation | Selected |
| AI API | Image recognition and recipe generation | Planned |
| GitHub Actions | Continuous integration | Proposed |
| Frontend Framework | Application interface | TBD |
| Backend Framework | Application logic and API | TBD |
| Database | Persistent data storage | TBD |
| Testing Framework | Automated testing | TBD |

## 📦 Minimum Viable Product (MVP)

The initial MVP focuses on delivering the core functionality of Insta-Grams.

- [ ] Capture or upload an ingredient photo.
- [ ] Validate and preview the image.
- [ ] Identify ingredients using AI.
- [ ] Display recognized ingredients.
- [ ] Allow users to modify identified ingredients.
- [ ] Generate recipe suggestions.
- [ ] Display recipe details.
- [ ] Provide cooking instructions.
- [ ] Handle application errors.

Additional functionality will be evaluated and prioritized after the core user experience has been established.

## 📋 Agile Development

The project follows the Scrum framework, emphasizing iterative development, collaboration, continuous improvement, and incremental delivery of user value.

### Scrum Practices

| Activity | Frequency |
|---|---|
| Sprint Planning | Beginning of each sprint |
| Daily Scrum | Every working day |
| Backlog Refinement | Weekly or as needed |
| Sprint Review | End of each sprint |
| Sprint Retrospective | End of each sprint |
| Code Review | Continuously |

### Estimation & Prioritization

User Stories are estimated using Planning Poker and the Fibonacci sequence:

`1, 2, 3, 5, 8, 13, 21`

Prioritization follows the MoSCoW method:

| Priority | Description |
|---|---|
| Must Have | Essential functionality. |
| Should Have | Important but not critical functionality. |
| Could Have | Optional enhancements. |
| Won't Have | Functionality outside the current scope. |

## 🗓️ Development Roadmap

### Sprint 1 — Foundation & Image Handling

**Duration:** 2 weeks

**Sprint Goal:** Establish the application foundation and enable users to capture, upload, validate, and preview ingredient images.

| User Story | Priority | Estimated SP |
|---|---|---:|
| Home Screen | Must Have | 3 |
| Capture Ingredient Photo | Must Have | 5 |
| Upload Existing Photo | Must Have | 3 |
| Preview Uploaded Photo | Must Have | 2 |
| Retake or Replace Photo | Should Have | 2 |
| Image Validation | Must Have | 3 |
| App Navigation | Must Have | 3 |
| Image Upload Error Handling | Must Have | 3 |
| **Total** | | **24** |

Sprint 1 is currently a theoretical sprint plan created for educational purposes. Implementation has not started, and estimates are preliminary.

### Sprint 2 — AI & Ingredient Recognition

- AI service integration.
- Image analysis.
- Ingredient recognition.
- Ingredient verification.
- Manual ingredient editing.
- AI processing feedback.
- Error handling.

### Sprint 3 — Recipe Generation

- AI-powered recipe generation.
- Recipe suggestions.
- Recipe details.
- Cooking instructions.
- Missing ingredient identification.
- End-to-end testing.

Future sprint scope and estimates will be determined through Sprint Planning.

## 📊 Project Management

GitHub Projects is used to manage the Product Backlog, Sprint Backlog, User Stories, technical tasks, and development progress.

### Project Views

| View | Purpose |
|---|---|
| Product Backlog | All planned functionality. |
| Sprint Planning | Sprint allocation and estimation. |
| Current Sprint | Active sprint tasks. |
| My Tasks | Individual responsibilities. |
| Roadmap | Long-term project planning. |

### Development Workflow

```mermaid
flowchart LR
    A[Backlog] --> B[Todo]
    B --> C[In Progress]
    C --> D[In Review]
    D --> E{Quality Requirements Met?}
    E -->|Yes| F[Done]
    E -->|No| C
```

### User Story Format

Each User Story follows a consistent structure:

> As a user, I want to perform an action, so that I receive a specific benefit.

Each User Story includes:

- Descriptive title.
- User Story description.
- Acceptance criteria.
- Story-specific completion requirements.
- Priority.
- Story Points.
- Sprint assignment.
- Related technical tasks.

## ✅ Definition of Done

A User Story is considered complete when all applicable quality requirements have been fulfilled.

- [ ] All acceptance criteria are fulfilled.
- [ ] Story-specific completion requirements are fulfilled.
- [ ] Functionality is implemented and integrated.
- [ ] Code follows agreed coding standards.
- [ ] Relevant automated and manual tests pass.
- [ ] Error handling is implemented.
- [ ] Security requirements are fulfilled.
- [ ] UI components follow the agreed design.
- [ ] Relevant documentation is updated.
- [ ] Code has been reviewed by another team member.
- [ ] Pull Request has been approved and merged.
- [ ] No unresolved critical bugs remain.
- [ ] GitHub Issue is closed and marked as Done.

Work that does not meet the Definition of Done is not considered part of the completed Increment.

## 🌿 Git Workflow

The project follows a feature-branch development strategy.

```text
main
├── feature/home-screen
├── feature/camera-capture
├── feature/image-upload
├── feature/image-preview
├── feature/image-validation
├── feature/ingredient-recognition
└── feature/recipe-generation
```

### Development Guidelines

1. Select an assigned GitHub Issue.
2. Create a feature branch.
3. Implement the functionality.
4. Write and execute relevant tests.
5. Commit changes with descriptive commit messages.
6. Push the feature branch.
7. Create a Pull Request.
8. Complete Code Review.
9. Merge approved changes into `main`.
10. Update the corresponding GitHub Issue.

### Commit Conventions

The project aims to follow Conventional Commits.

| Prefix | Purpose |
|---|---|
| `feat:` | Introduce new functionality. |
| `fix:` | Resolve a bug. |
| `docs:` | Update documentation. |
| `refactor:` | Improve existing code structure. |
| `test:` | Add or update tests. |
| `style:` | Apply code formatting changes. |
| `ci:` | Update CI/CD configuration. |
| `chore:` | Perform maintenance tasks. |
| `perf:` | Improve performance. |

Example:

```bash
git commit -m "feat: implement ingredient image upload"
```

## 🔐 Security & Privacy

Security and privacy are considered throughout the development lifecycle.

### Planned Security Measures

- Secure storage of API keys and credentials.
- No hardcoded secrets in source code.
- Input and image validation.
- Secure communication with external APIs.
- Controlled image retention.
- Dependency vulnerability scanning.
- Secret detection.
- Secure error handling.
- Appropriate protection of user data.

AI-generated results may contain inaccuracies. Users should verify recognized ingredients, allergy information, and cooking instructions before relying on generated recipes.

## 🧪 Testing Strategy

The project aims to implement multiple levels of testing to ensure reliability and maintainability.

| Test Type | Purpose |
|---|---|
| Unit Testing | Validate individual application components. |
| Integration Testing | Verify communication between services. |
| UI Testing | Validate user interface functionality. |
| End-to-End Testing | Verify complete user workflows. |
| Security Testing | Identify vulnerabilities and insecure behavior. |
| Manual Testing | Evaluate functionality and usability. |

## ⚙️ Continuous Integration

A CI pipeline is planned to automate quality checks throughout development.

```mermaid
flowchart LR
    A[Commit] --> B[Build]
    B --> C[Automated Tests]
    C --> D[Security Checks]
    D --> E[Code Review]
    E --> F[Merge]
```

The pipeline is intended to prevent unsuccessful builds, failing tests, and detected critical security issues from being introduced into the main branch.

## 🤝 Team Collaboration

The team uses collaborative development practices to maintain transparency and effective communication.

- Daily Scrum meetings.
- Shared Sprint Goals.
- Continuous communication.
- Collaborative backlog refinement.
- Peer Code Reviews.
- Shared design resources.
- Transparent task management.
- Collective ownership of the application.

### Communication Channels

| Platform | Purpose |
|---|---|
| GitHub Projects | Planning and progress tracking. |
| GitHub Issues | Requirements and task management. |
| GitHub Pull Requests | Technical discussions and Code Review. |
| Figma | Collaborative design work. |
| Teams / Discord | Team communication and meetings. |

## 📁 Proposed Repository Structure

```text
Insta-Grams/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── user_story.md
│   │   ├── task.md
│   │   └── bug_report.md
│   ├── workflows/
│   └── pull_request_template.md
│
├── docs/
│   ├── design/
│   │   └── mockup.png
│   ├── sprints/
│   │   └── sprint-01/
│   │       ├── SPRINT_PLANNING.md
│   │       ├── SPRINT_BACKLOG.md
│   │       └── PLANNING_POKER.md
│   ├── ARCHITECTURE.md
│   ├── DEFINITION_OF_DONE.md
│   └── TEAM_COMMUNICATION.md
│
├── src/
├── tests/
├── .gitignore
└── README.md
```

## 🚦 Project Status

**Current Phase: Planning & Design**

| Milestone | Status |
|---|---|
| Project Concept | Defined |
| Product Backlog | Drafted |
| User Stories | Drafted |
| UI/UX Mockup | Concept created |
| Sprint Planning | Drafted |
| Definition of Done | Drafted |
| Application Development | Not started |
| AI Integration | Not started |
| Testing | Not started |
| MVP Release | Planned |

## 🚀 Getting Started

Insta-Grams is currently in the planning and design phase.

Installation instructions, configuration requirements, environment variables, and application startup commands will be documented once implementation begins.

## 🎓 Educational Purpose

Insta-Grams is an educational software development project exploring the practical application of agile methodologies, artificial intelligence, software architecture, collaborative development, and secure software engineering.

The project emphasizes the complete software development lifecycle, from requirements and design to implementation, testing, and continuous improvement.

---

**Insta-Grams — Less waste. More taste.**

*Turning everyday ingredients into extraordinary possibilities.*
