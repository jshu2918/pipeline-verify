# pipeline-verify

A robust system for executing process pipelines, handling data I/O, and generating operational performance reports.

`pipeline-verify` is designed to manage complex, multi-step process execution workflows. It acts as a verified pipeline executor, ensuring that data I/O operations are handled correctly, process traceability is maintained, and comprehensive operational performance reports are accurately generated after each pipeline run. It utilizes a modular structure to separate core logic (data handling, command processing, and reporting) from detailed testing and build infrastructure.

## Features

*   **Process Pipeline Execution:** Executes defined process pipelines sequentially or in parallel, ensuring orderly step-by-step operation.
*   **Data and I/O Handling:** Manages the reading and writing of data using defined data files (e.g., trace data, agenda briefs).
*   **Operational Performance Reporting:** Gathers execution metrics and generates detailed performance reports based on the executed pipelines.
*   **Workflow Traceability:** Maintains a trace log (`trace_data.json`) to provide a record of all executed steps, facilitating debugging and verification.
*   **Modularity:** Structured into distinct modules for command execution, file I/O handling, JSON structure building, and reporting.
*   **Extensive Testing:** Comprehensive test coverage is integrated (e.g., tests for command definitions, data parsing, and application health checks).

## Setup

The project is written in Go and requires a standard Go development environment.

### Prerequisites

*   Go language (version 1.18 or newer)
*   Git

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jshu2918/pipeline-verify.git
    cd pipeline-verify
    ```

2.  **Build the executable:**
    ```bash
    go build .
    ```

## Usage

To run the complete system, the core pipeline orchestration functions provided in the application will be utilized. Specific workflows typically begin by using the command handlers and data I/O services to feed data into the process management phase.

Specific operational scripts or workflows, typically accessed via command-line or internal service calls, are governed by:

*   `src/commands.go`: Defines the commands supported by the system.
*   `src/detect.go`: Implements logic for process detection or health checks.
*   `src/report.go`: Responsible for synthesizing `trace_data.json` and other performance metrics into readable operational reports.
*   `src/json_builder.go`: Handles structuring I/O and trace information into usable JSON formats for persistence and reporting.

Detailed testing of the data handling, JSON structure conformity, external tool calls (e.g., image tools via `test_anthropic_image_tool_result.go`), and pipeline integrity is conducted within the provided `tests/` directory.