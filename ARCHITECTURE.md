# System Architecture and Workflow

This document describes the conceptual architecture and workflows for
**Smart Building Energy Optimizer**. Diagram components represent the
system design; they should be interpreted as implemented components only
when corresponding code and experiments are present.

## 1. High-Level System Architecture

``` mermaid
flowchart TD
    subgraph Sources[Data Sources]
        A[Smart meter readings]
        B[Energy datasets]
        C[Weather information]
        D[Occupancy and sensor data]
    end

    subgraph Pipeline[Data Pipeline]
        E[Data ingestion]
        F[Validation and cleaning]
        G[Feature preparation]
    end

    subgraph Analytics[Energy Analytics and AI]
        H[Consumption analysis]
        I[Demand forecasting]
        J[Anomaly detection]
        K[Appliance disaggregation / NILM]
    end

    subgraph Decision[Optimization and Output]
        L[Optimization logic]
        M[Recommendations or control decisions]
        N[Visualization and reporting]
    end

    A --> E
    B --> E
    C --> E
    D --> E
    E --> F
    F --> G
    G --> H
    G --> I
    G --> J
    G --> K
    H --> L
    I --> L
    J --> L
    K --> L
    L --> M
    M --> N
```

## 2. End-to-End Data Flow

``` mermaid
flowchart LR
    A[Energy and contextual data] --> B[Import or collect]
    B --> C[Clean and validate]
    C --> D[Transform and prepare features]
    D --> E[Analyze consumption]
    E --> F[Apply models and analytics]
    F --> G[Generate predictions and insights]
    G --> H[Evaluate optimization opportunities]
    H --> I[Present results]
```

### Flow description

1.  **Data collection:** Energy readings and other available data are
    collected or imported.
2.  **Validation:** Data quality is checked; missing, inconsistent, or
    invalid values are handled as appropriate.
3.  **Preprocessing:** Data is transformed into a format suitable for
    analysis and model input.
4.  **Analytics:** Consumption patterns and relevant characteristics are
    examined.
5.  **Model analysis:** Forecasting, anomaly detection, or NILM models
    are applied, depending on the implemented module.
6.  **Decision support:** Analytical outputs are used to evaluate
    optimization opportunities.
7.  **Output:** Results are summarized in reports, charts, or a
    dashboard, if implemented.

## 3. Appliance-Level Analysis / NILM Workflow

NILM (Non-Intrusive Load Monitoring) is an approach to estimating the
energy usage of individual appliances from a building's aggregate
electrical signal.

``` mermaid
flowchart TD
    A[Aggregate energy signal] --> B[Signal and data preprocessing]
    B --> C[Feature extraction or representation]
    C --> D[NILM model]
    D --> E[Appliance-level estimates]
    E --> F[Model evaluation]
    F --> G[Appliance consumption insights]
```

### Conceptual model workflow

``` mermaid
flowchart LR
    A[Prepared data] --> B[Model input]
    B --> C[Training or inference]
    C --> D[Predicted appliance consumption]
    D --> E[Compare against reference data]
    E --> F[Evaluation metrics]
```

The exact NILM architecture, model parameters, dataset, appliance
classes, and metrics must be documented based on the experiments
actually performed.

## 4. Optimization Workflow

``` mermaid
flowchart TD
    A[Energy analysis and model outputs] --> B[Identify inefficient or high-demand patterns]
    B --> C[Assess optimization opportunities]
    C --> D[Apply constraints and objectives]
    D --> E[Generate proposed strategy]
    E --> F[Estimate impact]
    F --> G[Report or control integration]
```

Optimization can be framed around objectives such as reducing energy
consumption, lowering cost, improving efficiency, or shifting demand.
Any automated control of HVAC, lighting, or other equipment requires the
appropriate implementation, safety checks, and authorization.

## 5. Logical Component Responsibilities

  Component          Responsibility
  ------------------ ------------------------------------------------------
  Data input         Collect or load energy and contextual data
  Data preparation   Validate, clean, and transform data
  Energy analytics   Analyze consumption trends and patterns
  Forecasting        Estimate future energy demand, if implemented
  Anomaly analysis   Identify abnormal patterns, if implemented
  NILM               Estimate appliance-level consumption, if implemented
  Optimization       Evaluate or generate energy-saving strategies
  Visualization      Present data, predictions, and insights

## 6. Implementation Mapping

Fill in this section as the repository implementation becomes finalized.

  Logical component         Implementation location
  ------------------------- ----------------------------------
  Data input                `Add actual file or folder path`
  Preprocessing             `Add actual file or folder path`
  Analytics / forecasting   `Add actual file or folder path`
  NILM                      `Add actual file or folder path`
  Optimization              `Add actual file or folder path`
  Visualization             `Add actual file or folder path`

## 7. Evaluation

Document experiments using the actual dataset and test methodology.
Useful metrics may include:

-   Forecasting: MAE, RMSE, and R², where appropriate.
-   Disaggregation: appliance-level error and task-appropriate
    classification or regression metrics.
-   Optimization: energy consumption or cost comparison before and after
    the evaluated strategy, under comparable conditions.

Report measured results only; distinguish simulated, experimental, and
real-world results clearly.
