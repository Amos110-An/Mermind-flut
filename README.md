%% Diagram Type: Flowchart, Top-to-Down
graph TD

    %% Define Node Styles for clarity
    classDef stepNode fill:#e6f3ff,stroke:#007bff,stroke-width:2px,font-weight:bold,color:#333;
    classDef dataNode fill:#f0fff0,stroke:#28a745,stroke-width:1px,color:#333;
    classDef modelNode fill:#fff8dc,stroke:#ffc107,stroke-width:1px,color:#333;
    classDef outputNode fill:#e0f7fa,stroke:#17a2b8,stroke-width:2px,font-weight:bold,color:#333;
    classDef phaseTitle fill:#f8f9fa,stroke:#6c757d,stroke-width:1px,font-size:14px;

    %% Phase 1: Virtual Microstructure Generation
    subgraph "Phase 1: Virtual Microstructure Generation (GAN-driven)"
        P1(<b>Step 1: Real Data Collection</b><br>SEM/micro-CT images & Experimental Properties) --> S1A[Input: Real Microstructure Images]:::dataNode
        S1A --> P2(<b>Step 2: GAN Model Training</b><br>Generator learns real image distribution) --> S2A[Output: Trained GAN Generator]:::modelNode
        S2A --> P3(<b>Step 3: Virtual Microstructure Synthesis</b><br>Generate large-scale, diverse virtual images) --> S3A[Output: Massive Virtual Image Dataset]:::dataNode
    end

    %% Phase 2: Property Prediction & Application
    subgraph "Phase 2: Property Prediction & Application (CNN-driven)"
        S3A --> P4(<b>Step 4: Property Labeling via Simulation</b><br>FEA/Micromechanics on each virtual image) --> S4A[Output: Virtual Labeled Dataset (Image-Property Pairs)]:::dataNode
        S4A --> P5(<b>Step 5: CNN Model Training</b><br>Learn Image-to-Property mapping) --> S5A[Output: Trained CNN Prediction Model]:::modelNode
        S5A --> P6(<b>Step 6: Model Validation & Application</b><br>Evaluate accuracy & Utilize for design) --> FinalApplication(<b>Applications:</b><br>- New Material Property Prediction<br>- Inverse Material Design<br>- Process Parameter Optimization)
    end

    %% Connections for the final application
    FinalApplication:::outputNode

    %% Apply styles to all process nodes and final application node
    P1, P2, P3, P4, P5, P6, FinalApplication{
        classDef processNode fill:#e6f3ff,stroke:#007bff,stroke-width:2px,font-weight:bold,color:#333;
    }

    class P1,P2,P3,P4,P5,P6 stepNode;
    class FinalApplication outputNode;
