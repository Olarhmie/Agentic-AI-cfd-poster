# Agentic AI Applications for Computational Fluid Dynamics

**Poster presented at the Research Symposium, Iowa State University, 2025**

Afeez Olamilekan Isiaka¹, Ethan Herron², Aditya Balu, Ph.D.², Baskar Ganapathysubramanian, Ph.D.², and Soumik Sarkar, Ph.D.²

¹ Department of Systems Engineering, University of Lagos, Nigeria
² Department of Mechanical Engineering, Iowa State University, USA

Research Experiences for Undergraduates (REU), Translational AI Center (TrAC), Iowa State University

📄 [View the poster (PDF)](Isiaka_AgenticAI_Poster.pdf)
💻 [Code: text-to-CAD geometry pipeline](https://github.com/Olarhmie/text-2-cad)

## Overview

Setting up a computational fluid dynamics (CFD) simulation takes several manual steps: creating the geometry, generating a mesh and configuring the solver. Each step is slow, error-prone and needs expert knowledge. This project explores an agentic AI system that lets users set up CFD simulations by describing what they want in plain language.

The system has four stages:

1. **Prompt-to-Geometry Agent:** uses large language models (LLMs) to turn text prompts into parametric OpenSCAD models
2. **Mesh Generator:** converts the generated STL geometry into a CFD mesh using Gmsh
3. **Solver Configuration Agent:** uses LLM reasoning to select solver parameters such as boundary conditions and fluid properties
4. **CFD Analysis:** connects to a simulation engine to produce results

## My contribution

I built the geometry stage: a pipeline that turns text descriptions of shapes (for example, "generate a cone with radius 10 and height 20" or "design a table with four legs") into parametric OpenSCAD code and renders them as 3D models.

I tested GPT-3.5 Turbo, GPT-4 and DeepSeek on this task. In our tests, DeepSeek performed competitively with GPT-4.

## Future work

- Fine-tune an LLM on CAD syntax
- Adaptive meshing strategies
- Integration with the OpenFOAM CFD solver

## Citation

Isiaka, A. O., Herron, E., Balu, A., Ganapathysubramanian, B., & Sarkar, S. (2025). *Agentic AI Applications for Computational Fluid Dynamics* [Poster]. Research Symposium, Iowa State University, Ames, IA, USA.
