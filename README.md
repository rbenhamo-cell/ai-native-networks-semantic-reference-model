# AI-Native Networks Semantic Reference Model

Companion files for Appendix A of *Semantic and Cognitive Architecture of AI-Native Autonomous Networks* by Dr. Rephael Benhamo. The RDF/OWL models are written in Turtle. They let readers follow a network decision from the evidence that prompted it through the authority to act, the action performed, and the outcome observed.

## Files and appendix views

| File | Where to use it | What to inspect |
| --- | --- | --- |
| [Industrial_Control.ttl](./Industrial_Control.ttl) | Views 1–4, §§A.24.1–A.24.4 | Runtime Context, candidate assessment, three domain grants, execution, Assurance, learning eligibility, and the DecisionTrace for a coordinated service recovery. |
| [Industrial_Control_Shapes.ttl](./Industrial_Control_Shapes.ttl) | §A.21 | Selected SHACL constraints for the industrial-control example, including agreement between the candidate assessed and the candidate selected. |
| [PON_AppendixA_Aligned_Example.ttl](./PON_AppendixA_Aligned_Example.ttl) | View 5, §A.24.5 and §A.27 | A passive optical network (PON) cable cut and protection reroute. Follow the Broadband Forum–oriented resource model and TM Forum intent terms through to assurance of the restored path. |
| [Enterprise-5G-055_View6.ttl](./Enterprise-5G-055_View6.ttl) | View 6, §A.24.6 | The book’s running enterprise-service example, with an explicit class hierarchy and separate success and partial-failure traces. |

## Start with one decision in Protégé

1. Download the repository ZIP and extract it. In Protégé Desktop, choose **File → Open** and select `Industrial_Control.ttl`.
2. Open **Entities → Individuals** and locate `DecisionResult_001`. Its `arch:selectedCandidate` link identifies the coordinated recovery plan. Its `arch:basedOnEvaluation` link takes you to the assessment that supported the selection.
3. Open `ExecutionContract_001` and follow its three `arch:authorizedBy` links. Each grant identifies the action its domain authorized. Then open `OutcomeEvidence_001` to inspect what the service measurements showed after execution.

The recovery example illustrates why **Assurance** and **Prediction Validation** answer different questions. The plan predicted **16 ms** mean one-way delay. The service subsequently measured **16.8 ms**, below the **20 ms** latency Target. The Assurance Result also considers packet loss and session continuity. Prediction Validation compares the observation with the forecast. The **0.8 ms** error falls within the declared **1.0 ms** tolerance for this episode.

## Compare the Enterprise-5G-055 branches

Open `Enterprise-5G-055_View6.ttl` in Protégé. Under **Entities → Classes**, expand `owl:Thing` to inspect the class hierarchy. Under **Individuals**, locate `E5G-success` and `E5G-failure` and follow each trace’s `arch:tracesArtifact` links. Both branches reference `contract-31`. The success branch reaches `assure-08-success` with status `Achieved`. In the alternative branch, the transport reservation fails and the edge reservation is compensated. Its separate Assurance Result, `assure-08-failure`, records `NotAchieved` for the parent service commitment.

## Validate the industrial-control example

In a SHACL processor that supports SPARQL-based constraints, select `Industrial_Control.ttl` as the **data graph** and `Industrial_Control_Shapes.ttl` as the **shapes graph**, then run validation. The resulting report covers the constraints encoded in the shapes file. Section A.21 describes additional checks in prose.
