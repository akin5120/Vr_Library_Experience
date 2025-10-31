# VR Library Experience – Hamilton Public Library

[![VR Library Intro](docs/banner.png)](https://youtu.be/PYnfc2anxaQ)

An immersive VR experience designed and developed for the Hamilton Public Library to engage younger audiences and support hybrid educational journeys.

 **[Watch Demo Video](https://youtu.be/PYnfc2anxaQ)**

##  Project Overview

This immersive VR library experience allows users to explore different branches of the Hamilton Public Library in virtual reality, either through a guided tour or by freely exploring at their own pace.

- **Client:** Hamilton Public Library (HPL)
- **Team:** 4-person team (UX design & Unity development)
- **Role:** UX Researcher, Immersive Designer & Developer
- **Tools:** Unity (VR), Meta Quest 3, Vosk STT, Blender
- **Duration:** 4 months

---


##  Problem Identification

- Low awareness of HPL services among youth and non-users
- Digital hesitancy and physical barriers to visiting the library


##  Design Goals

- Increase youth engagement with public libraries
- Enable guided tours and self-guided exploration
- Foster curiosity and learning through interactive challenges

---

##  UX Process

### Research & Discovery

- Stakeholder interviews with HPL staff
- Competitive analysis of VR educational apps
- User testing (3 iterations)

### Key Insights

- Youth prefer gamified, low-pressure exploration
- High interest in personalized pathways and digital rewards
- Need for inclusive, intuitive onboarding in VR

---

##  Usability Testing & Iterations

![VR Library Testing](docs/test.png)

We conducted multiple playtests with VR users, and iterated on:

- **Interaction flow:** Added welcome screen, game instructions, and voice-controlled navigation
- **Game mechanics:** Book puzzles, printer interactions, NPC requests
- **Accessibility:** Voice commands for all key actions
- **Free Explore Mode:** All doors open with green indicators

---

##  Game Features

| Feature                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| Guided Tour Mode         | Users complete interactive tasks in each room                               |
| Free Explore Mode        | Voice command unlocks all doors and enables unguided exploration             |
| Book Puzzle              | Sort books into correct positions; feedback and progression triggers        |
| Voice Command System     | Vosk-based natural language interface for non-button input                   |

![VR Library Principle](docs/principle.png)

---

##  Development Highlights

- Unity 2022.3 LTS, XR Interaction Toolkit
- Custom scripts for object handling, adaptive UI, and gamified feedback
- Fully localized voice recognition with Vosk + JSON parsing
- Floaty UI canvas with dynamic logic states (start > instruction > gameplay > success)
- Error logging and debugging UI states in live VR mode

- Open HPL_Project.exe file to launch demo build
---

##  Links

-  [Demo Video](https://youtu.be/PYnfc2anxaQ)
