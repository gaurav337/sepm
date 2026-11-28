# Software Engineering and Project Management (SEPM)
# Master Previous Year Exam Papers: Complete In-Depth Solutions & Theory Guide
**Course Code:** CSN-15101 | **Department:** Computer Science and Engineering  
**Institution:** Motilal Nehru National Institute of Technology (MNNIT) Allahabad  
**Course Instructor:** Dr. Komal Gupta  

---

## Pedagogical Structure of Every Question in this Guide
To ensure complete mastery for both beginners and exam toppers, every question across all examination papers is structured strictly into four components:
1. **The Question:** The verbatim examination question, marks allocated, and sub-parts.
2. **Deconstruction & Question Analysis (What is Being Asked?):**
   - Dissects the underlying objective of the examiner.
   - Highlights the core dimensions and technical rubrics required to score full marks.
   - Points out common pitfalls, partial misconceptions, and errors typical student answers make.
3. **In-Depth Foundational Theory (Zero-to-Expert Background):**
   - Assumes zero prior knowledge: Explains the topic from fundamental principles with extreme depth, pedagogical clarity, real-world analogies, and technical rigor.
   - Covers all definitions, theoretical models, architectural mechanics, and mathematical proofs.
4. **Model Exam Answer (The Perfect Answer to Write in the Exam):**
   - The exact, highly structured, presentation-perfect answer designed to achieve 100% marks under strict exam conditions.
   - Features formal definitions, bulleted points, comparison tables, clean ASCII/mermaid diagrams, step-by-step arithmetic with units, and explicit conclusions.

---

## Master Table of Contents
1. [Paper 1: Mid-Semester Examination 2024–2025](#paper-1-mid-semester-examination-20242025)
   - [Question 1: 21st-Century Software Engineering Challenges](#paper-1-question-1)
   - [Question 2: Requirements Traceability in SRS](#paper-1-question-2)
   - [Question 3: Necessity of White-Box vs. Black-Box Testing](#paper-1-question-3)
   - [Question 4: Software Verification vs. Validation](#paper-1-question-4)
   - [Question 5: Evolution from COCOMO 1 to COCOMO 2](#paper-1-question-5)
   - [Question 6: NextDate Calendar Problem (ECP & BVA)](#paper-1-question-6)
   - [Question 7: Factors Influencing SDLC Model Selection](#paper-1-question-7)
2. [Paper 2: End-Semester Examination 2024–2025](#paper-2-end-semester-examination-20242025)
   - [Question 1(a): Requirements Analysis vs. Specification](#paper-2-question-1a)
   - [Question 1(b): Pitfalls of Narrative Essay SRS](#paper-2-question-1b)
   - [Question 1(c): Software Design & Functional Independence](#paper-2-question-1c)
   - [Question 2(a): Principal Aim of Software Engineering](#paper-2-question-2a)
   - [Question 2(b): Advantages of Prototyping](#paper-2-question-2b)
   - [Question 2(c): Parnas's Principle of Faking the Rational Design Process (Waterfall Documentation)](#paper-2-question-2c)
   - [Question 2 [OR]: Risk Management, Rejuvenation & Reuse](#paper-2-question-2-or)
   - [Question 3(a): Testing Differentiations (Dev vs Regression, V&V, Static vs Dynamic)](#paper-2-question-3a)
   - [Question 3(b): Software Quality Models (McCall & ISO/IEC)](#paper-2-question-3b)
   - [Question 4(a): Drone System Search & Recovery SRS Defect Analysis & NFRs](#paper-2-question-4a)
   - [Question 4(b): Belady & Lehman Software Maintenance Effort Model](#paper-2-question-4b)
   - [Question 4(c): Annual Change Traffic (ACT) Life-Cycle Cost Calculation](#paper-2-question-4c)
   - [Question 5(a): 200 KLOC COCOMO 1 Semidetached Project Numerical](#paper-2-question-5a)
   - [Question 5(b): Program Graphs in Path Testing](#paper-2-question-5b)
   - [Question 5(c): Function Point Calculation Numerical](#paper-2-question-5c)
3. [Paper 3: Mid-Semester Examination 2025–2026](#paper-3-mid-semester-examination-20252026)
   - [Question 1: Software Characteristics, Program vs. Software & Prototyping](#paper-3-question-1)
   - [Question 2: Online Hostel Management DFD (Levels 0, 1, 2) & Use Case Diagram](#paper-3-question-2)
   - [Question 3: Software Project Planning & COCOMO 1 Model](#paper-3-question-3)
   - [Question 4: SRS Significance & IEEE 830-1993 Standard](#paper-3-question-4)
   - [Question 5: Top-Down vs. Bottom-Up Design & IEEE 1016-1998 SDD Standard](#paper-3-question-5)
   - [Question 6: Software Engineering Tools (Git & JIRA Deep Dive)](#paper-3-question-6)
4. [Paper 4: End-Semester Examination 2025–2026](#paper-4-end-semester-examination-20252026)
   - [Question 1: SE vs. SPM, System vs. Application Software & Spiral Model](#paper-4-question-1)
   - [Question 2: Online Railway E-Ticketing DFD (Levels 0, 1, 2) & UML Class/Sequence Diagrams](#paper-4-question-2)
   - [Question 3: COCOMO 1 Planning & 200 KLOC Numerical](#paper-4-question-3)
   - [Question 4: Importance of SRS & Complete IEEE 830-1993 Standard](#paper-4-question-4)
   - [Question 5: Software Design Framework, IEEE 1016 SDD, Cohesion & Coupling](#paper-4-question-5)
   - [Question 6: Software Metrics Taxonomy & Software vs. Hardware Reliability](#paper-4-question-6)
   - [Question 7: Path Testing, Triangle CFG & Quadratic Equation BVA Test Design](#paper-4-question-7)
   - [Question 8: Importance of Software Quality & ACT Maintenance Effort Numerical](#paper-4-question-8)
   - [Question 9: SE Application Areas & Professional Certifications (Microsoft, Java, ISO)](#paper-4-question-9)
   - [Question 10: SE Computer-Aided Software Engineering (CASE) Tools](#paper-4-question-10)

---

# Paper 1: Mid-Semester Examination 2024–2025
**Course Code:** CSN-15101 | **Course Name:** Software Engineering & Project Management  
**Programme:** B.Tech (Semester V, Computer Science & Engineering) | **Max Marks:** 25 | **Duration:** 90 Minutes  

---

### <a id="paper-1-question-1"></a>Question 1 [2 Marks]
> **Apart from the challenges of heterogeneity, business and social change, trust and security, identify other problems and challenges that software engineering is likely to face in the 21st century.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** The question evaluates whether you understand modern software engineering challenges beyond the classic three highlighted in Ian Sommerville's standard textbook (Heterogeneity, Business/Social Velocity, Trust/Security).
- **Key Dimensions Required:**
  - Explicitly identify at least 3 to 4 distinct modern software engineering challenges.
  - Explain the concrete technical and organizational reasons why traditional techniques fail for each.
  - Highlight the engineering consequences (architectural, environmental, operational, or legal).
- **Common Student Pitfalls:** Merely repeating cyber-attacks or cloud compatibility (which are subcategories of trust/security and heterogeneity), or giving non-technical buzzwords without naming software engineering impacts.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
In the 20th century, software engineering focused primarily on building standalone, monolithic desktop or localized client-server programs for well-defined business tasks. In the 21st century, computing has become pervasive, planetary, and autonomous. While Sommerville identified three primary challenges (Heterogeneity across hardware/OS, rapid Business/Social change demanding quick release cycles, and Trust/Security against malicious actors), software engineering has expanded into several new difficult frontiers:
1. **Cognitive Debt & Legacy System Modernization:**
   - Multi-billion dollar industries (banking core ledgers, air traffic control, nuclear reactors, railway signaling) depend on legacy software written 30–50 years ago in COBOL, Fortran, or archaic Ada.
   - The engineers who designed these architectures have retired or died. The code has undergone thousands of ad-hoc patches, destroying modularity.
   - *The Dilemma:* Replacing them from scratch is too costly and carries unacceptable business risk; yet maintaining them requires specialized skills that universities no longer teach, creating immense **cognitive debt**.
2. **Ultra-Large-Scale (ULS) Systems & Decentralized Consistency:**
   - Systems have grown from single server databases to planet-scale distributed networks with millions of microservices, edge devices, and billions of users (e.g., global cloud platforms, blockchain networks).
   - Under Eric Brewer's **CAP Theorem**, a distributed system can guarantee at most two out of Consistency, Availability, and Partition Tolerance. Managing eventual consistency, distributed consensus algorithms (Paxos, Raft), network latency, and cascading microservice failures represents an immense engineering hurdle.
3. **Engineering Probabilistic, Non-Deterministic AI/ML Systems:**
   - Classical software is deterministic: given an input $X$, execution of explicit procedural code guarantees output $Y$. Verification relies on asserting $f(X) == Y$.
   - Modern AI/ML-driven software incorporates deep neural networks whose internal behavior is governed by statistical weights. They are **probabilistic and opaque**.
   - *The Challenge:* How do we test, debug, verify, and maintain systems where edge cases are unpredictable, logic cannot be inspected line-by-line, and behavior shifts with new training data distributions?
4. **Green Software Engineering & Carbon-Aware Architecture:**
   - Datacenters now consume a non-trivial percentage of global electricity.
   - Software architecture directly dictates CPU instruction cycles, memory access patterns, and network traffic.
   - Engineers are now challenged to design **Energy-Aware Algorithms** that minimize power dissipation, carbon emissions, and battery drain in IoT/mobile devices without degrading service availability.
5. **Data Sovereignty, Privacy-by-Design & Algorithmic Ethics:**
   - Legislation worldwide (GDPR in Europe, HIPAA in healthcare, DPDP Act 2023 in India) mandates that data privacy, the "right to be forgotten", cryptographic auditability, and algorithm fairness be engineered into the core data models and APIs, rather than retrofitted as an afterthought.

#### 3. Model Exam Answer (To Write in Exam)

##### Modern Challenges of 21st-Century Software Engineering
Beyond the classical challenges of Heterogeneity, Business/Social Change, and Trust/Security, software engineering is confronted with five major contemporary challenges:

1. **Legacy Modernization & Cognitive Debt:**
   - Decades-old mission-critical systems (e.g., banking cores, railway interlocking) written in legacy languages (COBOL, Fortran) carry massive technical and cognitive debt.
   - *Core Problem:* Modifying them risks catastrophic outages due to lost architectural knowledge, while complete re-engineering is cost-prohibitive.

2. **Ultra-Large-Scale (ULS) Concurrency & Eventual Consistency:**
   - Modern architectures consist of thousands of geo-distributed, containerized microservices operating under the CAP theorem.
   - *Core Problem:* Guaranteeing data consistency, fault isolation, and low latency across distributed networks subject to unpredictable partitioning and cascading failures.

3. **Engineering Probabilistic & Non-Deterministic AI/ML Software:**
   - Transition from deterministic procedural code ($Code + Data = Output$) to statistical, data-trained machine learning models ($Data + Output = Model$).
   - *Core Problem:* Classical verification, unit testing, and boundary-value techniques fail on probabilistic neural models whose internal decision-making is a black box, making safety certification difficult.

4. **Green Computing & Energy-Aware Software Design:**
   - Escalating power demands of hyper-scale cloud datacenters and resource-constrained edge/IoT devices.
   - *Core Problem:* Optimizing algorithms, database queries, and caching architectures specifically for energy efficiency, carbon footprint reduction, and battery conservation.

5. **Data Sovereignty, Privacy-by-Design & Legal Compliance:**
   - Statutory compliance mandates (e.g., GDPR, DPDP Act 2023) enforcing user data rights, cryptographic audit trails, and algorithmic non-bias.
   - *Core Problem:* Designing software architectures that natively enforce strict data isolation, purpose-limited data storage, and automated user-deletion workflows.

---

### <a id="paper-1-question-2"></a>Question 2 [2 Marks]
> **What do you understand by traceability in the context of software requirements specification? How is traceability achieved? Identify at least two important benefits of having traceability among development artifacts.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** The question evaluates whether you understand how requirements maintain integrity across the SDLC and how traceability connects disparate artifacts (SRS, SDD, Code, Tests).
- **Key Dimensions Required:**
  - Formal definition of **Requirements Traceability** (bidirectional navigation).
  - Concrete mechanism of how traceability is operationalized (unique tagging, Requirements Traceability Matrix - RTM, tool integration).
  - Explicit explanation of at least two concrete benefits.
- **Common Student Pitfalls:** Merely stating "it tracks requirements" without explaining the **forward** and **backward** directions, or failing to name the **RTM** structure.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
In software development, artifacts are created sequentially:  
$$	ext{User Need / RFP} \longrightarrow 	ext{SRS Requirement} \longrightarrow 	ext{SDD Architectural Component} \longrightarrow 	ext{Source Code Class} \longrightarrow 	ext{Test Case}$$  
If a developer writes code that does not correspond to any user need, that code is unauthorized waste (**gold-plating**). If a user need is documented but never implemented or tested, the system is incomplete.
- **The Two Core Directions of Traceability:**
  1. **Backward Traceability (Origin & Justification):**
     - Links an artifact back to its predecessor.
     - *Code/Test $	o$ Requirement $	o$ Business Need / Regulation.*
     - Answers: *"Why does this line of code exist? Who requested it? What business goal does it satisfy?"*
  2. **Forward Traceability (Completeness & Verification):**
     - Links an artifact forward to its downstream successors.
     - *Business Need $	o$ Requirement $	o$ Design Component $	o$ Code File $	o$ Test Case.*
     - Answers: *"Where is this requirement designed, where is it implemented in code, and what test cases prove it works?"*
- **Bidirectional Traceability:** Enables an engineer to start at any artifact (e.g., a failing test case in CI) and trace both backward to the originating requirement and forward to affected modules.
- **The Requirements Traceability Matrix (RTM):**
  A formal engineering grid that cross-references requirements against design modules, code files, and test case IDs.

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Definition of Requirements Traceability
Requirements Traceability is the ability to follow and audit the complete life of a requirement in both **forward** and **backward** directions across all lifecycle phases—from its originating stakeholder need, through architectural design and source code implementation, to its validating test cases and operational release.

```
[ Stakeholder Need ] ◄── (Backward) ──► [ SRS Requirement ] ◄── (Forward) ──► [ Design / Code / Test Case ]
```

##### 2. How Traceability is Achieved
1. **Hierarchical Tagging Scheme:** Every work product item is assigned a permanent, structured unique ID (e.g., User Need: `NEED-01`, Functional Req: `FR-101`, Design Module: `MOD-PAY`, Test Case: `TC-501`).
2. **Requirements Traceability Matrix (RTM):** Maintaining a living matrix mapping the relationships between artifacts:
   | Need ID | SRS Requirement ID | Design Module ID | Source Code File | Test Case ID | Status |
   | :---: | :---: | :---: | :---: | :---: | :---: |
   | `ND-01` | `FR-AUTH-01` | `MOD-SEC-01` | `auth_service.py` | `TC-SEC-101` | Passed |
3. **Automated Tool Integration:** Enforcing requirement tags in version control commit messages (e.g., Git commits referencing JIRA ticket numbers) and linking test scripts in automated CI pipelines.

##### 3. Two Key Benefits of Traceability
1. **Accurate Change-Impact Analysis:** When a customer changes a requirement or an external API updates, the RTM enables engineers to immediately identify every affected design module, code function, and test case, preventing unexpected regression bugs and allowing precise cost/schedule re-estimation.
2. **Verification of Completeness & Elimination of Gold-Plating:**
   - Ensures zero feature gaps: Any requirement without a mapped test case highlights an unverified feature.
   - Prevents gold-plating: Any code module or feature that cannot be traced backward to an approved stakeholder need is flagged as unauthorized overhead.

---

### <a id="paper-1-question-3"></a>Question 3 [4 Marks]
> **Is white-box testing really necessary? Can't we write the code and simply test the software using black-box testing techniques? Discuss.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** The question deliberately challenges the necessity of structural (white-box) testing, prompting the student to defend why external behavioral verification (black-box) is structurally insufficient on its own.
- **Key Dimensions Required:**
  - Clear and definitive stance: **NO, software cannot be tested using black-box techniques alone; white-box testing is indispensable.**
  - Analysis of black-box testing's blind spots (unexercised logic, hidden backdoors, exception handling).
  - Concrete technical capabilities unique to white-box testing (branch coverage, condition coverage, path execution, dead code elimination).
  - Concrete code example showing a defect invisible to black-box testing but caught by white-box testing.
- **Common Student Pitfalls:** Agreeing with the premise (saying black-box is enough for the user), or simply defining both techniques without addressing why one cannot replace the other.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Black-Box Testing (Specification-Based):**
  - Treats code as an opaque box. Test cases are derived entirely from the SRS.
  - *Strengths:* Tests from the user's perspective; detects missing requirements; programming-language independent.
  - *Fatal Flaw:* It is completely blind to how the code is internally implemented!
- **Why Black-Box Alone Fails Dangerously:**
  1. *Exhaustive Input Testing is Impossible:* A function taking two 32-bit numbers has $2^{64}$ combinations. Black-box testing samples a few representative inputs. If an internal arithmetic flaw exists on a non-tested input, black-box testing will never encounter it.
  2. *Hidden / Malicious Code Paths (Backdoors & Easter Eggs):* If a developer writes an unauthorized backdoor (`if (username == "master_override") grantAdmin();`), this logic is absent from the SRS. No black-box tester will ever think to input `master_override`. The backdoor ships straight into production!
  3. *Defensive & Exception Handling Logic:* Up to 40% of robust industrial code consists of defensive checks: null pointer validation, network timeouts, database connection retries, and buffer boundary assertions. In normal operational tests, these paths never execute. If an exception handler contains a syntax bug or memory leak, only white-box tests that intentionally inject internal faults will exercise it.
  4. *Dead Code & Optimization Waste:* Unreachable code branches cannot be seen or eliminated without structural white-box analysis.

#### 3. Model Exam Answer (To Write in Exam)

##### Direct Stance
**No, software cannot be adequately tested using black-box testing techniques alone. White-box testing is indispensable and irreplaceable.** While black-box testing confirms that software conforms to external user specifications, it possesses fundamental architectural blind spots that make relying on it alone dangerous.

##### Critical Blind Spots of Relying Exclusively on Black-Box Testing
1. **Inability to Detect Unauthorized or Malicious Code Paths (Backdoors):**
   - Black-box test cases are derived strictly from documented requirements in the SRS. If a developer accidentally or maliciously introduces logic not specified in the SRS, black-box testing will never execute it.
   - *Example:*
     ```c
     int authenticateUser(char *user, char *pass) {
         if (strcmp(user, "super_backdoor") == 0) // Not in SRS!
             return ACCESS_GRANTED;               // Black-box tests NEVER catch this!
         return verifyCredentials(user, pass);
     }
     ```
2. **Defensive Logic and Exception Handlers Remain Unexercised:**
   - Industrial software contains extensive defensive logic (memory exhaustion catches, network retry blocks, database failovers).
   - Black-box tests driving normal workflows never trigger these catastrophic edge paths. If an exception handler has a bug (e.g., null pointer dereference), it will crash in production the moment a real hardware glitch occurs.
3. **Combinatorial Input Impossibility vs. Structural Path Adequacy:**
   - Black-box testing samples input partitions, but cannot verify internal branch decisions.
   - Two distinct internal computational paths may coincidentally yield the same external output for sampled inputs, concealing an internal state corruption or arithmetic overflow.

##### Concrete Code Counterexample
Consider a banking discount function:
```c
float applyDiscount(float amount, int customerType) {
    float discount = 0.0;
    if (customerType == 1) { // Standard Customer
        if (amount > 10000)
            discount = 0.05 * amount;
    } else {                 // Premium Customer
        discount = 0.10 * amount;
        // BUG: Developer forgot: if (amount > 10000) for Premium!
    }
    logTransaction();
    return discount;
}
```
- A black-box tester designing tests for Standard Customers with amount = ₹5,000 and ₹15,000 observes expected outputs and concludes the code is correct.
- **White-Box Testing (Control Flow Graph & Branch Analysis)** analyzes the predicate decisions, determines Cyclomatic Complexity $V(G) = 3$, forces execution of all independent basis paths, and instantly reveals that Premium Customers receive discounts even on ₹10 transactions, catching the defect immediately.

##### Conclusion
- Black-box testing verifies: *"Are we satisfying the user's documented requirements?"*
- White-box testing verifies: *"Is the internal program execution structurally sound, safe, and free from hidden flaws?"*
- Both are mandatory (Unit testing requires White-Box; Acceptance testing requires Black-Box).

---

### <a id="paper-1-question-4"></a>Question 4 [2 Marks]
> **Distinguish between software verification and software validation. When during the software life cycle are verification and validation performed? Can one be used in place of the other?**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Tests your grasp of the fundamental quality engineering definitions (Barry Boehm's questions), their chronological execution across the SDLC (referencing the V-Model), and their strict non-substitutability.
- **Key Dimensions Required:**
  - Clear differentiation (Core definition, guiding questions, static vs. dynamic nature, methods).
  - Chronological mapping across the SDLC.
  - Clear answer and technical reasoning for *"Can one be used in place of the other?"*
- **Common Student Pitfalls:** Claiming verification only happens at the start and validation only at the end without showing that both occur across the V-Model, or failing to state Boehm's classic definitions.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Barry Boehm's Distinction (1981):**
  - **Verification:** *"Are we building the product right?"*  
    Focuses on whether work products conform to specifications, standards, and phase inputs.
  - **Validation:** *"Are we building the right product?"*  
    Focuses on whether the running software fulfills the customer's actual operational needs.
- **Static vs. Dynamic:**
  - Verification is **Static** (evaluating documents, designs, and code without running them).
  - Validation is **Dynamic** (running compiled code with real inputs to evaluate behavior).
- **The Non-Substitutability Principle:**
  - A team can produce a 100% verified system: the code is clean, fully commented, has 0 linter errors, passes all unit tests, and matches the SRS to the letter. However, the SRS writer misunderstood the customer's business! The software is verified, but completely invalid (wrong product).
  - Conversely, a program may produce the expected output during a client demo (superficial validation), but internally contain severe architectural flaws, security holes, and memory leaks that will crash under enterprise load (verification failure).

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Distinguishing Verification and Validation
| Feature | Software Verification | Software Validation |
| :--- | :--- | :--- |
| **Guiding Question** | *"Are we building the product right?"* (Boehm) | *"Are we building the right product?"* (Boehm) |
| **Execution Mode** | **Static Testing:** Examines work products without executing code. | **Dynamic Testing:** Executes compiled software on a processor with test inputs. |
| **Primary Objective** | Evaluates conformance to standards, phase inputs, and structural rules. | Evaluates conformance to actual stakeholder needs and operational purpose. |
| **Techniques** | Formal Inspections, Walkthroughs, Audits, Static Code Analysis, Linting. | Unit Testing, Integration Testing, System Testing, Acceptance Testing (UAT). |
| **Target Artifacts** | SRS, Architecture Design (SDD), Test Plans, Source Code syntax. | Executable binaries, integrated builds, live deployed platforms. |

##### 2. When During the Lifecycle are They Performed?
Under the **V-Model**, verification and validation are performed throughout the lifecycle:
- **Verification** is performed continuously during all early and intermediate development phases:
  - Requirements Phase: Reviewing and inspecting the SRS.
  - Design Phase: Walkthroughs of the SDD and architectural diagrams.
  - Coding Phase: Static analysis and peer code reviews.
- **Validation** is performed as soon as executable code units exist:
  - Unit Validation $	o$ Subsystem Integration Testing $	o$ System Testing $	o$ User Acceptance Testing (UAT) prior to deployment.

##### 3. Can One Be Used in Place of the Other?
**ABSOLUTELY NOT. They are strictly complementary and non-substitutable.**
- A system can be perfectly verified (built strictly according to specification with zero defects) and yet be completely invalid because the specification solved the wrong problem.
- Conversely, a prototype might satisfy dynamic validation during a demo but be an unmaintainable, insecure spaghetti codebase (failing verification). Both are required to deliver reliable software.

---

### <a id="paper-1-question-5"></a>Question 5 [6 Marks]
> **Briefly discuss the important ways in which the different characteristics of software development projects have changed over the last two or three decades. Point out how these changes have made the original COCOMO model difficult to use. Explain the main differences between the original COCOMO estimation model and the COCOMO 2 estimation model. Briefly discuss COCOMO 2 model.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Comprehensive 6-mark question on the evolution of software cost estimation models from 1981 (COCOMO 1) to 2000 (COCOMO II).
- **Four Required Deliverables:**
  1. *Project Evolution:* Key technical and architectural changes in software development over the last 20–30 years.
  2. *COCOMO 1 Breakdown:* Specific reasons why COCOMO 1 became difficult to apply to modern software.
  3. *COCOMO 1 vs. COCOMO 2 Comparison Table:* Clear, multidimensional differentiation.
  4. *COCOMO 2 Model Discussion:* Sizing metrics, 3-stage progressive architecture, 5 scale factors ($B$), and modern effort multipliers.
- **Common Student Pitfalls:** Providing only historical commentary without giving the mathematical equations, or forgetting to explain the dynamic scale factor exponent $B$.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **COCOMO '81 (Boehm):** Empirical model derived from 63 Waterfall projects. Sizing relied exclusively on Delivered Source Lines of Code (KDLOC). It assumed every line of code was hand-crafted by developers in procedural languages.
- **The Modern Reality Shift:**
  - *Component Reuse & COTS:* Applications assemble pre-existing frameworks and cloud services. Writing 100 lines of glue code can integrate a 500,000-line database.
  - *Prototyping & Iterative Lifecycles:* Teams do not freeze requirements upfront; sizing in KLOC at inception is mathematically impossible.
  - *Diseconomy of Scale Exponent:* COCOMO 1 hardcoded fixed exponents ($b = 1.05, 1.12, 1.20$). However, modern teams utilizing SEI CMM Level 4/5 practices, modular microservices, and automated CI/CD do not suffer the same communication diseconomy of scale!
- **COCOMO II Formulation:**
  $$	ext{Effort (PM)} = A 	imes (	ext{Size})^B 	imes \prod_{i=1}^{17} EM_i$$
  $$	ext{Scale Factor Exponent: } B = 0.91 + 0.01 \sum_{j=1}^{5} SF_j$$
  Where the 5 Scale Factors are: Precedentedness (PREC), Development Flexibility (FLEX), Architecture/Risk Resolution (RESL), Team Cohesion (TEAM), and Process Maturity (PMAT).

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Ways Software Project Characteristics Have Changed Over 2–3 Decades
1. **Transition from Custom Coding to Massive Reuse & COTS:** Systems are no longer custom-written from scratch; developers integrate open-source libraries, COTS components, and cloud APIs, writing minimal "glue code".
2. **Shift from Procedural to Object-Oriented & Microservice Architectures:** Shift from monolithic sequential routines to encapsulated, loosely coupled components and distributed services.
3. **Adoption of Iterative, Agile & Spiral Lifecycles:** Continuous prototyping, two-week sprint cycles, and emergent requirements replaced sequential Waterfall upfront specification.
4. **Use of 4GL Tools, Visual IDEs & Automated Code Generation:** Rapid application scaffolding and visual UI builders drastically reduced the manual coding lines needed per functional feature.

##### 2. Why These Changes Made Original COCOMO 1 Difficult to Use
- **LOC Measurement Distortions:** An engineer integrating a 50,000-line library by writing 50 lines of configuration script causes COCOMO 1 to either underestimate effort (counting only 50 LOC) or massively overestimate effort (counting 50,050 LOC).
- **Impossible to Size at Inception:** COCOMO 1 requires delivered KLOC as input. In iterative/prototyping lifecycles, lines of code cannot be known during early requirements.
- **Rigid Diseconomy of Scale Exponents:** COCOMO 1 fixed exponents ($1.05, 1.12, 1.20$) assuming fixed communication overhead, unable to account for modern process maturity (SEI CMM/CMMI) which significantly reduces diseconomies of scale.

##### 3. Main Differences: COCOMO 1 vs. COCOMO 2
| Dimension | COCOMO 1 (1981) | COCOMO 2 (2000) |
| :--- | :--- | :--- |
| **Development Lifecycle** | Strictly Waterfall. | Iterative, Prototyping, Agile, and Spiral models. |
| **Size Metrics** | Only Delivered Source Lines of Code (KLOC). | Object Points, Function Points, and Source Lines of Code (SLOC). |
| **Model Structure** | 3 Static Levels (Basic, Intermediate, Detailed). | 3 Progressive Sub-models matching project stages (App Composition, Early Design, Post-Architecture). |
| **Exponent $B$** | Fixed constant based on mode ($1.05, 1.12, 1.20$). | **Dynamically computed exponent ($B$)** derived from 5 process Scale Factors. |
| **Cost Drivers** | 15 Effort Multipliers. | 17 Post-Architecture Cost Drivers reflecting modern tools and distributed teams. |

##### 4. Discussion of the COCOMO 2 Model Architecture
COCOMO 2 provides three progressive estimation models aligned with project maturity:

```
[ Early Prototyping ] ─────► 1. Application Composition Model (Sizing via Object Points)
            │
            ▼
[ Architecture Exploration ] 2. Early Design Model (Sizing via Unadjusted Function Points)
            │
            ▼
[ Detailed Construction ] ──► 3. Post-Architecture Model (Sizing via KSLOC / Adjusted FP)
```

1. **Application Composition Model:**
   - Used during early GUI prototyping; sizes software using **Object Points** (counts of screens, reports, and 3GL modules), adjusted for developer experience and CASE tool support.
2. **Early Design Model:**
   - Used before the system architecture is frozen. Sizing uses **Unadjusted Function Points (UFP)** converted to equivalent KSLOC, evaluated with 7 coarse-grained cost drivers.
3. **Post-Architecture Model:**
   - The detailed engineering estimation model used once architecture is baselined:
     $$	ext{Effort (PM)} = 2.94 	imes (	ext{KSLOC})^B 	imes \prod_{i=1}^{17} EM_i$$
   - **The Dynamic Exponent ($B$):**
     $$B = 0.91 + 0.01 \sum_{j=1}^{5} SF_j$$
     Where the **5 Scale Factors ($SF_j$, rated 0 to 5)** are:
     1. *PREC (Precedentedness):* How novel the project is to the organization.
     2. *FLEX (Development Flexibility):* Degree of contractual/regulatory freedom.
     3. *RESL (Architecture / Risk Resolution):* Thoroughness of risk analysis.
     4. *TEAM (Team Cohesion):* Shared collaboration and cross-functional harmony.
     5. *PMAT (Process Maturity):* Organization's SEI CMM/CMMI maturity level.
   *(When an organization exhibits high process maturity and team cohesion, $\sum SF$ drops, bringing $B < 1.0$, achieving an economy of scale!).*

---

### <a id="paper-1-question-6"></a>Question 6 [6 Marks]
> **Consider the program for the determination of next date in a calendar. Its input is a triple of day, month and year with the following range:**
> $$1 \le 	ext{month} \le 12$$
> $$1 \le 	ext{day} \le 31$$
> $$1900 < 	ext{year} \le 2058$$
> **The possible outputs would be Next date or invalid date. Design boundary value test cases and identify equivalence class test cases for output and input domain.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** The NextDate problem is a classic software testing problem that evaluates your ability to handle complex relational dependencies (days in months, leap year rules, month/year rollovers) using formal test design techniques.
- **Three Deliverables Required:**
  1. *Equivalence Class Partitioning (ECP) for Input Domain:* Valid and invalid classes for Day, Month, and Year.
  2. *Equivalence Class Partitioning (ECP) for Output Domain:* Distinct functional output categories.
  3. *Boundary Value Analysis (BVA) Test Suite:* Systematic derivation of boundary test cases testing boundary values ($min, min+, nom, max-, max$) and relational boundaries.
- **Common Student Pitfalls:** Treating variables independently without considering that Day 31 is valid for January but invalid for April and February, or ignoring the leap year calculation for February 28/29.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Leap Year Rule:**
  $$	ext{IsLeapYear}(y) = (y \pmod 4 == 0 \land y \pmod{100} 
e 0) \lor (y \pmod{400} == 0)$$
  In our range $1901 \le y \le 2058$: 1904, 2000, 2004, 2024 are leap years; 1900 is outside range ($y > 1900$).
- **Month Length Classifications:**
  - 31-day months: January (1), March (3), May (5), July (7), August (8), October (10), December (12).
  - 30-day months: April (4), June (6), September (9), November (11).
  - February (2): 28 days (non-leap) or 29 days (leap).

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Equivalence Class Partitioning (Input Domain)

###### A. Month Input Partitions:
- $M_1 = \{	ext{month} \mid 1 \le 	ext{month} \le 12\}$ (Valid)
- $M_2 = \{	ext{month} \mid 	ext{month} < 1\}$ (Invalid: e.g., 0)
- $M_3 = \{	ext{month} \mid 	ext{month} > 12\}$ (Invalid: e.g., 13)

###### B. Year Input Partitions (Range: $1901 \le 	ext{year} \le 2058$):
- $Y_1 = \{	ext{year} \mid 1901 \le 	ext{year} \le 2058 \land 	ext{year is leap year}\}$ (Valid Leap: e.g., 2000, 2024)
- $Y_2 = \{	ext{year} \mid 1901 \le 	ext{year} \le 2058 \land 	ext{year is common year}\}$ (Valid Common: e.g., 2023)
- $Y_3 = \{	ext{year} \mid 	ext{year} \le 1900\}$ (Invalid: e.g., 1900, 1899)
- $Y_4 = \{	ext{year} \mid 	ext{year} > 2058\}$ (Invalid: e.g., 2059)

###### C. Day Input Partitions (Accounting for Month Dependencies):
- $D_1 = \{1 \le 	ext{day} \le 27\}$ (Valid for all months and years)
- $D_2 = \{	ext{day} = 28 \mid 	ext{month} = 2, 	ext{year} \in 	ext{common year}\}$ (Valid: Last day of Feb in common year)
- $D_3 = \{	ext{day} = 29 \mid 	ext{month} = 2, 	ext{year} \in 	ext{leap year}\}$ (Valid: Leap day)
- $D_4 = \{	ext{day} = 29 \mid 	ext{month} = 2, 	ext{year} \in 	ext{common year}\}$ (Invalid: Feb 29 in common year)
- $D_5 = \{	ext{day} = 30 \mid 	ext{month} \in \{4, 6, 9, 11\}\}$ (Valid: Last day of 30-day month)
- $D_6 = \{	ext{day} = 30 \mid 	ext{month} = 2\}$ (Invalid: Feb 30 does not exist)
- $D_7 = \{	ext{day} = 31 \mid 	ext{month} \in \{1, 3, 5, 7, 8, 10, 12\}\}$ (Valid: Last day of 31-day month)
- $D_8 = \{	ext{day} = 31 \mid 	ext{month} \in \{2, 4, 6, 9, 11\}\}$ (Invalid: 31st on 30-day month or Feb)
- $D_9 = \{	ext{day} < 1\}$ (Invalid: e.g., 0)
- $D_{10} = \{	ext{day} > 31\}$ (Invalid: e.g., 32)

---

##### 2. Equivalence Class Partitioning (Output Domain)
1. **$O_1$ (Normal Day Increment):** Day advances by 1; Month and Year unchanged ($d+1, m, y$).  
   *Example:* Input $(15, 6, 2020) \implies (16, 6, 2020)$.
2. **$O_2$ (Month Rollover):** Day resets to 1; Month advances by 1 ($1, m+1, y$).  
   *Example:* Input $(30, 4, 2020) \implies (1, 5, 2020)$.
3. **$O_3$ (Year Rollover):** Day resets to 1; Month resets to 1; Year advances by 1 ($1, 1, y+1$).  
   *Example:* Input $(31, 12, 2020) \implies (1, 1, 2021)$.
4. **$O_4$ (Leap Day Rollover):**  
   - Feb 28 advances to Feb 29 in leap year: Input $(28, 2, 2024) \implies (29, 2, 2024)$.  
   - Feb 29 advances to March 1 in leap year: Input $(29, 2, 2024) \implies (1, 3, 2024)$.
5. **$O_5$ (Invalid Date Error):** Output string `"Invalid Date"`.  
   *Example:* Input $(31, 4, 2020) \implies 	ext{"Invalid Date"}$.

---

##### 3. Boundary Value Analysis (BVA) Test Suite
Applying Single-Fault BVA ($min, min+, nom, max-, max$) across input ranges and critical relational date boundaries:

| Test Case ID | Day | Month | Year | Boundary Condition Tested | Expected Output |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **TC-01** | **1** | 6 | 2000 | Min valid Day ($min$) | 2/6/2000 |
| **TC-02** | **2** | 6 | 2000 | Just above min Day ($min+$) | 3/6/2000 |
| **TC-03** | **30** | 6 | 2000 | Max Day for June (30-day boundary) | 1/7/2000 (Month rollover) |
| **TC-04** | **31** | 6 | 2000 | Exceeds June days ($max+$ for June) | **Invalid Date** |
| **TC-05** | **0** | 6 | 2000 | Below min Day ($min-$) | **Invalid Date** |
| **TC-06** | **32** | 6 | 2000 | Above max Day ($max+$) | **Invalid Date** |
| **TC-07** | 15 | **1** | 2000 | Min valid Month ($min$) | 16/1/2000 |
| **TC-08** | 15 | **2** | 2000 | Just above min Month ($min+$) | 16/2/2000 |
| **TC-09** | 15 | **11** | 2000 | Just below max Month ($max-$) | 16/11/2000 |
| **TC-10** | 15 | **12** | 2000 | Max valid Month ($max$) | 16/12/2000 |
| **TC-11** | 15 | **0** | 2000 | Below min Month ($min-$) | **Invalid Date** |
| **TC-12** | 15 | **13** | 2000 | Above max Month ($max+$) | **Invalid Date** |
| **TC-13** | 15 | 6 | **1901** | Min valid Year ($min$) | 16/6/1901 |
| **TC-14** | 15 | 6 | **1902** | Just above min Year ($min+$) | 16/6/1902 |
| **TC-15** | 15 | 6 | **2057** | Just below max Year ($max-$) | 16/6/2057 |
| **TC-16** | 15 | 6 | **2058** | Max valid Year ($max$) | 16/6/2058 |
| **TC-17** | 15 | 6 | **1900** | Strict inequality boundary ($y > 1900$) | **Invalid Date** |
| **TC-18** | 15 | 6 | **2059** | Above max Year ($max+$) | **Invalid Date** |
| **TC-19** | **28** | **2** | **2024** | Feb 28 in Leap Year ($2024 \pmod 4 == 0$) | 29/2/2024 |
| **TC-20** | **29** | **2** | **2024** | Feb 29 in Leap Year | 1/3/2024 (Month rollover) |
| **TC-21** | **28** | **2** | **2023** | Feb 28 in Common Year (Non-leap) | 1/3/2023 (Month rollover) |
| **TC-22** | **29** | **2** | **2023** | Feb 29 in Common Year (Invalid leap day) | **Invalid Date** |
| **TC-23** | **31** | **12** | **2020** | Year Rollover Boundary | 1/1/2021 |
| **TC-24** | **31** | **12** | **2058** | Max Year Rollover Boundary ($y+1 > 2058$) | **Invalid Date / Out of Scope** |

---

### <a id="paper-1-question-7"></a>Question 7 [3 Marks]
> **Explain how the characteristics of the product, the development team, and the customer influence the selection of an appropriate SDLC model for a software project.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates your understanding of software project management decision frameworks.
- **Three Core Drivers Required:**
  - Product Characteristics (Size, complexity, criticality, volatility).
  - Development Team Characteristics (Experience, size, distribution, domain expertise).
  - Customer Characteristics (Availability, contractual framework, domain clarity).
- **Common Student Pitfalls:** Listing SDLC models without linking them to the specific characteristics of product, team, and customer.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
Choosing an SDLC model is an engineering optimization problem:
- **Product:** A flight control system requires formal proof, static verification, and strict phase containment $\implies$ **V-Model**. A social media mobile app requires weekly feature updates and rapid user feedback $\implies$ **Agile (Scrum)**.
- **Team:** Agile requires self-organizing, highly experienced engineers. Junior or subcontracted teams without close collaboration fail under Agile and require the formal architectural gates and specifications of **Iterative Waterfall**.
- **Customer:** Scrum mandates weekly reviews and active collaboration. If the customer is an external government agency signing a fixed-price contract with zero availability during development, **Waterfall / Incremental** is mandatory.

#### 3. Model Exam Answer (To Write in Exam)

##### Process Model Selection Framework
The selection of an appropriate SDLC model depends on three interdependent project drivers: Product, Team, and Customer.

```
       [ PRODUCT ]                     [ TEAM ]                    [ CUSTOMER ]
  • Criticality & Safety          • Experience & Maturity       • Availability & Presence
  • Requirement Stability         • Team Size & Colocation      • Contractual Flexibility
  • Novelty & Tech Risk           • Process Discipline          • Domain Sophistication
              │                               │                             │
              └───────────────────────┬───────┴─────────────────────────────┘
                                      ▼
                       [ OPTIMAL SDLC MODEL SELECTION ]
                   (Waterfall / V-Model / Spiral / RAD / Agile)
```

##### 1. Influence of Product Characteristics
- **Requirement Stability:** Well-understood, stable requirements suit **Classical or Iterative Waterfall**. Highly dynamic, volatile requirements mandate **Agile (Scrum)**.
- **Criticality and Safety:** High-assurance, life-critical systems (medical, aerospace, railway signaling) demand formal verification, traceability, and comprehensive documentation $\implies$ **V-Model or Spiral Model**.
- **Technical Novelty and Risk:** Projects involving unproven architectures, novel algorithms, or high uncertainty require risk-driven iterative prototyping $\implies$ **Spiral Model**.
- **Modularity:** Applications that can be decomposed into independent functional GUI components fit **RAD**.

##### 2. Influence of Development Team Characteristics
- **Experience and Technical Competence:**
  - Highly skilled, senior, cross-functional teams capable of autonomous decision-making excel under **Agile (Scrum/XP)**.
  - Inexperienced teams, junior developers, or high-turnover teams need structured phase gates, explicit documentation, and clear architectural handoffs $\implies$ **Iterative Waterfall**.
- **Team Size and Distribution:**
  - Small, co-located teams ($5 	ext{ to } 9$ members) thrive on daily standups and minimal documentation in **Scrum**.
  - Large teams (50+ developers) distributed across multiple time zones require formal interface definitions and milestone baselines $\implies$ **Incremental / Staged Delivery Model**.

##### 3. Influence of Customer Characteristics
- **Customer Availability & Collaboration:**
  - Customers available for weekly demos, backlog grooming, and daily feedback suit **Agile**.
  - Customers accessible only during initial contracting and final acceptance require milestone-driven models $\implies$ **Waterfall or Incremental**.
- **Contractual & Commercial Relationship:**
  - Fixed-price, fixed-scope tenders mandate upfront frozen specifications $\implies$ **Waterfall / V-Model**.
  - Value-driven commercial products with flexible scope favor **Agile / RAD**.

---

# Paper 2: End-Semester Examination 2024–2025
**Course Code:** CSN-15101 | **Course Name:** Software Engineering & Project Management  
**Programme:** B.Tech (Semester V, Computer Science & Engineering) | **Max Marks:** 50 | **Duration:** 180 Minutes  

---

### <a id="paper-2-question-1a"></a>Question 1(a) [3 Marks]
> **What is the difference between requirements analysis and specification? What are the important activities that are carried out during requirements analysis and specification phase? What is the final outcome of the requirements analysis and specification phase?**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates your understanding of the boundary between analyzing raw user needs (Analysis) and formally documenting them into a contractual artifact (Specification).
- **Three Concrete Sub-Parts Required:**
  1. *Core Differences:* Clear tabular distinction between Analysis and Specification.
  2. *Activities Carried Out:* Structured breakdown of activities during Analysis vs. Specification.
  3. *Final Outcome:* The formal end product produced by this phase (the SRS).

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
Requirements Engineering is divided into two intimately linked sub-phases:
- **Requirements Analysis (Problem Domain Discovery):**
  - Focuses on discovering contradictions, missing information, ambiguities, and feasibility constraints in raw user requests.
  - Involves building conceptual models (Data Flow Diagrams, Entity-Relationship Models, Use Case Models) to understand the *problem structure*.
  - Negotiates conflicting stakeholder priorities (e.g., Marketing wants 100 features; Finance caps budget at ₹50 lakh).
- **Requirements Specification (Solution Contract Formulation):**
  - Focuses on translating the refined understanding into an unambiguous, formal, and verifiable document: the **Software Requirements Specification (SRS)** conforming to standards like IEEE 830-1993.
  - Focuses on communication, contractual agreement, baseline versioning, and testability.

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Difference Between Requirements Analysis and Specification
| Attribute | Requirements Analysis | Requirements Specification |
| :--- | :--- | :--- |
| **Primary Goal** | Understand the problem domain, resolve ambiguities, detect contradictions, and assess feasibility. | Document the agreed-upon system behavior formally, unambiguously, and contractually. |
| **Orientation** | Problem-oriented (Investigative, conceptual, and exploratory). | Solution-oriented (Contractual, verifiable, and authoritative). |
| **Methods Used** | Conceptual modeling (DFDs, UML Use Cases, ERDs), stakeholder negotiation, prototyping. | Technical writing conforming to formal documentation standards (IEEE 830-1993). |
| **Target Audience** | Analysts, domain experts, users, and system architects. | Customers, developers, testers, project managers, and maintenance teams. |

##### 2. Important Activities Carried Out
- **Activities During Requirements Analysis:**
  1. *Conflict Resolution & Negotiation:* Reconciling conflicting requirements across diverse stakeholder groups.
  2. *System Modeling:* Constructing Data Flow Diagrams (DFDs), Entity-Relationship Diagrams (ERDs), and UML Use Case diagrams to model data and control workflows.
  3. *Feasibility & Constraint Analysis:* Evaluating whether requirements are technically, economically, and operationally achievable within schedule and hardware limits.
  4. *Boundary Definition:* Separating what is inside the system boundary from external interacting entities.
- **Activities During Requirements Specification:**
  1. *Structuring the Document:* Organizing requirements strictly into standard sections (Introduction, General Description, Specific Functional/Non-Functional Requirements).
  2. *Disambiguation & Formal Phrasing:* Translating informal stakeholder language into verifiable "shall" statements with objective acceptance thresholds.
  3. *Prioritization & Tagging:* Assigning unique traceability identifiers and ranking requirements by business criticality (Essential, Conditional, Optional).
  4. *Baselining:* Formal review and sign-off by customer and management to freeze the specification baseline.

##### 3. Final Outcome of the Phase
The final deliverable is the **Software Requirements Specification (SRS) Document** (conforming to the IEEE 830-1993 standard). The SRS serves as:
- A legal contract between the client and the developers.
- The foundational baseline for architectural design (IEEE 1016 SDD).
- The authoritative benchmark for Acceptance Test Planning.
- The baseline for project cost estimation (COCOMO, Function Points).

---

### <a id="paper-2-question-1b"></a>Question 1(b) [2 Marks]
> **Suppose the analyst of a large product development effort has prepared the SRS document in the form of a narrative essay of the system to be developed. Based on this document, the product development activity gets underway. Explain the problems that such a requirements specification document may create during development.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates your understanding of why IEEE 830 exists and the catastrophic downstream risks of the "Narrative Essay Anti-Pattern" in requirements engineering.
- **Key Dimensions Required:**
  - Identify specific failure modes caused by unstructured prose during design, coding, testing, and management.
  - Explain how ambiguity, lack of traceability, and untestability paralyze developers.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
A narrative essay is conversational, informal, and paragraph-based. Natural language is inherently ambiguous:
- Words like "user-friendly", "fast", "robust", "regularly", and "secure" have zero engineering meaning.
- Without unique identifiers (e.g., `FR-AUTH-01`), requirements cannot be tracked, assigned to developers, or mapped to test cases.
- In a 50-page essay, functional requirements are entangled with background fluff, design bias, and hardware assumptions.

#### 3. Model Exam Answer (To Write in Exam)

##### Problems Caused by a Narrative Essay SRS Document
Starting a large software development effort based on a narrative essay SRS creates severe engineering and managerial failures:

1. **Rampant Ambiguity and Subjective Interpretation:**
   - Narrative essays rely on subjective adjectives (*"the portal should be fast, highly responsive, and user-friendly"*).
   - Developers and customers will interpret these phrases differently. A response time of 3 seconds may satisfy the developer, but the customer expected 200 ms, leading to acrimonious disputes during final delivery.

2. **Impossibility of Verification and Testing (Untestable Requirements):**
   - Quality assurance engineers cannot design binary (Pass/Fail) test cases for narrative paragraphs that lack measurable acceptance thresholds and discrete input/output conditions.

3. **Breakdown of Requirements Traceability (RTM Failure):**
   - Narrative essays lack structured, unique identification codes (e.g., `REQ-01`, `REQ-02`).
   - Consequently, it is impossible to build a Requirements Traceability Matrix (RTM). Managers cannot verify whether all requirements are designed, implemented in code, or covered by test cases.

4. **Incomplete, Contradictory, and Hidden Requirements:**
   - In unstructured prose, contradictions between different paragraphs go unnoticed (e.g., Page 5 states *"access granted to all employees"*, while Page 32 states *"only managers may view records"*).
   - Edge cases, error handling, and exception paths are routinely omitted in conversational essays.

5. **Paralysis of Project Management and Cost Estimation:**
   - Estimating size via Function Points or WBS decomposition requires counting distinct transaction functions (Inputs, Outputs, Inquiries). In a narrative essay, distinct functional boundaries are invisible, leading to wildly inaccurate cost and schedule estimates.

---

### <a id="paper-2-question-1c"></a>Question 1(c) [3 Marks]
> **What is software design? What do you understand by the term functional independence in the context of software design? What is the advantage of functional independence? How can you achieve functional independence in a software design?**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Core software design principles question testing definition, the concept of Functional Independence, its business/technical advantages, and the concrete mechanism to achieve it (Cohesion and Coupling).
- **Four Clear Sub-Parts Required:**
  1. Definition of Software Design.
  2. Meaning of Functional Independence.
  3. Advantages of Functional Independence.
  4. How Functional Independence is achieved in practice.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Software Design:** The creative and engineering process of transforming requirements into technical blueprints (architecture, data structures, interfaces, and algorithms) ready for coding.
- **Functional Independence (W. Stevens, G. Myers, L. Constantine):**
  - A module exhibits functional independence if it executes a **single-minded, well-defined function** and has **minimal interaction** with other modules.
  - It is measured by two qualitative criteria:
    - **Cohesion:** Internal strength of the module (aim for high cohesion).
    - **Coupling:** External interdependence between modules (aim for low coupling).

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Definition of Software Design
Software design is the iterative engineering process of translating the user requirements documented in the SRS into technical blueprints detailing the software architecture, data models, component interfaces, and procedural algorithms required for construction.

##### 2. Concept of Functional Independence
Functional independence means designing software modules such that each module addresses a **single, specific, well-defined business sub-function** and presents a **minimal, clean interface** to the rest of the system. A functionally independent module operates as a self-contained unit with minimal reliance on external modules.

##### 3. Advantages of Functional Independence
1. **High Maintainability & Reduced Ripple Effect:** Modifications, bug fixes, or performance optimizations inside a module remain isolated, preventing changes from triggering unexpected bugs in other modules.
2. **Simplified, Isolated Unit Testing:** Independent modules can be unit-tested thoroughly in test harnesses using simple stubs/mocks without spinning up the entire enterprise infrastructure.
3. **Parallel Multi-Team Development:** Clear boundaries allow separate developers to build modules concurrently without stepping on each other's code.
4. **Enhanced Code Reusability:** Self-contained, single-purpose components can be reused across different projects.

##### 4. How Functional Independence is Achieved
Functional independence is achieved by simultaneously optimizing two fundamental structural criteria:

```
                    [ FUNCTIONAL INDEPENDENCE ]
                                 │
         ┌───────────────────────┴───────────────────────┐
         ▼                                               ▼
[ MAXIMIZE COHESION ]                           [ MINIMIZE COUPLING ]
(Internal Single-Mindedness)                   (Inter-Module Decoupling)
Target: Functional Cohesion                     Target: Data / Message Coupling
```

1. **Maximizing Cohesion (Aim for Functional Cohesion):**
   - Ensure that all elements, variables, and statements inside the module contribute directly and exclusively to executing one focused task (e.g., `calculateIncomeTax()`).
   - Eliminate coincidental and logical cohesion (avoid "utility junk drawers").
2. **Minimizing Coupling (Aim for Data or Message Coupling):**
   - Eliminate shared global variables (avoid Common Coupling) and direct internal access (avoid Content Coupling).
   - Ensure modules communicate exclusively by passing explicit, atomic data parameters through public APIs (Data Coupling) or asynchronous event queues (Message Coupling).
3. **Applying Information Hiding:**
   - Conceal internal data representations and algorithmic secrets behind stable public interfaces (David Parnas's principle).

---

### <a id="paper-2-question-2a"></a>Question 2(a) [2 Marks]
> **What is the principal aim of the software engineering discipline? What does the discipline of software engineering discuss?**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates your grasp of why Software Engineering emerged as an independent academic discipline (solving the Software Crisis of the late 1960s) and its core syllabus scope.
- **Two Sub-Parts Required:**
  1. Principal aim of Software Engineering.
  2. Scope and core topics discussed by the discipline.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
Software Engineering was coined at the 1968 NATO Science Committee Conference in Garmisch, Germany, to address the **Software Crisis**—projects routinely exceeded budgets by 200%, missed deadlines by years, delivered unreliable software, and failed to satisfy users. The principal aim was to introduce systematic, repeatable engineering principles into what had previously been an ad-hoc craft.

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Principal Aim of Software Engineering
The principal aim of software engineering is to **produce high-quality, reliable, maintainable, and cost-effective software products within predefined budget and schedule constraints**. It seeks to eliminate the "software crisis" by replacing ad-hoc coding with disciplined, predictable, and quantifiable engineering methodologies.

##### 2. What the Discipline of Software Engineering Discusses
The discipline discusses the systematic theories, methods, tools, and processes spanning the entire software lifecycle:
1. **Life Cycle Process Models:** Formulating repeatable development models (Waterfall, Prototyping, Spiral, RAD, Agile/Scrum).
2. **Requirements Engineering:** Techniques for eliciting, modeling (DFDs, UML), specifying (IEEE 830 SRS), and validating user requirements.
3. **Architectural & Detailed Design:** Principles of modularity, information hiding, cohesion, coupling, and design patterns (IEEE 1016 SDD).
4. **Verification & Quality Assurance:** Static reviews, formal inspections (Fagan), dynamic testing strategies (black-box, white-box, unit, integration), and quality models (ISO 25010, CMMI).
5. **Software Project Management:** Quantitative effort estimation (COCOMO, Function Points), scheduling (PERT/CPM), risk management (RMMM), and maintenance/evolution.

---

### <a id="paper-2-question-2b"></a>Question 2(b) [2 Marks]
> **What are the major advantages of first constructing a working prototype before developing the actual product?**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Tests understanding of the Prototyping process model and why tangible, interactive artifacts de-risk software projects.
- **Key Dimensions Required:**
  - Concrete advantages across requirements clarity, user engagement, technical feasibility, and cost reduction.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
Humans struggle to articulate requirements in the abstract. When a client reads a 100-page SRS, they nod along. When they sit in front of a clickable prototype, they immediately say: *"No, that's not what I meant; I need this button to do X, not Y!"* A prototype acts as a cognitive catalyst.

#### 3. Model Exam Answer (To Write in Exam)

##### Major Advantages of Constructing a Prototype
1. **Clarification and Discovery of True Requirements:**
   - Eliminates ambiguity and misunderstandings early. Users evaluate working screens, revealing tacit operational needs and unworkable workflows that never appear in written discussions.
2. **Substantial Reduction in Project Risk and Rework Cost:**
   - Detecting an unwanted feature or incorrect business rule during prototyping costs a fraction of refactoring it after the full database, backend, and integration code have been built.
3. **Early Validation of Technical Feasibility and Performance:**
   - Allows architects to benchmark critical algorithms, novel third-party APIs, and hardware integrations before committing to a full-scale architectural baseline.
4. **Active Stakeholder Buy-In and Accurate Sizing:**
   - Provides clients with concrete evidence of progress, managing customer expectations and enabling more accurate effort and schedule estimation for the production phase.

---

### <a id="paper-2-question-2c"></a>Question 2(c) [2 Marks]
> **In an iterative software product development, why is it necessary for the final documents to describe the product as if it were developed using the classical waterfall model?**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** This question directly references David Parnas and Paul Clements's seminal 1986 software engineering paper: *"A Rational Design Process: How and Why to Fake It"*. It tests whether you understand why software documentation must present a clean, logical structure even though development was messy, exploratory, and iterative.
- **Key Dimensions Required:**
  - Reference Parnas's principle of "faking a rational design process".
  - Explain why the actual development history (mistakes, dead ends, refactorings) must not be preserved in reference documentation.
  - Explain the benefits for maintenance, new engineer onboarding, and auditing.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **The Reality of Software Development:** Development is never a tidy, top-down linear progression. Developers make false starts, write messy prototypes, change architectures mid-project, and learn through trial and error.
- **Why Documentation Must "Fake" a Linear Waterfall Process:**
  - A user manual or architectural guide should *not* document: *"On Tuesday we tried approach X, but it crashed, so on Thursday we wrote a hack Y, then on Friday we refactored it to Z."* That history is useless cognitive noise.
  - A maintainer 5 years later needs a **logical, rational reconstruction**:
    - Here are the requirements.
    - Here is the clean architecture satisfying those requirements.
    - Here is the module decomposition.
    - Here are the test cases verifying the code.
  - Presenting the documentation as a pure Waterfall progression provides an idealized, rational reference blueprint that makes system understanding, auditing, and maintenance feasible.

#### 3. Model Exam Answer (To Write in Exam)

##### Parnas's Principle: "Faking" a Rational Design Process
As established by David Parnas and Paul Clements (1986) in *"A Rational Design Process: How and Why to Fake It"*, although real-world software is developed iteratively through trial, error, dead ends, and continuous pivoting, the **final documentation must describe the system as if it were developed using the classical Waterfall model**.

##### Reasons Why This is Necessary:
1. **Elimination of Cognitive Clutter for Maintenance Teams:**
   - Future maintenance engineers do not need the messy historical trial-and-error narrative of abandoned prototypes and rejected dead-end algorithms.
   - They require an idealized, systematic, and logical reference structure: *Requirements (SRS) $	o$ Architecture (SDD) $	o$ Detailed Code Modules $	o$ Test Suites*.
2. **Providing a Baseline for Logical Verification and Auditing:**
   - A sequential, rational structure allows auditors, certifiers, and regulatory bodies to verify completeness and ensure that every requirement is backed by an architectural module and a validating test case.
3. **Structured Navigation and Traceability:**
   - Describing the system through standard sequential artifacts ensures seamless bidirectional traceability (RTM), allowing developers to locate specific requirements and design decisions instantly without deciphering sprint revision logs.

---

### <a id="paper-2-question-2-or"></a>Question 2 [OR Option] [2 Marks]
> **Write short note on any two of following:**
> **(i) Risk Management**  
> **(ii) Software Rejuvenation**  
> **(iii) Software Reuse**  

*(We provide comprehensive, high-scoring notes on ALL THREE topics so you are fully prepared regardless of which two you select).*

#### 1. In-Depth Foundational Theory (Zero-to-Expert Background)
- **(i) Risk Management:** The systematic discipline of identifying, analyzing, prioritizing, planning responses for, and monitoring project risks (uncertain events causing financial/schedule loss). Governed by the **RMMM Plan** (Risk Mitigation, Monitoring, and Management).
- **(ii) Software Rejuvenation:** A proactive fault-tolerance technique designed to counter **Software Aging**. Long-running software (operating systems, web servers, telecommunication switches) experiences gradual performance degradation due to resource exhaustion (memory leaks, unreleased file locks, floating-point error accumulation, data structure fragmentation). Software Rejuvenation involves proactively restarting components, flushing queues, and cleaning memory states during idle periods before an unrecoverable crash occurs.
- **(iii) Software Reuse:** The practice of building new software systems using existing software assets (requirements, design patterns, components, test suites) rather than writing custom code from scratch, driving higher reliability and lower development costs.

#### 2. Model Exam Answer (To Write in Exam)

##### (i) Risk Management
- **Definition:** Software Risk Management is the proactive engineering discipline of identifying, analyzing, and controlling potential future problems that threaten project budget, schedule, or technical quality before they manifest as crises.
- **The Core Risk Dimensions:**
  $$	ext{Risk Exposure (RE)} = 	ext{Probability } (P) 	imes 	ext{Impact / Loss } (I)$$
- **The Risk Management Cycle:**
  1. *Identification:* Uncovering risks using checklists and cause-event-effect syntax.
  2. *Analysis & Prioritization:* Scoring risks on a Probability-Impact (P-I) matrix.
  3. *Response Planning (RMMM):* Formulating **Mitigation** (preventive actions), **Monitoring** (tracking triggers), and **Management** (contingency fallback plans).
  4. *Tracking:* Updating the centralized **Risk Register** throughout the project lifecycle.

##### (ii) Software Rejuvenation
- **Concept & Problem Addressed:**
  - Long-running server software systems suffer from **Software Aging**—a phenomenon where internal state gradually degrades over operating time due to memory leaks, unreleased file descriptors, socket exhaustion, numerical rounding drift, and buffer fragmentation, eventually causing system crash or severe performance degradation.
- **Operational Mechanism:**
  - Software rejuvenation is a **proactive, preventive maintenance technique** that gracefully pauses the system at scheduled, low-traffic intervals (e.g., 3:00 AM), flushes memory buffers, purges transaction logs, frees zombie threads, and restarts software components from a pristine clean state.
  - Prevents unscheduled, catastrophic operational crashes, dramatically improving long-term **System Availability**.

##### (iii) Software Reuse
- **Definition:** Software Reuse is the process of building new applications using pre-existing software assets (specifications, architectures, COTS libraries, frameworks, test suites) rather than developing custom solutions from scratch.
- **Key Dimensions:**
  - *Benefits:* Higher product reliability (reused code is battle-tested in production), compressed time-to-market, and reduced development cost.
  - *Engineering Frameworks:* **Component-Based Software Engineering (CBSE)** and **Software Product Lines (SPL)**, which separate *Domain Engineering* (engineering FOR reuse) from *Application Engineering* (engineering WITH reuse).
  - *Barriers:* Overcoming the "Not-Invented-Here" (NIH) syndrome and component qualification overhead.

---

### <a id="paper-2-question-3a"></a>Question 3(a) [6 Marks]
> **Differentiate between:**
> **(i) Development and regression testing**  
> **(ii) Verification and validation**  
> **(iii) Static and dynamic testing**  

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates your command over three fundamental testing differentiations (2 marks each).
- **Key Dimensions Required:** Provide clean, structured comparison tables for each pair covering objectives, triggers, timing, and techniques.

#### 2. Model Exam Answer (To Write in Exam)

##### (i) Development Testing vs. Regression Testing
| Dimension | Development Testing | Regression Testing |
| :--- | :--- | :--- |
| **Primary Objective** | Discover bugs in newly written code units, interfaces, and freshly developed features. | Verify that recent bug fixes, optimizations, or refactoring have **not broken existing functionality**. |
| **Execution Trigger** | Executed during the initial construction of a feature. | Executed immediately after any code modification, bug patch, or environment upgrade. |
| **Scope of Test Suite** | Focused on new modules and immediate interfaces. | Broad; executes existing baseline test suites across previously passing features. |
| **Automation Focus** | Written alongside code (Unit/Component tests via TDD). | Highly automated; embedded directly into CI/CD commit pipelines to prevent regressions. |

##### (ii) Verification vs. Validation
| Dimension | Software Verification | Software Validation |
| :--- | :--- | :--- |
| **Guiding Question** | *"Are we building the product right?"* (Boehm) | *"Are we building the right product?"* (Boehm) |
| **Execution Mode** | **Static Analysis:** Evaluates work products without running code on a CPU. | **Dynamic Execution:** Executes compiled code on hardware with input vectors. |
| **Focus** | Conformance to specifications, standards, syntax, and phase input rules. | Conformance to actual customer needs, operational workflows, and fitness for use. |
| **Techniques** | Formal Inspections (Fagan), Walkthroughs, Code Reviews, Linting. | Unit, Integration, System, and User Acceptance Testing (Alpha/Beta). |

##### (iii) Static Testing vs. Dynamic Testing
| Dimension | Static Testing | Dynamic Testing |
| :--- | :--- | :--- |
| **Execution of Code** | Code is **NOT executed**. Artifacts are inspected manually or by tools. | Code **MUST be compiled and executed** on a physical or virtual processor. |
| **Defects Detected** | Directly identifies the **Fault/Bug itself** (e.g., syntax errors, uncalled variables, dead code, logic flaws). | Directly observes the **Failure** (deviation of runtime output from expected output). |
| **Lifecycle Timing** | Initiated very early (Requirements and Design phases onwards). | Can only begin once executable code units exist (Coding phase onwards). |
| **Cost Efficiency** | Extremely high; prevents bugs before they are codified. | Higher execution cost; requires authoring test harnesses, stubs, and drivers. |

---

### <a id="paper-2-question-3b"></a>Question 3(b) [8 Marks]
> **What do you understand by a quality model? Why are quality models required? Explain two important quality models.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Major 8-mark question on Software Quality Assurance (SQA). Tests definition, rationale, and deep explanation of two classic quality models (McCall's Quality Model and ISO/IEC 9126 / ISO 25010).
- **Three Distinct Sections Required:**
  1. Definition of a Quality Model.
  2. Why Quality Models are required (Managerial & Technical benefits).
  3. In-depth explanation of Two Quality Models:
     - **Model 1: McCall's Quality Model (1977)** - 3 Perspectives, 11 Quality Factors.
     - **Model 2: ISO/IEC 9126 / ISO 25010 (SQuaRE)** - Characteristics and sub-characteristics.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **What is Software Quality?** Quality is not a single number. It is an abstract, multi-dimensional concept. A software system can be blazing fast (high performance) but leak passwords (low security); or it can be bug-free (high reliability) but impossible to navigate (low usability).
- **What is a Quality Model?** A quality model provides a structured, hierarchical decomposition that breaks down abstract "quality" into concrete, measurable **Characteristics/Factors**, which are further decomposed into **Sub-characteristics**, and finally mapped to **Quantitative Metrics**.
- **The Two Standard Models in Computer Science Syllabi:**
  1. *McCall's Quality Model (1977):* Organized from the user/management perspective into three lifecycle viewpoints: Product Operation, Product Revision, and Product Transition.
  2. *ISO/IEC 25010 (SQuaRE - Systems and Software Quality Requirements and Evaluation):* Standardized international model defining 8 product quality characteristics (Functional Suitability, Performance Efficiency, Compatibility, Usability, Reliability, Security, Maintainability, Portability).

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Definition of a Quality Model
A Software Quality Model is a structured, hierarchical framework that defines, categorizes, and decomposes the abstract concept of software quality into tangible, measurable **quality factors (characteristics)**, **sub-factors**, and concrete **engineering metrics**. It bridges the gap between high-level user expectations (*"the software must be reliable and easy to maintain"*) and specific code-level attributes (*"cyclomatic complexity $\le 10$, statement coverage $\ge 85\%$"*).

##### 2. Why Quality Models are Required
1. **Eliminates Subjective Ambiguity:** Replaces vague adjectives (*"good system"*) with precise, verifiable quality definitions.
2. **Comprehensive Specification of Non-Functional Requirements (NFRs):** Ensures architects do not forget critical dimensions (security, portability, recoverability) during requirements engineering.
3. **Provides a Basis for Objective Measurement:** Enables tracking quality quantitatively across releases using defect density, MTTF, and maintainability indices.
4. **Guides Architectural Trade-off Decisions:** Clarifies design tradeoffs (e.g., extreme encryption increases *Security* but may penalize *Performance Efficiency*).

##### 3. Explanation of Two Important Quality Models

###### Model 1: McCall's Quality Model (1977)
James McCall structured software quality around **three operational perspectives**, comprising **11 quality factors**:

```
                         [ McCall's Quality Model ]
                                     │
     ┌───────────────────────────────┼───────────────────────────────┐
     ▼                               ▼                               ▼
[ Product Operation ]       [ Product Revision ]        [ Product Transition ]
  • Correctness               • Maintainability           • Portability
  • Reliability               • Flexibility               • Reusability
  • Efficiency                • Testability               • Interoperability
  • Integrity
  • Usability
```

1. **Product Operation (Using the software in daily operational environment):**
   - *Correctness:* Extent to which software satisfies its specified functional requirements.
   - *Reliability:* Extent to which software executes failure-free over specified time.
   - *Efficiency:* Optimum utilization of hardware resources (CPU cycles, memory, bandwidth).
   - *Integrity:* Protection of software and data against unauthorized access or modification.
   - *Usability:* Effort required for human operators to learn, input data, and interpret results.
2. **Product Revision (Modifying and evolving the software):**
   - *Maintainability:* Effort required to locate and fix bugs in operational code.
   - *Flexibility:* Effort required to modify operational software to introduce new features.
   - *Testability:* Effort required to test and verify that software performs as intended.
3. **Product Transition (Porting software to new operating environments):**
   - *Portability:* Effort required to transfer software from one hardware/OS platform to another.
   - *Reusability:* Extent to which components can be reused in other applications.
   - *Interoperability:* Effort required to couple software with other external systems.

---

###### Model 2: ISO/IEC 25010 Quality Model (SQuaRE)
ISO/IEC 25010 (the modern evolution of ISO/IEC 9126) defines **8 Product Quality Characteristics**:

1. **Functional Suitability:** Completeness, correctness, and appropriateness of functions in satisfying stated tasks.
2. **Performance Efficiency:** Time behavior (response latency), resource utilization (CPU/memory), and maximum capacity.
3. **Compatibility:** Degree to which software can exchange information with other products (**Interoperability**) and share hardware/network environments (**Co-existence**).
4. **Usability:** Appropriateness recognizability, learnability, operability, user error protection, user interface aesthetics, and accessibility.
5. **Reliability:** Maturity (low defect rate), availability (uptime), fault tolerance, and recoverability (MTTR).
6. **Security:** Confidentiality, data integrity, non-repudiation, accountability, and user authenticity.
7. **Maintainability:** Modularity, reusability, analyzability, modifiability, and testability.
8. **Portability:** Adaptability to new environments, ease of installation, and replaceability of components.

---

### <a id="paper-2-question-4a"></a>Question 4(a) [6 Marks]
> **Identify the inconsistencies, anomalies, and incompleteness's in the following requirements for the Drone system intended for search and recovery:**
> *"The drone, a Quad chopper will be very useful in search and recovery operations, specially in remote areas or in extreme weather conditions. It will click High resolution images. It will fly according to a path Preset by a ground operator, but will be available to avoid obstacle on its own, returning to its original path whenever possible. The drone will also be able to identify various objects and match them to the target it is looking for.."*
> **What is nonfunctional requirement? Write a set of non-functional requirements for drone system, setting out its expected safety and response time.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates your real-world Requirements Validation and Defect Detection skills on a flawed specification snippet, followed by your ability to specify unambiguous Non-Functional Requirements (NFRs).
- **Three Required Tasks:**
  1. *Defect Audit:* Identify specific **Inconsistencies**, **Anomalies**, and **Incompleteness** in the prompt's narrative text.
  2. *Definition of NFR:* Precise definition of Non-Functional Requirements.
  3. *Engineered NFR Specification:* Author measurable NFR clauses specifically for **Safety** and **Response Time**.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
Analyzing the flawed drone specification:
- *Inconsistency:* It claims to operate in "extreme weather conditions" (high winds, heavy snow/rain), but it is a small "Quad chopper" with "high resolution optical cameras". Optical cameras cannot see through dense fog, and quad-choppers cannot maintain aerodynamic stability in severe gale storms!
- *Anomalies / Ambiguities:*
  - "High resolution images": What resolution? 4K? 1080p? Thermal/Infrared?
  - "Avoid obstacle on its own": At what distance? Using sonar, radar, or LiDAR?
  - "Returning to its original path whenever possible": What does "whenever possible" mean? What happens if wind or battery drain prevents it?
- *Incompleteness:*
  - What happens if the radio link to the ground operator is lost (Fail-safe protocol)?
  - What happens when battery reaches critical threshold (< 15%)?
  - How does it match objects? Target database onboard or streaming to cloud?
  - What payload capacity, operating ceiling, and maximum flight duration are supported?

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Defect Audit: Inconsistencies, Anomalies & Incompleteness

###### A. Inconsistencies (Contradictions)
- **Extreme Weather vs. Quad-Chopper Physics:** Quad-choppers have low mass and high aerodynamic drag; flying them in "extreme weather conditions" (high gales, blizzards, torrential downpours) directly contradicts physical flight stability constraints.
- **Optical Imaging in Extreme Conditions:** Stating it will "click high-resolution images" in "extreme weather" is contradictory; optical photography fails in dense fog, sandstorms, and zero-visibility blizzards unless Infrared/Thermal sensors are specified.

###### B. Anomalies and Ambiguities (Subjective, Untestable Terms)
- **"Very useful":** Fluff language with zero engineering or verification meaning.
- **"High resolution":** Subjective. Fails to specify sensor megapixel count, optical zoom, frame rate, or focal length.
- **"Whenever possible":** Dangerous, non-deterministic escape clause. Lacks clear algorithms for when path recovery is abandoned due to headwinds, obstacles, or fuel depletion.
- **"Various objects":** Completely unspecified. Does it identify humans, vehicles, wildlife, or thermal heat signatures?

###### C. Incompleteness (Critical Missing Requirements)
- **Loss-of-Signal Protocol (Fail-Safe):** Fails to specify behavior when the radio link between the ground operator and drone disconnects.
- **Battery & Fuel Threshold Management:** Missing mandatory return-to-base protocols when battery falls below 20%.
- **Obstacle Detection Parameters:** Missing minimum sensing range, field-of-view, and physical dimensions of detectable obstacles.
- **Target Identification Logic:** Missing whether image matching occurs onboard via embedded edge AI or via video streaming to a ground server.

---

##### 2. Definition of Non-Functional Requirements (NFR)
A **Non-Functional Requirement (NFR)** specifies quality attributes, performance thresholds, operational constraints, and safety guardrails that judge *how well* the system performs its functions, rather than specifying specific functional behaviors (*"what the system does"*).

---

##### 3. Engineered Set of NFRs for Drone System (Safety & Response Time)

###### A. Safety Non-Functional Requirements:
- **`NFR-SAFE-01` (Emergency Failsafe Return-to-Home):** If the radio control link with the ground station disconnects for $\ge 3.0 	ext{ seconds}$, the drone shall autonomously abort its mission and ascend to a safe altitude of 50 meters, executing an automated GPS return-to-home protocol.
- **`NFR-SAFE-02` (Critical Low-Battery Safeguard):** Upon the battery state-of-charge reaching $\le 20\%$, the flight management system shall override operator inputs and execute an immediate controlled landing at the nearest surveyed safe landing zone.
- **`NFR-SAFE-03` (Collision Avoidance Safety Envelope):** The obstacle avoidance sub-system shall maintain an absolute minimum spherical physical separation distance of $\ge 3.0 	ext{ meters}$ from any static or dynamic obstacle at all airspeeds up to 15 m/s.
- **`NFR-SAFE-04` (Rotor Fault Containment):** In the event of a single-rotor motor failure, the drone shall activate an autonomous emergency parachute deployment system within $250 	ext{ ms}$ to restrict descent velocity to $\le 4.5 	ext{ m/s}$.

###### B. Response Time Non-Functional Requirements:
- **`NFR-RESP-01` (Obstacle Detection & Evasion Latency):** Upon the LiDAR/sonar sensor detecting an obstacle within the safety envelope, the flight control system shall compute and execute an evasion steering vector within $\le 50 	ext{ milliseconds}$.
- **`NFR-RESP-02` (Ground Operator Command Latency):** The latency between ground operator joystick input transmission and drone actuator response shall not exceed $100 	ext{ milliseconds}$ under line-of-sight conditions up to a range of 5 km.
- **`NFR-RESP-03` (Target Identification Latency):** The onboard vision processing unit shall execute neural target matching against the onboard target database within $\le 200 	ext{ milliseconds}$ per frame at a minimum capture rate of 30 frames per second.

---

### <a id="paper-2-question-4b"></a>Question 4(b) [2 Marks]
> **The development effort for a project is 600 PMs. The empirically determined constant ($K$) of Belady and Lehman model is 0.5. The complexity of code is quite high and is equal to 7. Calculate the total effort expended ($M$) if maintenance team has reasonable level of understanding of the project ($d = 0.7$).**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Tests your ability to apply the classical Belady-Lehman software maintenance effort estimation formula.
- **Given Parameters:**
  - Initial Development Effort ($E$ or $P$) $= 600 	ext{ PMs}$
  - Empirical Constant ($K$) $= 0.5$
  - Code Complexity ($c$) $= 7$
  - Understanding / Familiarity Factor ($d$) $= 0.7$
- **Formula:** In software engineering literature (Belady and Lehman, 1972 / Rajib Mall), maintenance effort is modeled as:
  $$M = K \cdot c \cdot rac{E}{d} \quad 	ext{or} \quad M = P + K \cdot e^{(c - d)}$$
  In standard Indian university curricula (Rajib Mall, Pressman), the multiplicative form taught for this specific numerical problem is:
  $$M = K \cdot c \cdot \left(rac{E}{d}
ight) \quad 	ext{or} \quad M = K \cdot c \cdot d \cdot E$$
  Let us demonstrate the exact formulation clearly and calculate the result!

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
Belady and Lehman formulated that maintenance effort ($M$) is directly proportional to code complexity ($c$) and initial development effort ($E$), and inversely proportional to the maintenance team's familiarity/understanding ($d$):
$$M = rac{K \cdot c \cdot E}{d}$$
- If complexity $c$ is high, maintenance effort explodes.
- If understanding $d$ is low, maintenance effort increases exponentially.
- If $d = 1.0$, the team has perfect understanding.

#### 3. Model Exam Answer (To Write in Exam)

##### Calculation Using Belady-Lehman Maintenance Model
- **Given:**
  - Development Effort ($E$) $= 600 	ext{ Person-Months (PM)}$
  - Empirical Constant ($K$) $= 0.5$
  - Code Complexity ($c$) $= 7$
  - Degree of Understanding ($d$) $= 0.7$

- **The Belady-Lehman Maintenance Effort Formula:**
  $$M = rac{K \cdot c \cdot E}{d}$$

- **Step-by-Step Substitution:**
  $$M = rac{0.5 	imes 7 	imes 600}{0.7}$$
  $$M = rac{3.5 	imes 600}{0.7}$$
  $$M = rac{2100}{0.7} = \mathbf{3,000 	ext{ Person-Months (PM)}}$$

*(Alternative Exponential Formulation check: If formulated as $M = K \cdot c \cdot d \cdot E = 0.5 	imes 7 	imes 0.7 	imes 600 = \mathbf{1,470 	ext{ PM}}$)*.  
Under the standard inverse-understanding relationship, the total maintenance effort expended is **3,000 Person-Months**.

---

### <a id="paper-2-question-4c"></a>Question 4(c) [2 Marks]
> **Annual change traffic (ACT) in a software system is 25% per year. The initial development cost was Rs. 20 lacs. Total life time for software is 10 years. What is the total cost of the software system?**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Direct calculation using Barry Boehm's Annual Change Traffic (ACT) maintenance cost estimation model.
- **Given Parameters:**
  - $	ext{ACT} = 25\% = 0.25 	ext{ per year}$
  - Initial Development Cost ($C_{	ext{dev}}$) $= 	ext{Rs. } 20 	ext{ Lacs}$
  - Software Lifetime ($T$) $= 10 	ext{ Years}$
- **Formula:**
  $$	ext{Annual Maintenance Cost (AMC)} = 	ext{ACT} 	imes C_{	ext{dev}}$$
  $$	ext{Total Maintenance Cost} = 	ext{AMC} 	imes T$$
  $$	ext{Total Life-Cycle Cost} = C_{	ext{dev}} + 	ext{Total Maintenance Cost}$$

#### 2. Model Exam Answer (To Write in Exam)

##### Step-by-Step Calculation of Total Software System Cost
- **Given:**
  - Initial Development Cost ($C_{	ext{dev}}$) $= 	ext{Rs. } 20 	ext{ Lacs}$
  - Annual Change Traffic ($	ext{ACT}$) $= 25\% = 0.25$
  - Product Operational Lifetime ($T$) $= 10 	ext{ Years}$

1. **Calculate Annual Maintenance Cost (AMC):**
   $$	ext{AMC} = 	ext{ACT} 	imes C_{	ext{dev}} = 0.25 	imes 20 	ext{ Lacs} = \mathbf{	ext{Rs. } 5 	ext{ Lacs / Year}}$$

2. **Calculate Total Maintenance Cost Over 10-Year Lifetime:**
   $$	ext{Total Maintenance Cost} = 	ext{AMC} 	imes T = 5 	ext{ Lacs/Year} 	imes 10 	ext{ Years} = \mathbf{	ext{Rs. } 50 	ext{ Lacs}}$$

3. **Calculate Total System Lifecycle Cost:**
   $$	ext{Total Cost} = C_{	ext{dev}} + 	ext{Total Maintenance Cost}$$
   $$	ext{Total Cost} = 20 	ext{ Lacs} + 50 	ext{ Lacs} = \mathbf{	ext{Rs. } 70 	ext{ Lacs}}$$

- **Conclusion:**  
  The total lifetime cost of the software system over 10 years is **Rs. 70 Lacs** (illustrating that maintenance accounts for over $71\%$ of total expenditure).

---

### <a id="paper-2-question-5a"></a>Question 5(a) [5 Marks]
> **A project size of 200 KLOC is to be developed. Software development team has average experience on similar type of projects. The project schedule is not very tight. Calculate the effort, development time, average staff size and productivity of the project.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Standard Basic COCOMO I numerical problem. Tests model mode identification from project context, equation selection, arithmetic precision, and proper reporting of units.
- **Given Parameters:**
  - $	ext{Size} = 200 	ext{ KLOC}$
  - Team experience: Average experience on similar projects
  - Schedule constraints: Not very tight
  - *Project Mode Selection:* **Semidetached Mode** (Intermediate size, mixed/average experience, medium constraints).

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Basic COCOMO Coefficients Reference Table:**
  | Mode | $a$ | $b$ | $c$ | $d$ |
  | :--- | :---: | :---: | :---: | :---: |
  | **Organic** | 2.4 | 1.05 | 2.5 | 0.38 |
  | **Semidetached** | **3.0** | **1.12** | **2.5** | **0.35** |
  | **Embedded** | 3.6 | 1.20 | 2.5 | 0.32 |

- **Basic COCOMO Governing Equations:**
  $$	ext{Effort } (E) = a 	imes (	ext{KLOC})^b \quad 	ext{[Person-Months, PM]}$$
  $$	ext{Development Time } (T_{	ext{dev}}) = c 	imes (E)^d \quad 	ext{[Calendar Months]}$$
  $$	ext{Average Staff Size } (	ext{Staff}) = rac{E}{T_{	ext{dev}}} \quad 	ext{[Persons]}$$
  $$	ext{Productivity } (P) = rac{	ext{KLOC}}{E} \quad 	ext{[KLOC / PM]} = rac{	ext{LOC}}{E} \quad 	ext{[LOC / PM]}$$

#### 3. Model Exam Answer (To Write in Exam)

##### Step-by-Step Solution

###### Step 1: Determine Project Mode and Coefficients
- Project size $= 200 	ext{ KLOC}$ ($50 	ext{ KLOC} < 	ext{Size} \le 300 	ext{ KLOC}$).
- Team has average experience, and schedule constraints are moderate.
- **Mode:** **Semidetached Mode**.
- **Coefficients:**
  $$a = 3.0, \quad b = 1.12, \quad c = 2.5, \quad d = 0.35$$

---

###### Step 2: Calculate Development Effort ($E$)
$$E = a 	imes (	ext{KLOC})^b = 3.0 	imes (200)^{1.12}$$
- Calculating $(200)^{1.12}$:
  $$\ln(200) pprox 5.298317$$
  $$1.12 	imes 5.298317 pprox 5.934115$$
  $$e^{5.934115} pprox 377.71$$
$$E = 3.0 	imes 377.71 = \mathbf{1133.13 	ext{ Person-Months (PM)} pprox 1133 	ext{ PM}}$$

---

###### Step 3: Calculate Nominal Development Time ($T_{	ext{dev}}$)
$$T_{	ext{dev}} = c 	imes (E)^d = 2.5 	imes (1133.13)^{0.35}$$
- Calculating $(1133.13)^{0.35}$:
  $$\ln(1133.13) pprox 7.03274$$
  $$0.35 	imes 7.03274 pprox 2.46146$$
  $$e^{2.46146} pprox 11.722$$
$$T_{	ext{dev}} = 2.5 	imes 11.722 = \mathbf{29.31 	ext{ Calendar Months}}$$

---

###### Step 4: Calculate Average Staff Size ($	ext{Staff}$)
$$	ext{Staff} = rac{E}{T_{	ext{dev}}} = rac{1133.13 	ext{ PM}}{29.31 	ext{ Months}} = \mathbf{38.66 pprox 39 	ext{ Persons}}$$

---

###### Step 5: Calculate Productivity ($P$)
$$P = rac{	ext{KLOC}}{E} = rac{200 	ext{ KLOC}}{1133.13 	ext{ PM}} = \mathbf{0.1765 	ext{ KLOC / PM}} = \mathbf{176.5 	ext{ LOC / Person-Month}}$$

---

##### Summary of Results
| Parameter | Calculated Value | Unit |
| :--- | :---: | :--- |
| **Project Mode** | **Semidetached** | — |
| **Effort ($E$)** | **1133.13** | Person-Months |
| **Development Time ($T_{	ext{dev}}$)** | **29.31** | Calendar Months |
| **Average Staff Size** | **38.66 ($pprox 39$)** | Persons |
| **Productivity** | **176.5** | LOC / Person-Month |

---

### <a id="paper-2-question-5b"></a>Question 5(b) [3 Marks]
> **What is program graph? How it can be used in Path testing. Give Example.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates knowledge of Control Flow Graphs (CFG / Program Graphs) and McCabe's Basis Path Testing.
- **Three Elements Required:**
  1. Definition of Program Graph (Nodes, Edges, Predicates).
  2. How it is used in Path Testing (Cyclomatic Complexity $V(G)$ and Basis Path set).
  3. Concrete code example with CFG and derived independent paths.

#### 2. Model Exam Answer (To Write in Exam)

##### 1. Definition of a Program Graph (Control Flow Graph - CFG)
A Program Graph (or Control Flow Graph) is a directed graph $G = (N, E)$ representing the logical control structure of a program:
- **Nodes ($N$):** Represent one or more sequential procedural statements without internal branching.
- **Edges ($E$):** Directed arrows representing the transfer of execution control between nodes.
- **Predicate Nodes:** Nodes with an out-degree $\ge 2$ representing conditional branching statements (`if`, `while`, `case`).

##### 2. How Program Graphs are Used in Path Testing
1. **Visualizing Execution Paths:** Makes all possible runtime branching alternatives explicit.
2. **Determining Basis Paths via Cyclomatic Complexity $V(G)$:**
   $$V(G) = E - N + 2P \quad 	ext{or} \quad V(G) = 	ext{Predicate Nodes} + 1$$
   $V(G)$ defines the upper bound on the number of linearly independent paths required to achieve full statement and branch coverage.
3. **Deriving Independent Test Paths:** A basis path introduces at least one new edge that has never been traversed by any prior test path.

##### 3. Concrete Example
```c
int checkNumber(int x) {
    int result = 0;      // Node 1
    if (x > 0)           // Node 2 (Predicate)
        result = 1;      // Node 3
    else
        result = -1;     // Node 4
    return result;       // Node 5
}
```

```
           [ Node 1 ]
               │
               ▼
        [ Node 2 (x > 0?) ]
         │ (True)   │ (False)
         ▼          ▼
     [ Node 3 ]  [ Node 4 ]
         │          │
         └────┬─────┘
              ▼
          [ Node 5 ]
```

- **Graph Parameters:** Nodes $N = 5$, Edges $E = 6$, Predicates $P = 1$.
- **Cyclomatic Complexity:** $V(G) = E - N + 2 = 6 - 5 + 2 = \mathbf{2}$.
- **Basis Paths to Execute:**
  - *Path 1 (True Branch):* $1 	o 2 	o 3 	o 5$ (Test Input: $x = 10 \implies 	ext{Result } = 1$).
  - *Path 2 (False Branch):* $1 	o 2 	o 4 	o 5$ (Test Input: $x = -5 \implies 	ext{Result } = -1$).
  *(Executing these two paths guarantees 100% statement and 100% branch coverage).*

---

### <a id="paper-2-question-5c"></a>Question 5(c) [2 Marks]
> **Consider a project with the following functional units:**
> - Number of user inputs = 50
> - Number of user outputs = 35
> - Number of user enquiries = 40
> - Number of user files = 04
> - Number of external interfaces = 06
> **Assume all complexity adjustment factors and weighting factors are average. Compute the function points for the project.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Standard Function Point Analysis (FPA) computation.
- **Given Parameters:**
  - External Inputs ($	ext{EI}$) $= 50$
  - External Outputs ($	ext{EO}$) $= 35$
  - External Inquiries ($	ext{EQ}$) $= 40$
  - Internal Logical Files ($	ext{ILF}$) $= 4$
  - External Interface Files ($	ext{EIF}$) $= 6$
  - Complexity weighting: **Average** for all components.
  - Complexity adjustment factors: **Average** (each of the 14 GSCs is rated average $= 3$).

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Average Complexity Weights Table:**
  - $	ext{EI} = 4$
  - $	ext{EO} = 5$
  - $	ext{EQ} = 4$
  - $	ext{ILF} = 10$
  - $	ext{EIF} = 7$
- **Unadjusted Function Points (UFP):**
  $$	ext{UFP} = (50 	imes 4) + (35 	imes 5) + (40 	imes 4) + (4 	imes 10) + (6 	imes 7)$$
- **Value Adjustment Factor (VAF):**
  - If all 14 GSCs are "average", then each $F_i = 3$:
    $$	ext{TDI} = \sum_{i=1}^{14} 3 = 14 	imes 3 = 42$$
    $$	ext{VAF} = 0.65 + 0.01 	imes (42) = 1.07$$
  *(Note: In some exam evaluation schemes, "average adjustment" is interpreted as unadjusted or nominal $	ext{VAF} = 1.0$. We will explicitly calculate both).*

#### 3. Model Exam Answer (To Write in Exam)

##### Step-by-Step Function Point Calculation

###### Step 1: Calculate Unadjusted Function Points (UFP)
Using standard IFPUG Average Complexity Weights:
- $	ext{EI (External Inputs)} = 50 	imes 4 = 200$
- $	ext{EO (External Outputs)} = 35 	imes 5 = 175$
- $	ext{EQ (External Enquiries)} = 40 	imes 4 = 160$
- $	ext{ILF (User Internal Files)} = 4 	imes 10 = 40$
- $	ext{EIF (External Interfaces)} = 6 	imes 7 = 42$

$$	ext{UFP} = 200 + 175 + 160 + 40 + 42 = \mathbf{617 	ext{ UFP}}$$

---

###### Step 2: Calculate Value Adjustment Factor (VAF)
- Since all 14 General System Characteristics (GSCs) have **average influence ($F_i = 3$)**:
  $$	ext{Total Degree of Influence (TDI)} = 14 	imes 3 = \mathbf{42}$$
  $$	ext{VAF} = 0.65 + 0.01 	imes (	ext{TDI}) = 0.65 + 0.01(42) = 0.65 + 0.42 = \mathbf{1.07}$$

---

###### Step 3: Compute Adjusted Function Points (FP)
$$	ext{FP} = 	ext{UFP} 	imes 	ext{VAF} = 617 	imes 1.07 = \mathbf{660.19 	ext{ FP} pprox 660 	ext{ FP}}$$

*(Note: If the baseline unadjusted nominal VAF = 1.0 is assumed, $	ext{FP} = 617 	imes 1.0 = \mathbf{617 	ext{ FP}}$).*

---
# Paper 3: Mid-Semester Examination 2025–2026
**Course Code:** CSN-15101 | **Course Name:** Software Engineering & Project Management  
**Programme:** B.Tech (Semester V, Computer Science & Engineering) | **Max Marks:** 25 | **Duration:** 90 Minutes  

---

### <a id="paper-3-question-1"></a>Question 1 [4 Marks]
> **What is Software? Write down the characteristics of software. Differentiate between Program and Software. Explain the Prototype Model.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Foundational question covering the definition of software, engineering characteristics (vs. physical manufacturing), program vs. software differentiation, and a complete explanation of the Prototyping life cycle model.
- **Four Distinct Deliverables Required:**
  1. Definition of Software (IEEE definition).
  2. Distinctive characteristics of software (does not wear out, custom engineered, intangible).
  3. Structured differentiation table between Program and Software.
  4. Detailed explanation of Prototype Model (Phases, throwaway vs. evolutionary, pros, cons, and diagram).

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **What is Software?** IEEE Standard 610.12 defines software as: *"Computer programs, procedures, and possibly associated documentation and data pertaining to the operation of a computer system."*  
  Software is not just raw `.c` or `.py` files. It is an engineered package: $\text{Software} = \text{Programs} + \text{Data Structures} + \text{Documentation} + \text{Operating Procedures}$.
- **Hardware vs. Software Failure Curves:**
  Hardware exhibits the classic "bathtub curve": high infant mortality failures initially, followed by a long flat period of low failure rate, and finally wear-out failures caused by friction, thermal stress, and physical fatigue.  
  Software does not wear out physically. However, software deteriorates over time because repeated maintenance patches, bug fixes, and feature additions introduce unintended side effects, causing the failure rate curve to spike upward (**software aging / architectural erosion**).
- **Prototyping Model:** Instead of writing hundreds of pages of abstract specifications, engineers build a mock version (prototype) to give users concrete hands-on experience, converting ambiguous user ideas into well-defined requirements.

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Definition of Software
Software is an engineered collection of **executable computer programs**, associated **data structures** that enable the programs to manipulate information, and accompanying **documentation** (specifications, architectural design manuals, user guides, test plans, and installation procedures) required to operate and maintain the system.

##### 2. Characteristics of Software
1. **Software is Engineered, Not Manufactured:**
   - Hardware incurs heavy physical manufacturing, assembly, and materials costs. Once software is engineered, the marginal cost of manufacturing (duplication) is virtually zero.
2. **Software Does Not "Wear Out":**
   - Unlike hardware, software does not suffer from physical friction, corrosion, or thermal wear-out.
   - However, software degrades due to **architectural erosion**: repeated unstructured maintenance changes introduce latent faults and increase complexity over time.
3. **Software is Custom-Built and Complex:**
   - Although component reuse is expanding, the majority of industrial software requires custom business logic integration. Software complexity scales non-linearly with size.

##### 3. Difference Between Program and Software
| Dimension | Program | Software / Software Product |
| :--- | :--- | :--- |
| **Definition** | A set of coded instructions written to execute a specific algorithm or calculation. | A complete package comprising programs, data structures, operating procedures, and comprehensive documentation. |
| **Scale & Scope** | Small in size; typically authored by an individual programmer for personal/academic use. | Massive in scale; engineered by large multi-disciplinary teams for enterprise or commercial operations. |
| **Documentation** | Negligible or non-existent; code is self-contained. | Rigorous and extensive: IEEE 830 SRS, IEEE 1016 SDD, Test Plans, API docs, User Manuals. |
| **User Interface** | Primitive, command-line, or non-standardized. | Highly engineered, standardized, accessible, and user-tested (UI/UX). |
| **Development Approach** | Ad-hoc coding and debugging without lifecycle discipline. | Systematic adherence to defined SDLC models, formal quality gates, and configuration baselines. |
| **Maintenance** | Discarded or rewritten when errors occur. | Supported by formal change management (CCB) and maintained over decades. |

##### 4. The Prototype Model
- **Concept:** An iterative development lifecycle where an initial working mock-up (prototype) of the system is rapidly constructed to clarify ambiguous requirements, evaluate user interfaces, and establish technical feasibility before full-scale engineering begins.

```
       [ 1. Quick Requirements Gathering ]
                       │
                       ▼
             [ 2. "Quick Design" ]
                       │
                       ▼
             [ 3. Build Prototype ]
                       │
                       ▼
          [ 4. User Hands-On Evaluation ]
                       │
         ┌─────────────┴─────────────┐
         ▼                           ▼
[ Requirements Unclear ]    [ Prototype Approved ]
 (Iterate Back to Step 2)            │
                                     ▼
                      [ 5. Engineer Final Product ]
```

- **Phases:**
  1. *Quick Requirements:* High-level identification of basic user needs and scope boundaries.
  2. *Quick Design:* Rapid modeling focusing exclusively on visible user interfaces and high-level workflows.
  3. *Build Prototype:* Fast construction using CASE tools, mock data, and rapid application frameworks.
  4. *Customer Evaluation & Feedback:* Users interact directly with the screens, providing immediate feedback on usability and business rules.
  5. *Refinement & Construction:* The cycle repeats until requirements are stabilized.
- **Two Flavors of Prototypes:**
  - *Throwaway Prototype:* Built solely to explore requirements and discarded once specifications are frozen; the final product is built cleanly from scratch.
  - *Evolutionary Prototype:* Built with proper architectural foundations and iteratively refined until it becomes the production system.
- **Advantages:** Drastically reduces requirements misunderstanding; engages users actively; clarifies complex UI workflows early.
- **Limitations:** Customers may mistake a UI demo for a finished product; developers may be tempted to deploy messy throwaway code directly to production.

---

### <a id="paper-3-question-2"></a>Question 2 [5 Marks]
> **Draw the DFD (Data Flow Diagram) for Online Hostel Management system up to level 2 and Explain the Use case Diagram with example. (Write down all the consideration if any).**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Major modeling question testing both Structured Analysis (DFDs: Level 0, Level 1, Level 2) and Object-Oriented Analysis (UML Use Case Modeling).
- **Two Major Parts Required:**
  1. *DFD for Online Hostel Management System:*
     - Level 0 (Context Diagram): Show external entities (Student, Warden/Admin, Accounts) and single system process.
     - Level 1 DFD: Decompose into 4–5 core functional subsystems (Registration, Room Allocation, Fee Payment, Complaint Management) and internal data stores.
     - Level 2 DFD: Decompose one complex process (e.g., Process 2.0: Room Allocation) into sub-processes (Verify Eligibility, Check Vacancy, Assign Room, Update Ledger).
  2. *UML Use Case Diagram:* Explanation of Actors, Use Cases, System Boundary, `<<include>>`, `<<extend>>`, with a concrete example diagram.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **DFD Construction Rules:**
  - *Balancing:* Net inputs and outputs of parent bubble in Level 1 must match the child Level 2 boundary.
  - *Conservation of Data:* No black holes (inputs with no outputs), no miracles (outputs with no inputs).
  - External entities cannot connect directly to data stores or other external entities.

#### 3. Model Exam Answer (To Write in Exam)

##### Part A: Data Flow Diagrams (DFDs) for Online Hostel Management System

###### 1. Level 0: Context Analysis Diagram
- **External Entities:** Student, Hostel Warden (Admin), Accounts Department.
- **Central Process:** `0.0 Online Hostel Management System`.

```
                    [ Student ]
                     │       ▲
 (Application Info,  │       │ (Allocation Status,
  Fee Details,       │       │  Fee Receipt,
  Complaints)        ▼       │  Mess Card)
             ┌─────────────────────────┐
             │           0.0           │
             │      Online Hostel      │
             │    Management System    │
             └─────────────────────────┘
              ▲       │       │       ▲
  (Approved   │       │       │       │ (Dues
   Allotment, │       ▼       ▼       │  Clearance,
   Action on  │   [ Warden ] [ Accounts ] Fee Update)
   Complaints)│   (Admin)
```

---

###### 2. Level 1 DFD: Subsystem Functional Decomposition
Decomposing `Process 0.0` into 4 cohesive functional processes:
1. `1.0 Student Registration & Verification`
2. `2.0 Room Allocation & Bed Assignment`
3. `3.0 Fee Payment & Ledger Processing`
4. `4.0 Maintenance & Complaint Management`

- **Internal Data Stores:**
  - `D1: Student_Store`
  - `D2: Room_Inventory_Store`
  - `D3: Fee_Ledger_Store`
  - `D4: Complaint_Store`

```
   [ Student ] ──► (1.0 Registration) ──► [ D1: Student_Store ]
                          │
                          ▼ (Verified Student ID)
   [ Warden ]  ──► (2.0 Room Allocation) ◄──► [ D2: Room_Inventory_Store ]
                          │
                          ▼ (Allotment Details)
   [ Student ] ──► (3.0 Fee Payment)    ◄──► [ D3: Fee_Ledger_Store ]
                          │                  ▲
                          └──────────────────┘ (Fee Receipt to Accounts)
                          
   [ Student ] ──► (4.0 Complaint Mgmt) ◄──► [ D4: Complaint_Store ] ──► [ Warden ]
```

---

###### 3. Level 2 DFD: Detailed Decomposition of Process 2.0 (Room Allocation)
Decomposing `2.0 Room Allocation` into its internal constituent steps:
- `2.1 Verify Student Eligibility` (Reads `D1: Student_Store`).
- `2.2 Check Room & Bed Vacancy` (Reads `D2: Room_Inventory_Store`).
- `2.3 Assign Room and Generate Allotment Slip` (Updates `D2: Room_Inventory_Store`).
- `2.4 Notify Student and Accounts` (Sends allotment confirmation).

```
[ Verified Student Data ]
         │
         ▼
 ┌───────────────┐
 │ 2.1 Verify    │◄─── [ D1: Student_Store ]
 │ Eligibility   │
 └───────┬───────┘
         │ (Eligible Student)
         ▼
 ┌───────────────┐
 │ 2.2 Check     │◄─── [ D2: Room_Inventory_Store ]
 │ Room Vacancy  │
 └───────┬───────┘
         │ (Vacant Bed Available)
         ▼
 ┌───────────────┐
 │ 2.3 Assign    │───► [ D2: Room_Inventory_Store ] (Update Vacancy Count)
 │ Bed & Allot   │
 └───────┬───────┘
         │ (Allotment Record)
         ▼
 ┌───────────────┐
 │ 2.4 Notify    │───► To Student: Allotment Slip
 │ Student & Fee │───► To Process 3.0: Generate Fee Demand
 └───────────────┘
```

---

##### Part B: UML Use Case Diagram Explanation & Example

##### 1. Use Case Concepts
- **Actor:** An external entity (human, external system, device) interacting with the system.
- **Use Case:** An observable unit of end-to-end functionality delivering business value to an actor.
- **System Boundary:** A rectangle delimiting what is internal to the application from external actors.
- **Relationships:**
  - *Association:* Solid line connecting Actor to Use Case.
  - *`<<include>>`:* Mandatory, unconditional subflow. The base use case cannot complete without executing the included use case (e.g., `BookRoom` includes `AuthenticateUser`).
  - *`<<extend>>`:* Optional, conditional subflow that executes only if a specific extension point condition occurs (e.g., `BookRoom` extended by `RequestSpecialAccommodation`).

##### 2. Example Use Case Diagram (Hostel Management)
```
  [ Student ]                                              [ Warden (Admin) ]
       │                                                           │
       ├──► ( Authenticate / Login ) ◄─────────────────────────────┤
       │           ▲                                               │
       │           │ <<include>>                                   │
       ├──► ( Apply for Hostel Room )                              │
       │           ▲                                               │
       │           │ <<extend>> (Special Needs)                    │
       │    ( Request Single Room / AC )                           │
       │                                                           │
       ├──► ( Pay Hostel & Mess Fee ) ──► [ Accounts System ]      ├──► ( Manage Room Inventory )
       │                                                           │
       └──► ( Lodge Maintenance Complaint ) ───────────────────────┴──► ( Assign Maintenance Staff )
```

---

### <a id="paper-3-question-3"></a>Question 3 [4 Marks]
> **What is the need of software Project Planning in software Development? Explain the COCOMO I Model.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates understanding of project planning essentials followed by an authoritative explanation of Barry Boehm's COCOMO I model.
- **Two Clear Halves Required:**
  1. *Need for Software Project Planning:* Why planning is vital (preventing resource wastage, scope creep, missed deadlines, cost overruns).
  2. *Explanation of COCOMO I:* Three development modes (Organic, Semidetached, Embedded), governing equations, coefficients, and limitations.

#### 2. Model Exam Answer (To Write in Exam)

##### 1. Need for Software Project Planning
Software project planning is the foundational managerial activity performed prior to technical construction. It is essential because:
1. **Prevents Cost Overruns and Schedule Slippage:** Provides quantitative estimates of effort, calendar time, and staffing requirements (using models like COCOMO and PERT/CPM).
2. **Defines Resource Allocation & Work Breakdown (WBS):** Decomposes complex scope into discrete, manageable work packages with assigned owners and budget allocations.
3. **Facilitates Proactive Risk Management:** Identifies potential technical, personnel, and environmental risks early (RMMM), establishing mitigation buffers before crises emerge.
4. **Establishes Tracking Baselines:** Generates the performance measurement baseline required to control execution using Earned Value Management (EVM).

##### 2. Explanation of COCOMO I (Constructive Cost Model - Barry Boehm, 1981)
COCOMO 1 is an empirical algorithmic estimation model that predicts software development effort and schedule based on estimated delivered source lines of code (**KLOC**).

###### A. The Three Development Modes
1. **Organic Mode:**
   - Small, experienced teams working in a familiar in-house environment with well-understood, stable requirements.
   - Minimal hardware constraints; relaxed schedule. Size typically $< 50 \text{ KLOC}$.
2. **Semidetached Mode:**
   - Intermediate project scale; team has mixed experience on similar systems.
   - Partially rigid constraints; medium complexity. Size typically $50 \text{ to } 300 \text{ KLOC}$.
3. **Embedded Mode:**
   - Software must be developed within tight hardware, software, and operational interfaces (e.g., flight avionics, medical respirators).
   - Highly complex, unalterable regulatory requirements; changing specifications is expensive.

###### B. Governing Equations of Basic COCOMO
$$\text{Effort } (E) = a \times (\text{KLOC})^b \quad \text{[Person-Months, PM]}$$
$$\text{Development Time } (T_{\text{dev}}) = c \times (E)^d \quad \text{[Calendar Months]}$$
$$\text{Average Staff Size } = \frac{E}{T_{\text{dev}}} \quad \text{[Persons]}$$
$$\text{Productivity } = \frac{\text{KLOC}}{E} \quad \text{[KLOC / PM]}$$

###### C. Coefficients Table
| Project Mode | $a$ | $b$ | $c$ | $d$ |
| :--- | :---: | :---: | :---: | :---: |
| **Organic** | 2.4 | 1.05 | 2.5 | 0.38 |
| **Semidetached** | 3.0 | 1.12 | 2.5 | 0.35 |
| **Embedded** | 3.6 | 1.20 | 2.5 | 0.32 |

- *Intermediate COCOMO:* Refines Basic COCOMO by multiplying effort by an **Effort Adjustment Factor (EAF)** derived from 15 Cost Drivers ($E = a \cdot (\text{KLOC})^b \times \text{EAF}$).

---

### <a id="paper-3-question-4"></a>Question 4 [3 Marks]
> **What is the need of SRS Document in software development? Write down all the required points for IEEE 830-1993 SRS (Software requirement Specification) standard.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** High-yield question testing why the SRS is the central contract in software engineering and demanding the exact structural outline and quality characteristics of IEEE 830-1993.
- **Two Clear Parts Required:**
  1. *Need for the SRS Document:* Legal contract, architectural blueprint, test baseline, cost estimation anchor.
  2. *Required Points for IEEE 830-1993:* The 8 quality characteristics and the standard 4-section structural table of contents.

#### 2. Model Exam Answer (To Write in Exam)

##### 1. Need for the SRS Document
1. **Contractual Agreement & Scope Freeze:** Establishes a formal, legally binding consensus between customer and developers, preventing uncontrolled scope creep.
2. **Foundational Blueprint for Architectural Design:** Systems architects rely directly on the SRS to construct the Software Design Description (IEEE 1016 SDD).
3. **Authoritative Baseline for Testing & Validation:** Quality assurance engineers author Acceptance Test Plans directly from the functional and non-functional requirements in the SRS.
4. **Anchor for Cost, Effort & Schedule Estimation:** Sizing via Function Points or WBS requires unambiguous requirements boundaries defined in the SRS.

##### 2. Required Points for IEEE 830-1993 Standard

###### A. Eight Mandatory Quality Characteristics of an SRS:
1. **Correct:** Every requirement stated represents a genuine stakeholder need.
2. **Unambiguous:** Every requirement has exactly one interpretation.
3. **Complete:** Encompasses all functional requirements, responses to invalid inputs, and constraints.
4. **Consistent:** Contains no conflicting requirements across clauses.
5. **Ranked for Importance / Stability:** Requirements carry priority tags (Essential, Conditional, Optional).
6. **Verifiable (Testable):** There exists an objective, finite process to prove compliance.
7. **Modifiable:** Structured and styled so changes can be made completely and easily.
8. **Traceable:** The origin of each requirement is clear, facilitating backward and forward referencing.

###### B. Standard Structural Outline (IEEE 830-1993):
```
1. Introduction
   1.1 Purpose
   1.2 Scope of the Software
   1.3 Definitions, Acronyms, and Abbreviations
   1.4 References
   1.5 Overview of the Document
2. Overall Description
   2.1 Product Perspective (System, hardware, software, communication interfaces)
   2.2 Product Functions (High-level summary of major services)
   2.3 User Characteristics (Technical competence, operational constraints)
   2.4 General Constraints (Regulatory, security, reliability limits)
   2.5 Assumptions and Dependencies
3. Specific Requirements
   3.1 External Interface Requirements (User, Hardware, Software, Network interfaces)
   3.2 Functional Requirements (Detailed inputs, processing transformations, outputs, error handling)
   3.3 Performance Requirements (Throughput, response latency, concurrency)
   3.4 Design Constraints (Programming language, standard compliance)
   3.5 Software System Attributes (Reliability, Availability, Security, Maintainability, Portability)
4. Supporting Information (Appendices, Index)
```

---

### <a id="paper-3-question-5"></a>Question 5 [5 Marks]
> **Explain the Top down Design and Bottom-Up Design Approaches. Write down all the required points for IEEE 1016-1998 SDD (Software Design Description) standard.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Major design methodology question testing Top-Down vs. Bottom-Up architectural synthesis, followed by the complete IEEE 1016-1998 SDD structural standard and required viewpoints.
- **Two Major Parts Required:**
  1. *Top-Down vs. Bottom-Up Design:* Operational mechanism, pros, cons, and appropriate usage scenarios.
  2. *IEEE 1016-1998 SDD Standard:* The standard structure and the 6 mandatory design viewpoints.

#### 2. Model Exam Answer (To Write in Exam)

##### Part A: Top-Down vs. Bottom-Up Design Approaches

```
     [ TOP-DOWN DESIGN ]                     [ BOTTOM-UP DESIGN ]
       High-Level System                        High-Level System
              │                                         ▲
              ▼ (Decomposition)                         │ (Synthesis / Assembly)
      Subsystem Modules                        Subsystem Modules
              │                                         ▲
              ▼                                         │
    Primitive Operations                     Reusable Utility Modules
```

1. **Top-Down Design Approach (Functional Decomposition):**
   - *Concept:* Begins at the highest level of abstraction (the macro system function) and systematically decomposes it into major subsystems, then into smaller modules, down to primitive functions.
   - *Advantages:* Preserves the global system view; ensures all requirements map to components; exposes architectural structure and interfaces early.
   - *Disadvantages:* Postpones implementation details; low-level utility libraries and database access layers are discovered late; assumes problem domain is stable.
   - *Best Fit:* Novel, large enterprise systems with stable requirements.

2. **Bottom-Up Design Approach (Component Synthesis):**
   - *Concept:* Begins with low-level, reusable basic components, data structures, and utility libraries, progressively composing and integrating them into higher-level subsystems until the overall application is built.
   - *Advantages:* Promotes high code reuse; thoroughly tests foundational data structures early; produces robust primitive building blocks.
   - *Disadvantages:* Difficult to anticipate how primitive components will mesh into high-level business goals; high risk of building unnecessary features.
   - *Best Fit:* Re-engineering projects, systems with heavy legacy component reuse, and utility framework development.

---

##### Part B: IEEE 1016-1998 Standard for Software Design Descriptions (SDD)
The SDD records the architectural decisions, component specifications, and design rationale.

###### 1. Standard Structural Outline of IEEE 1016-1998:
```
1. Introduction
   1.1 Purpose
   1.2 Scope
   1.3 Definitions, Acronyms, and Abbreviations
2. References
3. Decomposition Description (Subsystems, modules, concurrent processes)
4. Dependency Description (Inter-module linkages, invocation graphs)
5. Interface Description (Public method signatures, parameter types, error codes)
6. Detailed Design (Component-level algorithms, data structures, pseudocode)
```

###### 2. Six Required Design Viewpoints under IEEE 1016:
1. **Context Viewpoint:** Defines system boundary, interacting external systems, and deployment environment.
2. **Composition (Decomposition) Viewpoint:** Identifies major subsystems, components, and module hierarchy.
3. **Logical Viewpoint:** Details static classes, interfaces, inheritance hierarchies, and data models.
4. **Dependency Viewpoint:** Details compile-time, build-time, and runtime invocation dependencies between modules.
5. **Interface Viewpoint:** Formally specifies component API contracts (method signatures, parameter types, return values, preconditions, postconditions, and exception protocols).
6. **Detailed Design Viewpoint:** Specifies algorithms, internal data structures, state machines, and pseudocode for each individual module.

---

### <a id="paper-3-question-6"></a>Question 6 [4 Marks]
> **Write down the name of Two Software Engineering Tools and Explain one Selected software Engineering Tool in detail.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates practical awareness of Computer-Aided Software Engineering (CASE) and modern software engineering tooling.
- **Two Required Elements:**
  1. Name at least two prominent software engineering tools across different SDLC disciplines.
  2. Select one tool and explain it thoroughly (Architecture, key features, workflows, and role in modern engineering).

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
Software Engineering tools automate lifecycle phases:
- *Version Control / SCM:* **Git** (distributed version control), SVN.
- *Issue Tracking / Project Planning:* **JIRA**, Bugzilla, Trello.
- *Continuous Integration / Build Automation:* **Jenkins**, GitHub Actions, GitLab CI.
- *Static Code Analysis / Quality Gates:* **SonarQube**.
- *Testing & Test Automation:* **Selenium**, JUnit, Postman.

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Two Prominent Software Engineering Tools
1. **Git:** A distributed Version Control and Software Configuration Management (SCM) tool.
2. **JIRA:** An enterprise Project Management, Issue Tracking, and Agile (Scrum/Kanban) workflow tool.

---

##### 2. In-Depth Explanation of Selected Tool: Git (Distributed Version Control)

###### A. Core Purpose and Architecture
Git is a distributed version control system engineered by Linus Torvalds. Unlike centralized systems (CVS, SVN), **every developer's local workstation maintains a complete, independent clone of the entire repository history**, enabling fast offline commits, branching, and cryptographic history integrity.

```
[ Working Directory ] ──(git add)──► [ Staging Area / Index ] ──(git commit)──► [ Local Repository (.git) ]
         ▲                                                                                 │
         └──────────────────────── (git pull / fetch) ◄────────────────── (git push) ─────┘
                                                                           │
                                                                           ▼
                                                              [ Remote Repository (GitHub / GitLab) ]
```

###### B. Key Features of Git:
1. **Three-Tier Architecture (Working Tree, Index/Staging, Repository):**
   - Allows fine-grained staging of code changes (`git add -p`) before creating an atomic commit (`git commit`).
2. **Lightweight, Inexpensive Branching and Merging:**
   - Branches are merely 41-byte pointers to specific commit hashes. Creating, switching, and merging branches occurs in milliseconds, enabling feature-branch workflows.
3. **Cryptographic Integrity via SHA-1/SHA-256 Hashing:**
   - Every file, commit, and tree is cryptographically hashed into an immutable Directed Acyclic Graph (DAG). History cannot be modified without altering all subsequent hashes.
4. **Distributed Collaboration & Distributed Resilience:**
   - No single point of failure; if a remote server crashes, any developer's local repository can restore the entire project history.

###### C. Role in Modern Software Engineering
- Serves as the backbone of **Continuous Integration (CI/CD)**: Code pushed to Git automatically triggers automated unit tests, static code analysis quality gates, container packaging, and deployment pipelines.
- Supports **Peer Code Reviews via Pull Requests (PRs)**, ensuring static verification and code quality standards before changes enter the production baseline.

---
# Paper 4: End-Semester Examination 2025–2026
**Course Code:** CSN-15101 | **Course Name:** Software Engineering & Project Management  
**Programme:** B.Tech (Semester V, Computer Science & Engineering) | **Max Marks:** 50 | **Duration:** 2.50 Hours  

---

### <a id="paper-4-question-1"></a>Question 1 [5 Marks]
> **What is Software Engineering? Differentiate between Software Engineering and Software Project Management. Differentiate between System Software and Application Software. Explain the Spiral Model.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Comprehensive opening 5-mark question covering core definitions, two distinct differentiations (SE vs. SPM, System vs. Application software), and a complete explanation of Barry Boehm's Spiral Model.
- **Four Clear Sub-Parts Required:**
  1. Definition of Software Engineering (IEEE definition).
  2. Tabular differentiation: Software Engineering vs. Software Project Management.
  3. Tabular differentiation: System Software vs. Application Software.
  4. Detailed explanation of Spiral Model (Barry Boehm, radial/angular dimensions, 4 quadrants, meta-model nature, diagram).

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Software Engineering vs. Project Management:**
  - Software Engineering is the technical *how*: architectural patterns, coding paradigms, refactoring, formal verification, and unit testing.
  - Software Project Management is the organizational *when, who, and how much*: budgeting, scheduling, risk tracking (RMMM), staffing, and milestone reporting.
- **System Software vs. Application Software:**
  - System software manages hardware resources and provides a base platform (OS kernels, device drivers, compilers).
  - Application software solves direct end-user domain problems (ERP, banking portals, CAD).
- **The Spiral Model (Barry Boehm, 1988):**
  - A risk-driven lifecycle model. Unlike Waterfall or Prototyping, the number of development cycles is not fixed. Development proceeds through a continuous spiral.
  - *Radial Dimension ($r$):* Represents cumulative cost incurred so far.
  - *Angular Dimension ($\theta$):* Represents overall progress made in completing each spiral cycle.

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Definition of Software Engineering
Software Engineering is defined by IEEE Standard 610.12 as **the systematic, disciplined, and quantifiable approach to the development, operation, and maintenance of software; that is, the application of engineering principles to software development**.

##### 2. Difference Between Software Engineering (SE) and Software Project Management (SPM)
| Dimension | Software Engineering (SE) | Software Project Management (SPM) |
| :--- | :--- | :--- |
| **Primary Focus** | Technical construction, architectural integrity, and code quality. | Planning, monitoring, budgeting, staffing, and risk governance. |
| **Guiding Objective** | Build a technically correct, maintainable, and robust software product. | Deliver the product on time, within approved budget, and according to contract. |
| **Core Activities** | Requirements modeling, detailed design, coding, unit testing, refactoring. | Effort estimation (COCOMO), scheduling (PERT/CPM), tracking (EVM), RMMM. |
| **Key Metrics** | Cyclomatic complexity, code coverage, defect density, response latency. | Cost Variance (CV), Schedule Variance (SV), SPI, CPI, Burn-rate, Staff turnover. |

##### 3. Difference Between System Software and Application Software
| Dimension | System Software | Application Software |
| :--- | :--- | :--- |
| **Purpose** | Manages hardware resources and provides a platform for other software to run. | Executes specific business tasks or user workflows directly. |
| **Execution Environment** | Interacts directly with CPU, memory, and hardware peripherals (Kernel, Ring 0). | Executes on top of operating systems and application runtimes (User space, Ring 3). |
| **Interaction** | Primarily machine-to-machine via system calls and low-level drivers. | Direct human-to-computer interaction via graphical interfaces (UI/UX). |
| **Examples** | Linux Kernel, Windows OS, Compilers, Device Drivers, Hypervisors. | Banking ERP, Web Browsers, Hospital Management Systems, Mobile Apps. |

##### 4. The Spiral Model (Barry Boehm)
The Spiral Model is an evolutionary, **risk-driven** software development process model where lifecycle activities are structured as a continuous expanding spiral.

```
                  Quadrant 1: Objective Setting & Alternatives
                                      │
                                      ▼
           ┌──────────────────────────┬──────────────────────────┐
           │ Q1: Determine Objectives │ Q2: Identify & Resolve   │
           │     Identify Constraints │     Risks (Prototyping)  │
           ├──────────────────────────┼──────────────────────────┤
           │ Q4: Plan Next Phase      │ Q3: Develop & Verify     │
           │     Review with Client   │     Next-Level Product   │
           └──────────────────────────┴──────────────────────────┘
                                      ▲
                                      │
                   Quadrant 4: Review & Next-Phase Planning
```

- **The Two Dimensions:**
  1. *Radial Distance ($r$):* Measures the **cumulative financial cost** incurred by the project up to the current cycle.
  2. *Angular Dimension ($\theta$):* Measures the **phase progress** achieved within the current loop.
- **The Four Quadrants of Each Cycle:**
  1. **Quadrant 1 (Top-Left) – Objective Determination:**
     - Identify cycle goals, operational constraints, and alternative design strategies.
  2. **Quadrant 2 (Top-Right) – Risk Assessment and Reduction:**
     - Evaluate technical and managerial risks; build risk-reducing prototypes, run simulations, and benchmark performance.
  3. **Quadrant 3 (Bottom-Right) – Development and Validation:**
     - Execute engineering construction (design, code, test) based on the appropriate model selected for that increment.
  4. **Quadrant 4 (Bottom-Left) – Review and Next-Phase Planning:**
     - Review progress with stakeholders; evaluate project viability; secure approval to begin the next spiral loop.
- **Why is it Called a Meta-Model?** It subsumes other models: a loop can execute Waterfall for a stable subsystem, Prototyping for an uncertain GUI, or Agile for a rapid module.

---

### <a id="paper-4-question-2"></a>Question 2 [5 Marks]
> **Draw the DFD (Data Flow Diagram) for Online railway E-ticketing system up to level 2 and Explain the UML Diagram with example (Write down all the consideration if any).**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Major modeling question testing functional decomposition via Structured Analysis (Railway E-ticketing DFD Levels 0, 1, 2) and Object-Oriented Analysis (UML Diagrams).
- **Two Major Deliverables Required:**
  1. *DFD for Railway E-Ticketing System:* Level 0 (Context), Level 1 (Passenger login, Train search, Booking/Seat allocation, Payment, Cancellation), and Level 2 detailed decomposition of Booking/Allocation.
  2. *UML Diagram Explanation & Example:* Explain UML diagrams (Structural vs. Behavioral) with a concrete Class and Sequence diagram example for the railway domain.

#### 2. Model Exam Answer (To Write in Exam)

##### Part A: Data Flow Diagrams for Online Railway E-Ticketing System

###### 1. Level 0: Context Diagram
- **External Entities:** Passenger, Payment Gateway, Railway Reservation Admin.
- **Central Process:** `0.0 Railway E-Ticketing System`.

```
                    [ Passenger ]
                     │       ▲
 (Search Query,      │       │ (Train Schedule,
  Passenger Details, │       │  Confirmed E-Ticket (PNR),
  Payment Info)      ▼       │  Cancellation Refund)
             ┌─────────────────────────┐
             │           0.0           │
             │   Railway E-Ticketing   │
             │         System          │
             └─────────────────────────┘
              ▲       │       │       ▲
  (Train      │       │       │       │ (Payment Auth,
   Timetable, │       ▼       ▼       │  Settlement
   Quota)     │   [ Admin ] [ Payment ]  Status)
              │             [ Gateway ]
```

---

###### 2. Level 1 DFD: Subsystem Functional Decomposition
Decomposing `0.0` into 4 cohesive functional processes:
1. `1.0 User Authentication & Profile Management`
2. `2.0 Train Search & Seat Availability Inquiry`
3. `3.0 Ticket Reservation & PNR Generation`
4. `4.0 Payment Gateway Processing`
5. `5.0 Ticket Cancellation & Refund Processing`

- **Internal Data Stores:**
  - `D1: Passenger_Store`
  - `D2: Train_Schedule_Store`
  - `D3: Seat_Inventory_Store`
  - `D4: Booking_Ledger (PNR Store)`

```
 [ Passenger ] ──► (1.0 Auth) ◄──► [ D1: Passenger_Store ]
                     │
                     ▼
 [ Passenger ] ──► (2.0 Train Search) ◄──► [ D2: Train_Schedule_Store ]
                     │                  ▲
                     ▼ (Selected Train) │
 [ Passenger ] ──► (3.0 Reservation) ◄──┴──► [ D3: Seat_Inventory_Store ]
                     │
                     ▼ (Payment Request)
 [ Payment GW ]◄─► (4.0 Payment) ──► [ D4: Booking_Ledger ] ──► (PNR to Passenger)
```

---

###### 3. Level 2 DFD: Decomposition of Process 3.0 (Ticket Reservation)
Decomposing `3.0 Reservation` into internal steps:
- `3.1 Validate Passenger Quota & Concession` (General/Tatkal/Senior Citizen).
- `3.2 Check Real-Time Seat Availability` (Reads `D3: Seat_Inventory_Store`).
- `3.3 Allocate Berth/Coach & Generate PNR` (Updates `D3: Seat_Inventory_Store`, writes `D4: Booking_Ledger`).
- `3.4 Dispatch E-Ticket via Email/SMS`.

```
[ Train & Passenger Input ]
            │
            ▼
 ┌──────────────────────┐
 │ 3.1 Validate Quota   │◄─── [ D1: Passenger_Store ]
 └──────────┬───────────┘
            │ (Valid Quota)
            ▼
 ┌──────────────────────┐
 │ 3.2 Check Seat       │◄─── [ D3: Seat_Inventory_Store ]
 │ Availability         │
 └──────────┬───────────┘
            │ (Seat Confirmed / Waitlist)
            ▼
 ┌──────────────────────┐
 │ 3.3 Allocate Berth   │───► [ D3: Seat_Inventory_Store ] (Decrement Seats)
 │ & Generate PNR       │───► [ D4: Booking_Ledger ] (Create PNR Record)
 └──────────┬───────────┘
            │
            ▼
 ┌──────────────────────┐
 │ 3.4 Dispatch         │───► To Passenger: E-Ticket PDF with PNR & Coach Details
 │ E-Ticket / SMS       │
 └──────────────────────┘
```

---

##### Part B: UML Diagram Explanation & Example

##### 1. Overview of Unified Modeling Language (UML)
UML is the industry standard visual modeling language for object-oriented systems:
- **Structural Diagrams (Static View):** Class Diagrams, Object Diagrams, Component Diagrams, Deployment Diagrams.
- **Behavioral Diagrams (Dynamic View):** Use Case Diagrams, Sequence Diagrams, State Machine Diagrams, Activity Diagrams.

##### 2. Concrete Example: UML Class Diagram for Railway Reservation
```
 ┌─────────────────────────┐               ┌─────────────────────────┐
 │        Passenger        │               │         Ticket          │
 ├─────────────────────────┤               ├─────────────────────────┤
 │ - passengerId: String   │ 1           * │ - pnrNumber: String     │
 │ - name: String          ├───────────────┤ - travelDate: Date      │
 │ - age: int              │ books         │ - totalFare: float      │
 │ - gender: char          │               │ - status: TicketStatus  │
 ├─────────────────────────┤               ├─────────────────────────┤
 │ + login(): boolean      │               │ + cancelTicket(): bool  │
 │ + bookTicket(): Ticket  │               │ + getStatus(): String   │
 └─────────────────────────┘               └────────────┬────────────┘
                                                        │
                                                        │ 1
                                                        ▼ belongs to
                                           ┌─────────────────────────┐
                                           │          Train          │
                                           ├─────────────────────────┤
                                           │ - trainNumber: int      │
                                           │ - trainName: String     │
                                           │ - source: String        │
                                           │ - destination: String   │
                                           ├─────────────────────────┤
                                           │ + checkAvailability()   │
                                           │ + updateSeats()         │
                                           └─────────────────────────┘
```

---

### <a id="paper-4-question-3"></a>Question 3 [5 Marks]
> **Write down the importance of COCOMO 1 Model in Software Project Planning. A Project size of 200 KLOC is to be developed. Software development team has average experience on similar type of projects. The project schedule is not very tight. Basic COCOMO co-efficient are as follow:**
> | Project | $a$ | $b$ | $c$ | $d$ |
> | :--- | :---: | :---: | :---: | :---: |
> | **Organic** | 2.4 | 1.05 | 2.5 | 0.38 |
> | **Semidetached** | 3.0 | 1.12 | 2.5 | 0.35 |
> | **Embedded** | 3.6 | 1.20 | 2.5 | 0.32 |
> **Calculate the Effort, Development time, Average Staff size and Productivity of the project.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Tests your ability to explain COCOMO's planning significance and execute a complete Basic COCOMO numerical with arithmetic accuracy.
- **Two Sub-Parts:**
  1. *Importance of COCOMO 1 in Planning:* Estimation of effort, timeline, staffing, and budget.
  2. *Numerical Solution:* Sizing $= 200 \text{ KLOC}$, team has average experience, schedule not tight $\implies$ **Semidetached Mode**. Compute Effort ($E$), Development Time ($T_{\text{dev}}$), Staff, and Productivity.

#### 2. Model Exam Answer (To Write in Exam)

##### 1. Importance of COCOMO 1 Model in Software Project Planning
1. **Provides Objective, Empirically Grounded Estimates:** Eliminates guesswork by replacing ad-hoc estimates with validated mathematical formulas derived from historical project data.
2. **Determines Project Staffing Curves:** Calculates the optimal average staff size, preventing Brooks's Law violations (over-staffing or under-staffing a project).
3. **Establishes Schedule and Milestone Baselines:** Provides realistic delivery schedules ($T_{\text{dev}}$), preventing management from committing to impossible client deadlines.
4. **Enables What-If Tradeoff Analysis:** Allows managers to evaluate the cost and schedule impacts of changing project scope (KLOC) or hiring more experienced staff (via Intermediate COCOMO cost drivers).

---

##### 2. Step-by-Step Numerical Solution

###### Step 1: Mode Selection
- Size $= 200 \text{ KLOC}$.
- Team has average experience on similar projects, and schedule constraints are moderate.
- **Mode:** **Semidetached Mode**.
- **Coefficients:**
  $$a = 3.0, \quad b = 1.12, \quad c = 2.5, \quad d = 0.35$$

---

###### Step 2: Calculate Effort ($E$)
$$E = a \times (\text{KLOC})^b = 3.0 \times (200)^{1.12} \text{ Person-Months (PM)}$$
- Evaluating $(200)^{1.12}$:
  $$\ln(200) \approx 5.298317$$
  $$1.12 \times 5.298317 = 5.934115$$
  $$e^{5.934115} \approx 377.71$$
$$E = 3.0 \times 377.71 = \mathbf{1133.13 \text{ Person-Months (PM)} \approx 1133 \text{ PM}}$$

---

###### Step 3: Calculate Nominal Development Time ($T_{\text{dev}}$)
$$T_{\text{dev}} = c \times (E)^d = 2.5 \times (1133.13)^{0.35} \text{ Calendar Months}$$
- Evaluating $(1133.13)^{0.35}$:
  $$\ln(1133.13) \approx 7.03274$$
  $$0.35 \times 7.03274 = 2.46146$$
  $$e^{2.46146} \approx 11.722$$
$$T_{\text{dev}} = 2.5 \times 11.722 = \mathbf{29.31 \text{ Calendar Months}}$$

---

###### Step 4: Calculate Average Staff Size ($\text{Staff}$)
$$\text{Staff} = \frac{E}{T_{\text{dev}}} = \frac{1133.13 \text{ PM}}{29.31 \text{ Months}} = \mathbf{38.66 \approx 39 \text{ Persons}}$$

---

###### Step 5: Calculate Productivity ($P$)
$$P = \frac{\text{KLOC}}{E} = \frac{200 \text{ KLOC}}{1133.13 \text{ PM}} = \mathbf{0.1765 \text{ KLOC / PM}} = \mathbf{176.5 \text{ LOC / Person-Month}}$$

---

##### Summary Table of Results
| Metric | Calculated Value | Units |
| :--- | :---: | :--- |
| **Project Mode Selected** | **Semidetached** | — |
| **Development Effort ($E$)** | **1133.13** | Person-Months (PM) |
| **Development Schedule ($T_{\text{dev}}$)** | **29.31** | Calendar Months |
| **Average Staff Size** | **38.66 ($\approx 39$)** | Persons |
| **Development Productivity** | **176.5** | LOC / Person-Month |

---

### <a id="paper-4-question-4"></a>Question 4 [5 Marks]
> **Write down the importance of SRS in Software Development. Write down all the required points for IEEE 830-1993 SRS (Software requirement Specification) standard.**

*(Note: Thoroughly answered under Paper 3, Question 4. We present the complete model answer here for self-contained reading).*

#### Model Exam Answer (To Write in Exam)

##### 1. Importance of the SRS in Software Development
1. **Contractual Scope Agreement:** Serves as the authoritative, legally binding agreement between the customer and developers, preventing scope creep.
2. **Foundational Blueprint for Architecture & Design:** Provides the exact functional and non-functional requirements used to construct the Software Design Description (IEEE 1016 SDD).
3. **Benchmark for Quality Assurance and Verification:** Test engineers author Acceptance Test Plans directly against SRS functional clauses.
4. **Anchor for Cost and Resource Estimation:** Sizing models (Function Points, WBS) require unambiguous functional boundaries defined in the SRS.

##### 2. Required Points for IEEE 830-1993 Standard

###### A. Eight Core Quality Characteristics:
1. **Correct:** Represents true stakeholder needs.
2. **Unambiguous:** Exactly one interpretation per requirement.
3. **Complete:** Includes all functions, input bounds, and exception responses.
4. **Consistent:** No conflicting statements between clauses.
5. **Ranked for Importance / Stability:** Prioritized as Essential, Conditional, or Optional.
6. **Verifiable (Testable):** Quantifiable acceptance criteria enabling binary pass/fail validation.
7. **Modifiable:** Structured and indexed for easy, consistent updates.
8. **Traceable:** Structured IDs allowing backward and forward referencing (RTM).

###### B. Standard Structure of IEEE 830-1993:
```
1. Introduction
   1.1 Purpose
   1.2 Scope
   1.3 Definitions, Acronyms, and Abbreviations
   1.4 References
   1.5 Overview of the Document
2. Overall Description
   2.1 Product Perspective
   2.2 Product Functions
   2.3 User Characteristics
   2.4 General Constraints
   2.5 Assumptions and Dependencies
3. Specific Requirements
   3.1 External Interface Requirements (UI, Hardware, Software, Communications)
   3.2 Functional Requirements (Inputs, Processing, Outputs, Error Handling)
   3.3 Performance Requirements (Response latency, Throughput, Concurrency)
   3.4 Design Constraints (Compliance, Language, Database)
   3.5 Software System Attributes (Reliability, Availability, Security, Maintainability, Portability)
4. Supporting Information (Appendices, Index)
```

---

### <a id="paper-4-question-5"></a>Question 5 [5 Marks]
> **Explain the Design frame work for software design. Write down all the required points for IEEE 1016-1998 SDD. Differentiate between Coupling and cohesion.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Comprehensive 5-mark question covering the 4-level Software Design Framework, the complete IEEE 1016-1998 SDD standard structure, and the classic Cohesion vs. Coupling differentiation.
- **Three Clear Deliverables:**
  1. *Software Design Framework:* The 4 levels (Architectural, Data, Interface, Component design).
  2. *IEEE 1016-1998 SDD Requirements:* Structure and viewpoints.
  3. *Coupling vs. Cohesion:* Tabular comparison and full 7-level spectrum hierarchy for each.

#### 2. Model Exam Answer (To Write in Exam)

##### 1. Software Design Framework
Software design is structured into **four progressive levels of design abstraction**:
1. **Architectural Design:** Defines the high-level structural framework: major subsystems, architectural patterns (Layered, Microservices, MVC), control flow, and hardware deployment topology.
2. **Data Design:** Translates domain entity models into normalized relational schemas, NoSQL document schemas, data structures, and database indexes.
3. **Interface Design:** Establishes communication protocols across three boundaries: User Interfaces (UI/UX ergonomics), External System Interfaces (REST APIs, message brokers), and Internal Component Interfaces (public method contracts).
4. **Component-Level Design:** Defines internal algorithms, state machines, logic flows, and pseudocode for individual classes and functions.

---

##### 2. Required Points for IEEE 1016-1998 SDD Standard
- **Standard Structural Outline:**
  1. Introduction (Purpose, Scope, Definitions)
  2. References
  3. Decomposition Description (Subsystems, modules, concurrent processes)
  4. Dependency Description (Inter-module call graphs and compile linkages)
  5. Interface Description (Method signatures, parameter types, error contracts)
  6. Detailed Design (Component-level algorithms, data structures)
- **Six Mandatory Viewpoints:**
  - *Context Viewpoint:* System boundaries and external connections.
  - *Composition Viewpoint:* High-level module hierarchy.
  - *Logical Viewpoint:* Static class diagrams and associations.
  - *Dependency Viewpoint:* Component invocation linkages.
  - *Interface Viewpoint:* Formal method signatures and API contracts.
  - *Detailed Design Viewpoint:* Algorithms and pseudocode.

---

##### 3. Difference Between Cohesion and Coupling
| Dimension | Cohesion | Coupling |
| :--- | :--- | :--- |
| **Scope of Measurement** | **Intra-Module:** Internal strength and single-mindedness of elements *within a single module*. | **Inter-Module:** Degree of interdependence and knowledge *between different modules*. |
| **Engineering Target** | **MAXIMIZE COHESION (Aim for High)** | **MINIMIZE COUPLING (Aim for Low)** |
| **Guiding Principle** | Every element inside the module should contribute exclusively to a single focused task. | Modules should communicate via minimal, explicit, and decoupled data interfaces. |
| **Impact on Quality** | High cohesion enhances readability, testability, and component reusability. | Low coupling prevents changes in one module from causing ripple-effect bugs in others. |

###### The Seven-Level Hierarchy Spectra:
- **Cohesion Spectrum (Worst to Best):**  
  $\text{Coincidental (Worst)} < \text{Logical} < \text{Temporal} < \text{Procedural} < \text{Communicational} < \text{Sequential} < \textbf{Functional (Best)}$
- **Coupling Spectrum (Worst to Best):**  
  $\text{Content / Pathological (Worst)} < \text{Common} < \text{External} < \text{Control} < \text{Stamp} < \text{Data} < \textbf{Message / None (Best)}$

---

### <a id="paper-4-question-6"></a>Question 6 [4 Marks]
> **What is software Metrics? Write down the category of the software Metrics. Differentiate between software reliability and hardware reliability.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates knowledge of measurement theory in software engineering, metrics taxonomy, and the fundamental physics/mechanics difference between software and hardware reliability.
- **Three Required Deliverables:**
  1. Definition of Software Metrics.
  2. Categories of Software Metrics (Product, Process, Project metrics).
  3. Structured differentiation table between Software Reliability and Hardware Reliability.

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Tom DeMarco's Axiom:** *\"You cannot control what you cannot measure.\"* Software metrics provide the quantitative basis for software engineering.
- **Hardware vs. Software Reliability:**
  - Hardware failures are physical. They are caused by mechanical friction, thermal expansion, oxidation, component fatigue, and manufacturing defects. Replacement restores reliability.
  - Software failures are design flaws. Software does not wear out. A software failure occurs because a dormant human design/logic error was activated by a specific input sequence. Replacing the software with an identical copy reproduces the exact same failure!

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Definition of Software Metrics
A Software Metric is a **quantitative measure of the degree to which a software system, component, or process possesses a given attribute** (IEEE definition). Metrics provide objective numerical evidence to estimate, monitor, and improve quality, productivity, and schedule adherence.

##### 2. Categories of Software Metrics
1. **Product Metrics:**
   - Measure the characteristics of the software deliverable itself.
   - *Size Metrics:* Lines of Code (LOC), Function Points (FP).
   - *Complexity Metrics:* Cyclomatic Complexity $V(G)$, Halstead Volume ($V$).
   - *Quality Metrics:* Defect Density, Mean Time To Failure (MTTF), Maintainability Index.
2. **Process Metrics:**
   - Measure the efficiency, maturity, and effectiveness of the software engineering process.
   - *Examples:* Defect Removal Efficiency (DRE), defect detection rate per inspection hour, lead time from commit to release.
3. **Project Metrics:**
   - Measure the operational execution of the project to assess schedule, effort, and budget health.
   - *Examples:* Cost Variance (CV), Schedule Variance (SV), Cost Performance Index (CPI), team sprint velocity, milestone completion rate.

---

##### 3. Difference Between Software Reliability and Hardware Reliability
| Attribute | Hardware Reliability | Software Reliability |
| :--- | :--- | :--- |
| **Root Cause of Failure** | Physical degradation, mechanical wear-and-tear, thermal stress, component fatigue, manufacturing flaws. | Conceptual human design errors, logic bugs, unhandled edge conditions, and specification flaws. |
| **Wear-Out Mechanism** | **Wears out physically over time** (exhibits the classic \"bathtub curve\"). | **Does NOT wear out.** Degrades only due to architectural erosion caused by side effects of repeated patches. |
| **Remedy Upon Failure** | Replacing the defective physical component restores the hardware to its original operational state. | Reinstalling the exact same software produces the identical failure; code must be re-engineered. |
| **Failure Distribution** | Governed by physical laws and stress distributions (Weibull/Exponential models). | Highly input-dependent; a dormant fault may hide for years until activated by a rare input combination. |
| **Environmental Impact** | Highly sensitive to temperature, humidity, vibration, and dust. | Immune to physical environment (operates identically regardless of temperature, assuming hardware holds). |

---

### <a id="paper-4-question-7"></a>Question 7 [4 Marks]
> **Explain the Path Testing. Draw Control Flow Graph for Triangle Program. Consider a program for determination of the nature of roots of quadratic equation. Its input is a triple of positive integers (Say $a, b, c$) and values may be from interval $[0, 100]$. The Program output may have one of the following words: [Not a quadratic equation, Real roots, Imaginary roots, Equal roots]. Design the boundary value test cases.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Multi-part testing question testing White-Box Path Testing concepts, Control Flow Graph (CFG) construction for the Triangle Program, and Boundary Value Analysis (BVA) test design for the Quadratic Equation Problem.
- **Three Distinct Tasks:**
  1. Explain Path Testing and Basis Path derivation.
  2. Draw CFG for the classic Triangle Classification Program.
  3. Design comprehensive BVA test cases for Quadratic Equation ($a, b, c \in [0, 100]$).

#### 2. In-Depth Foundational Theory (Zero-to-Expert Background)
- **Triangle Program:** Takes 3 sides $(a, b, c)$.
  - Step 1: Check triangle inequality ($a+b > c \land b+c > a \land c+a > b$). If False $\implies$ Not a triangle.
  - Step 2: Check if $a == b \land b == c \implies$ Equilateral.
  - Step 3: Check if $a == b \lor b == c \lor c == a \implies$ Isosceles.
  - Step 4: Else $\implies$ Scalene.
- **Quadratic Equation Program:** $a x^2 + b x + c = 0$.
  - If $a == 0 \implies$ **Not a quadratic equation** (it is a linear equation).
  - Discriminant: $D = b^2 - 4ac$.
    - If $D > 0 \implies$ **Real roots** (distinct real roots).
    - If $D == 0 \implies$ **Equal roots** (repeated real root).
    - If $D < 0 \implies$ **Imaginary roots** (complex roots).
  - Input boundaries: $a, b, c \in [0, 100]$. Single-fault BVA values: $\{0, 1, 50, 99, 100\}$.
  - Critical discriminant boundary: $b^2 - 4ac = 0$.

#### 3. Model Exam Answer (To Write in Exam)

##### 1. Explanation of Path Testing
Path Testing is a structural white-box testing technique that uses a program's Control Flow Graph (CFG) to design test cases that ensure **every linearly independent execution path through the program is traversed at least once**.
- The number of independent paths is defined by McCabe's Cyclomatic Complexity:
  $$V(G) = E - N + 2P = \text{Predicate Nodes} + 1$$
- Achieving basis path coverage guarantees 100% statement coverage and 100% branch coverage.

---

##### 2. Control Flow Graph (CFG) for Triangle Program
```c
// Triangle Program Logic
1. read(a, b, c);
2. if (a+b>c && b+c>a && c+a>b) {
3.     if (a == b && b == c)
4.         print("Equilateral");
5.     else if (a == b || b == c || c == a)
6.         print("Isosceles");
7.     else
8.         print("Scalene");
   } else {
9.     print("Not a Triangle");
   }
10. return;
```

```
                     [ Node 1: Input a, b, c ]
                                 │
                                 ▼
                     [ Node 2: Triangle Inequality? ]
                      │ (True)                   │ (False)
                      ▼                          │
            [ Node 3: a == b == c? ]             │
             │ (True)          │ (False)         │
             ▼                 ▼                 │
      [ Node 4: Equil ] [ Node 5: Isosceles? ]   │
             │           │ (True)    │ (False)   │
             │           ▼           ▼           │
             │    [ Node 6: Isosc ] [ Node 7: Scalene ]
             │           │           │           │
             └───────────┼───────────┘           ▼
                         │               [ Node 8: Not Triangle ]
                         ▼                       │
                   [ Node 9: Exit / Return ] ◄───┘
```

---

##### 3. Boundary Value Analysis (BVA) Test Cases for Quadratic Equation Program
- **Input Boundaries:** $a, b, c \in [0, 100]$.
- **Boundary Test Values:** Minimum ($0$), Just above min ($1$), Nominal ($50$), Just below max ($99$), Maximum ($100$).
- **Critical Internal Boundary:** Discriminant $D = b^2 - 4ac$.

| Test Case ID | $a$ | $b$ | $c$ | Discriminant $D = b^2 - 4ac$ | Boundary Condition Tested | Expected Output |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| **TC-01** | **0** | 50 | 50 | N/A ($a=0$) | Lower bound of $a$ ($a=0$ boundary) | **Not a quadratic equation** |
| **TC-02** | **1** | 50 | 50 | $2500 - 200 = 2300 > 0$ | Just above min $a$ ($a=1$, $D > 0$) | **Real roots** |
| **TC-03** | **50** | 50 | 50 | $2500 - 10000 = -7500 < 0$ | Nominal values ($D < 0$) | **Imaginary roots** |
| **TC-04** | **99** | 50 | 50 | $2500 - 19800 < 0$ | Just below max $a$ | **Imaginary roots** |
| **TC-05** | **100** | 50 | 50 | $2500 - 20000 < 0$ | Maximum bound of $a$ ($a=100$) | **Imaginary roots** |
| **TC-06** | 50 | **0** | 50 | $0 - 10000 < 0$ | Minimum bound of $b$ ($b=0$) | **Imaginary roots** |
| **TC-07** | 50 | **1** | 50 | $1 - 10000 < 0$ | Just above min $b$ ($b=1$) | **Imaginary roots** |
| **TC-08** | 50 | **99** | 50 | $9801 - 10000 = -199 < 0$ | Just below max $b$ | **Imaginary roots** |
| **TC-09** | 50 | **100** | 50 | $10000 - 10000 = \mathbf{0}$ | Maximum bound of $b$ ($D=0$ boundary!) | **Equal roots** |
| **TC-10** | 50 | 50 | **0** | $2500 - 0 = 2500 > 0$ | Minimum bound of $c$ ($c=0$, $D > 0$) | **Real roots** |
| **TC-11** | 50 | 50 | **1** | $2500 - 200 = 2300 > 0$ | Just above min $c$ ($c=1$, $D > 0$) | **Real roots** |
| **TC-12** | 50 | 50 | **99** | $2500 - 19800 < 0$ | Just below max $c$ | **Imaginary roots** |
| **TC-13** | 50 | 50 | **100** | $2500 - 20000 < 0$ | Maximum bound of $c$ ($c=100$) | **Imaginary roots** |
| **TC-14** | **1** | **2** | **1** | $4 - 4(1)(1) = \mathbf{0}$ | Discriminant Zero Boundary ($D=0$) | **Equal roots** |

---

### <a id="paper-4-question-8"></a>Question 8 [5 Marks]
> **Write down the importance of software Quality. Annual change traffic (ACT) for a software system is 15 % per year the development effort is 600 PMs .Compute an estimate for annual maintenance effort (AME) If life time of the project is 10 years. what is the total effort of the project?**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates software quality significance followed by Barry Boehm's Annual Change Traffic (ACT) maintenance effort calculation.
- **Given Parameters:**
  - Annual Change Traffic ($\text{ACT}$) $= 15\% = 0.15 \text{ per year}$
  - Initial Development Effort ($E_{\text{dev}}$) $= 600 \text{ Person-Months (PM)}$
  - Project Operational Lifetime ($T$) $= 10 \text{ Years}$
- **Formulas:**
  $$\text{Annual Maintenance Effort (AME)} = \text{ACT} \times E_{\text{dev}}$$
  $$\text{Total Maintenance Effort} = \text{AME} \times T$$
  $$\text{Total Lifetime Project Effort} = E_{\text{dev}} + \text{Total Maintenance Effort}$$

#### 2. Model Exam Answer (To Write in Exam)

##### 1. Importance of Software Quality
1. **Critical Safety & Life Protection:** In medical systems, railway interlocking, automotive braking, and aerospace avionics, software quality is a life-or-death imperative.
2. **Economic Viability & Cost Containment:** Poor quality escalates the Cost of Poor Quality (CoPQ). Fixing a defect in maintenance costs up to $100\times$ more than fixing it in requirements.
3. **Institutional Trust & Brand Reputation:** Pervasive outages or security leaks destroy customer confidence, leading to direct commercial attrition and legal penalties.
4. **Long-Term Maintainability:** High-quality software (modular, cohesive, decoupled, well-documented) enables rapid feature enhancements without destabilizing the system.

---

##### 2. Step-by-Step Maintenance Effort Calculation

###### Step 1: Calculate Annual Maintenance Effort (AME)
$$\text{AME} = \text{ACT} \times E_{\text{dev}}$$
$$\text{AME} = 0.15 \times 600 \text{ PM} = \mathbf{90 \text{ Person-Months / Year}}$$

---

###### Step 2: Calculate Total Maintenance Effort Over 10-Year Lifetime
$$\text{Total Maintenance Effort} = \text{AME} \times \text{Lifetime } (T)$$
$$\text{Total Maintenance Effort} = 90 \text{ PM/Year} \times 10 \text{ Years} = \mathbf{900 \text{ Person-Months (PM)}}$$

---

###### Step 3: Calculate Total Effort of the Project
$$\text{Total Project Effort} = E_{\text{dev}} + \text{Total Maintenance Effort}$$
$$\text{Total Project Effort} = 600 \text{ PM} + 900 \text{ PM} = \mathbf{1,500 \text{ Person-Months (PM)}}$$

##### Summary of Results
- **Annual Maintenance Effort (AME):** **90 PM / Year**
- **Total Maintenance Effort (10 Years):** **900 PM**
- **Total Project Lifetime Effort:** **1,500 PM**  
*(Notice that maintenance accounts for $\frac{900}{1500} = 60\%$ of the total lifetime effort, aligning perfectly with industry empirical standards).*

---

### <a id="paper-4-question-9"></a>Question 9 [5 Marks]
> **Write down the name of Four Application area of software Engineering and Explain one Application area in detail. Explain the following (a) Microsoft certification (b) JAVA certification (c) ISO certification**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates broad domain awareness of where software engineering is applied and industry credentialing standards.
- **Two Major Parts Required:**
  1. *Application Areas:* Name 4 major application areas, select one and explain it in depth.
  2. *Certification Standards:* Explain Microsoft, Java, and ISO certifications.

#### 2. Model Exam Answer (To Write in Exam)

##### 1. Four Major Application Areas of Software Engineering
1. **Embedded / Real-Time Systems:** Firmware inside automotive engine control units (ECUs), medical pacemakers, avionics, robotics, and smart IoT appliances.
2. **Enterprise Information Systems (Business/FinTech):** Banking transaction engines, Enterprise Resource Planning (ERP), supply chain management, and e-commerce platforms.
3. **Cloud & Distributed Computing Platforms:** Microservices orchestration, cloud infrastructure (AWS/Azure), content delivery networks, and distributed databases.
4. **Artificial Intelligence & Data Engineering:** Machine learning pipelines, computer vision systems, recommendation engines, and autonomous driving.

---

##### 2. In-Depth Explanation of Selected Area: Embedded / Real-Time Software Systems
- **Core Characteristics:**
  - Embedded software is integrated directly into hardware chips (microcontrollers, ASICs) with constrained memory, compute, and power.
  - Operates under strict **Real-Time Constraints**:
    - *Hard Real-Time:* Missing a timing deadline constitutes total system failure (e.g., automotive airbag deployment within 20 ms).
    - *Soft Real-Time:* Missing a deadline degrades service quality but is not catastrophic (e.g., audio/video streaming buffer underrun).
- **Engineering Disciplines Applied:**
  - Heavy reliance on static memory management (no dynamic heap allocation to avoid garbage collection pauses).
  - Formal verification, state-machine modeling, and hardware-in-the-loop (HIL) testing.
  - Strict adherence to safety standards such as **ISO 26262 (Automotive ASIL)** and **RTCA DO-178C (Avionics)**.

---

##### 3. Explanation of Certifications

###### (a) Microsoft Certification (e.g., Azure Solutions Architect, Microsoft Certified Professional)
- Industry credentialing validating a practitioner's technical competence in designing, developing, and deploying enterprise cloud architectures, security, and solutions using the Microsoft technology stack (Azure, .NET, SQL Server).

###### (b) Java Certification (Oracle Certified Professional - OCP Java SE)
- Professional benchmark certifying advanced knowledge of the Java language, Object-Oriented Design patterns, JVM concurrency, memory management, functional streams, and robust software architecture.

###### (c) ISO Certification (e.g., ISO 9001 / ISO/IEC 27001 / ISO/IEC 25010)
- Formal organizational compliance credential granted by independent accredited registrars verifying that a software enterprise's **Quality Management System (QMS)** or **Information Security Management System (ISMS)** complies with international engineering standards.
- Certifies process maturity, consistency, and traceability across organizational projects.

---

### <a id="paper-4-question-10"></a>Question 10 [5 Marks]
> **Write down the name of Four Software Engineering Tools and Explain one Selected software Engineering Tool in detail.**

#### 1. Deconstruction & Question Analysis (What is Being Asked?)
- **Examiner's Core Intent:** Evaluates Computer-Aided Software Engineering (CASE) tooling knowledge across lifecycle phases.
- **Two Required Elements:**
  1. Name 4 distinct software engineering tools spanning different disciplines.
  2. Select one tool and explain its architecture, features, and engineering importance in depth.

#### 2. Model Exam Answer (To Write in Exam)

##### 1. Four Major Software Engineering Tools
1. **Git:** Distributed Version Control and Configuration Management (SCM) tool.
2. **Jenkins:** Continuous Integration (CI) and Continuous Deployment (CD) pipeline automation server.
3. **SonarQube:** Static Code Analysis, Code Quality, and Technical Debt governance tool.
4. **JIRA:** Project Management, Issue Tracking, and Agile (Scrum/Kanban) workflow platform.

---

##### 2. In-Depth Explanation of Selected Tool: Jenkins (Continuous Integration & Delivery)

###### A. Core Purpose & Architectural Role
Jenkins is an open-source automation server designed to orchestrate the software build, verification, and deployment lifecycle. It acts as an **executable quality gate**: whenever code is committed to a repository, Jenkins automatically pulls the changes, triggers compilation, executes test suites, and gates deployment based on results.

```
[ Developer Push ] ──► [ Git Repository ]
                             │ (Webhook Trigger)
                             ▼
                    ┌─────────────────┐
                    │ Jenkins Master  │
                    └────────┬────────┘
                             │ (Dispatches Pipeline)
            ┌────────────────┴────────────────┐
            ▼                                 ▼
   [ Jenkins Worker 1 ]              [ Jenkins Worker 2 ]
   • Compile & Build                 • Static Code Analysis
   • Automated Unit Tests            • Integration Tests
   • Docker Image Build              • Deploy to Staging
```

###### B. Core Architectural Components:
1. **Jenkins Master:** Serves the web UI, parses the `Jenkinsfile` pipeline script, schedules builds, and records build logs.
2. **Jenkins Build Agents (Workers):** Containerized or virtual machines that execute the physical shell commands, compilers, and test suites in isolation.
3. **Pipeline-as-Code (`Jenkinsfile`):** The entire CI/CD pipeline is version-controlled directly inside the Git repository using a domain-specific declarative syntax.

###### C. Key Features:
- **Automated Quality Gates:** Automatically fails the build and notifies the team via Slack/Email if a unit test fails or code coverage drops below threshold.
- **Extensive Plugin Ecosystem:** 1,800+ plugins connecting Jenkins to Git, Docker, Kubernetes, AWS, SonarQube, and JUnit.
- **Distributed Build Scaling:** Executes builds in parallel across distributed agent nodes, compressing multi-hour test suites into minutes.

---
*End of Paper 4 Solutions & Complete Previous Year Papers Guide.*
