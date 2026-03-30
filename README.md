# plane-architect

A geospatial agent framework that translates language directives into structural blueprints and validating geometric workflows based on empirical testing data.

Plane-Architect is a comprehensive framework designed to bridge the gap between natural language instructions and precise geometric structuring. It acts as a sophisticated geospatial agent capable of processing textual requirements, generating structured blueprints, and validating complex geometric workflows against empirical test data to ensure structural integrity and logical consistency.

## ✨ Features

*   **Language to Blueprint Translation:** Converts high-level language directives into actionable structural definitions.
*   **Geometric Workflow Validation:** Ensures all derived blueprints and geometric workflows adhere to established spatial rules using empirical test data.
*   **Geospatial Agent Capabilities:** Functions as an autonomous agent to handle the full cycle of design, translation, and validation.
*   **Empirical Testing Integration:** Leverages benchmark data to provide evidence-based validation for all generated outputs, enabling robust decision-making.
*   **Structured Module Design:** Features core components for agent reasoning, dependency ordering, flow control, and artifact generation (e.g., DXF parsing).

## 🚀 Setup

### Prerequisites

This project utilizes a Node.js and modern tooling environment for its core processing logic.

*   Node.js (LTS)
*   npm or yarn

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/brzdev6969/plane-architect.git
    cd plane-architect
    ```

2.  **Set up dependencies:**
    Use the provided setup script to configure the development environment (e.g., handling potential local runtime dependencies or Docker setup).
    ```bash
    node dev_setup.js
    ```

3.  **Running the Framework (Via Docker):**
    For the complete environment and dependencies, you can run the application using the provided Docker setup:
    ```bash
    docker build -t plane-architect .
    docker run --rm -v .:/app plane-architect
    ```

## 🧠 Architecture and Core Modules

The framework is built around several core modules and tools that facilitate the agent's workflow and validation cycle:

### Agent Core

*   **Agent Renderer (`src/core/agent_renderer.js`):** Manages the complex translation process from language input to blueprint structure.
*   **Dependency Manager (`src/core/order_group.js`, `src/core/deprecator.js`):** Manages the order of operations and dependency mapping for complex geometric assignments.
*   **FluxSpeak (`src/core/fluxspeak.js`):** Handles the flow and state management of the geometric derivation process.
*   **Approval Gate (`src/core/suspend_approval_gate.js`):** Implements a crucial validation loop, requiring system approval before proceeding to sensitive geometric operations.

### Geospatial Utilities

*   **Geometry Utilities (`src/utils/geometry_utils.js`):** Core functions for vector, coordinate, and spatial relationship calculations.
*   **Similarity Calculation (`src/utils/levenshtein_similarity.js`):** Used for matching semantic instructions to structural outputs.
*   **Parsing (`src/parser/dxf_parser.js`):** Handles the translation and interpretation of blueprint formats into the internal geometric representation.

### Validation and Empirical Data

*   **Benchmark Data (`benchmark_data.json`):** The empirical testing data used to establish standards for geometric validity.
*   **Error Handling (`src/utils/error_handler.js`):** Centralized logic for managing and reporting geometry and processing errors.
*   **Ablation Runner (`src/ablation_runner.js`):** Facilitates comparative testing of different routing and rendering methods.

## 🤝 Contributing

Contributions are welcome. Please refer to the file architecture and related testing suites to understand the system deeper. All project expectations and guidelines are documented in the repository structure and associated test files.