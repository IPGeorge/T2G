## T2G Framework

**T2G (Text-to-Game)** is an instruction-driven framework for LLM-assisted game development. It aims to decouple semantic interpretation, game state management, and game engine execution, enabling more flexible, consistent, and reusable game development workflows.

The framework introduces **structured instructions** as an intermediate representation between user requests and game engine operations, and **GameDesc** as a persistent representation of the evolving game state. A dedicated resolution mechanism connects semantic descriptions to game resources, while engine-specific executors perform the actual operations and return execution results.

<p align="center"><img width="600" height="420" alt="image" src="https://github.com/user-attachments/assets/1e862242-6b73-42eb-8711-babcafcfa8e1" /></p>

By separating these responsibilities, T2G aims to support:

- **LLM Independence:** Different language models or interpretation methods can be used without changing the execution pipeline.
- **State Continuity:** Persistent game representations support iterative development across sessions.
- **Resource Flexibility:** Semantic descriptions can be resolved to different game assets.
- **Reusability and Portability:** Structured game descriptions and instructions can be reused for game reconstruction and adaptation to different engines.

The T2G framework establishes two boundaries: interpretation–state decoupling and semantic–execution decoupling. These boundaries reduce the coupling between probabilistic LLM interpretation, persistent game state, and deterministic engine execution, allowing individual components to be modified or replaced with less impact on the overall development workflow. This separation improves the framework's adaptability to different LLMs, resources, and engine implementations.
A broader significance of this decoupling is the separation of game developers' intentions from underlying implementation technologies. By representing semantic intentions as structured, engine-independent instructions, T2G allows developers to focus on what they intend to achieve rather than how specific game-engine APIs and tools operate. These representations can be preserved and reused with reduced dependency on technological changes and engine upgrades. From the implementation perspective, engine-specific executors encapsulate technical details behind a common instruction interface, allowing underlying technologies to evolve and development capabilities to expand while minimizing the impact on existing instructions and development workflows.

The persistent GameDesc representation supports state continuity and iterative game development. By updating GameDesc based on execution results, T2G maintains an evolving representation of the game structure. The regeneration experiment demonstrates that previously developed game spaces can be reconstructed from a saved GameDesc without repeating the original requests, reducing dependence on LLM interaction history for content reuse. This addresses a limitation of direct LLM-to-engine development, where continuity across sessions may depend on recovering previous interaction context or inspecting the existing engine state. In addition, elemental and composite instructions allow the framework to support development operations ranging from basic object manipulation to higher-level game-development tasks.

The current prototype has several limitations. T2G is a conceptual framework whose implementation details, including engine-specific executors, may vary according to the technologies and requirements of different development environments. The selected Instruction schema and action sets, GameDesc schema, and executors are implemented to support the experimental scenarios rather than cover all game-development requirements. The experimental environment uses local services, including LM Studio with basic system prompts and skills, and an SQLite-based Asset Library with semantic querying, rather than production-level service deployments. Furthermore, the implementation and experiments are limited to Unity, and cross-engine portability has not yet been experimentally validated.

The current prototype is implemented with Unity and includes the T2G Assistant, T2G Execution plugin, and Asset Library Service (SQLite, Python).


## Repository Structure

This repository contains the T2G prototype application, Unity project, and supporting asset library service used in the experiments.

| Folder / File | Description |
|---|---|
| `/T2G_Assistant` | Windows standalone T2G Assistant application. |
| `/T2G_Assistant_project` | Unity project containing the T2G Assistant source code. |
| `/AssetLibrary` | Game assets used to simulate an asset library for the experiments. |
| `/AssetLibraryService` | Asset Library Service and asset data sheet containing information about available assets. Additional assets can be registered by updating the data sheet. Run `BuildAssetsDB.bat` to generate the asset database, then `StartService.bat` to start the service. |
| `/docs` | Documentation site (open `docs/index.html` or browse the published site), demo videos, etc. |
| `README.md` | This documentation file. |

## T2G Assistant Documentation: https://anonymous.4open.science/r/T2G-8CB2/docs/index.html


