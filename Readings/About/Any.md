
# 2026

GitHub Copilot in Practice - Matthew Scoucoup 
https://app.pluralsight.com/ilx/video-courses/a27d9048-75b5-498a-8994-e7e9bec58f31/272d92d0-f95d-42b1-bcb6-ca2f18518dd3/05e40589-4d0c-4200-8d72-8ed8b796836b
Advanced GitHub Copilot - Filip Ekberg
https://app.pluralsight.com/ilx/video-courses/806a50c6-31f0-4b1a-999c-4f44ae36bf90/d0facee7-e4c3-4e91-92dd-86bc9baed241/2700dd4e-107a-4063-9447-cbe5b141664f


Cursor
- [Applied Cursor AI](https://app.pluralsight.com/library/courses/cursor-ai-applied)        
- [Getting Started with Cursor AI](https://app.pluralsight.com/library/courses/getting-started-ai-cursor)       
- [Advanced Features of Cursor AI](https://app.pluralsight.com/library/courses/cursor-ai-advanced-features)


* AI-assisted development
	* agents
	* orchestration
	* Combine agents, skills, and MCP (Model Context Protocol) in unified workflows
* GitHub Copilot
	* GitHub Copilot Code Review
	* Secure Development with GitHub Copilot
	* Debug and Troubleshoot Code with GitHub Copilot
	* Writing Tests with GitHub Copilot
	* Refactor and Optimize Code with GitHub Copilot
	* Creating Developer Documentation with GitHub Copilot
* angular
	* version 21 new offerings, particularly Signal Forms, Angular Aria
	* version 22 new offerings
* .NET
	* adopting .NET 10 and C# 14
* Lean and agile
	* advanced Scrum Mastery
	* Lean Principles
	* Enterprise Architecture: Adapting to Lean and Agile
	* Lean Software Development Fundamentals
	* [Creative Problem Solving and Decision Making Techniques](https://app.pluralsight.com/library/courses/creative-problem-solving-decision-techniques)
	* [Understanding Lean and Value-driven Delivery](https://app.pluralsight.com/library/courses/understanding-lean-value-driven-delivery)
	* [Critical Thinking and Problem Solving](https://app.pluralsight.com/library/courses/critical-thinking-problem-solving)
	* [Managing Scope Creep](https://app.pluralsight.com/library/courses/managing-scope-creep)
	* [Kanban for Agile/Scrum Practitioners](https://app.pluralsight.com/library/courses/kanban-agile-scrum-practitioners)


Ibis Way West North Palm Beach FL
Ibis Way Palm Beach FL           
Ibis Way North Palm Beach FL     
Ibis Isle Rd Palm Beach FL                 
Ibis Isle Rd East Palm Beach FL            
Ibis Isle Rd West Palm Beach FL            
Ibis Blvd West Palm Beach FL

# 2025 first half topics
* Scaling Agile Foundations	
* Enterprise Architecture: Adapting to Lean and Agile	
* Organizing Software Teams for Success
* Scaling Agile: Starting an Agile Program
* Agile Planning and Estimation
* Creating a Culture of Collaborative Ownership
* Listen and Learn from Failure
* Goal Setting for Leaders and Team Members: Strengthening Vague Goals
* Scrum Product Owner: Product Backlog Management
* Implementing Scrum and Avoiding Scrum Anti-Patterns

Refactor and Optimize Code with GitHub Copilot
Writing Tests with GitHub Copilot
GitHub Copilot Code Review


# nerd code
```c#
{
    [ApiVersion("1.0")]
    [Route("api/v{version:apiVersion}/accounting/credit-reasons")]
    [ApiController]
    public class CreditReasonsController : ApiControllerBase
    {
        public CreditReasonsController(IMediator mediator, IMapper mapper) : base(mediator, mapper)
        {
        }

        [Authorize(Policy = PolicyDefinitions.Accounting.CanAddCreditReason)]
        [HttpGet("new")]
        public async Task<ActionResult> StartNew()
        {
            return await ResultForQuery(RequestDispatcher
                .RequestingTo(new StartNewCreditReason())
                .OnSuccess<RequestConfirmation<Recipe>>((confirmation, response) =>
                {
                    response.Data = confirmation.Data.Lite();
                })
                .OnFailure(response => response.Data = null)
            );
        }

        [Authorize(Policy = PolicyDefinitions.Accounting.CanAddCreditReason)]
        [HttpPost("create")]
        public async Task<ActionResult> Create([FromBody] CreateCreditReason createCreditReason)
        {
            return await ResultForCommand(RequestDispatcher
                .RequestingTo(createCreditReason)
                .OnSuccess<RequestConfirmation<CreditReason>>((confirmation, response) => response.Message = CreditReasonAdded)
                .OnFailure(response => response.Message = FailedToAddCreditReason)
            );
        }

        [Authorize(Policy = PolicyDefinitions.Accounting.CanListCreditReason)]
        [HttpGet]
        public async Task<ActionResult> List()
        {
            return await ResultForQuery(RequestDispatcher
                .RequestingTo(new GetCreditReasons())
                .OnSuccess<RequestConfirmation<IEnumerable<CreditReasonApiModel>>>((confirmation, response) =>
                {
                    response.Data = confirmation.Data;
                })
                .OnFailure(response => { response.Data = null; })
            );
        }

        [Authorize(Policy = PolicyDefinitions.Accounting.CanUpdateCreditReason)]
        [HttpGet("{creditReasonId}/edit")]
        public async Task<ActionResult> RequestEdit([FromRoute] Guid creditReasonId)
        {
            return await ResultForQuery(RequestDispatcher
                .RequestingTo(new EditCreditReason(creditReasonId))
                .OnSuccess<RequestConfirmation<Recipe>>((confirmation, response) =>
                {
                    response.Data = confirmation.Data;
                })
                .OnFailure(response => response.Data = null)
            );
        }

        [Authorize(Policy = PolicyDefinitions.Accounting.CanUpdateCreditReason)]
        [HttpPost("{creditReasonId}/update")]
        public async Task<ActionResult> Update([FromBody] UpdateCreditReason updateCreditReason)
        {
            return await ResultForCommand(RequestDispatcher
                .RequestingTo(updateCreditReason)
                .OnSuccess<RequestConfirmation<CreditReason>>((confirmation, response) => response.Message = CreditReasonUpdated)
                .OnFailure(response => response.Message = FailedToUpdateCreditReason)
            );
        }

        [Authorize(Policy = PolicyDefinitions.Accounting.CanRetireCreditReason)]
        [HttpPost("{creditReasonId}/retire")]
        public async Task<ActionResult> Retire([FromRoute] RetireCreditReason retireCreditReason)
        {
            return await ResultForCommand(RequestDispatcher
                .RequestingTo(retireCreditReason)
                .OnSuccess<RequestConfirmation>((confirmation, response) => response.Message = CreditReasonRetired)
                .OnFailure(response => response.Message = FailedToRetireCreditReason)
            );
        }
    }
}

// some integration tests
{
    [Collection("Non-Parallel Collection")]
    public class creating_credit_reason
        : _credit_reason_context, IClassFixture<CreatingCreditReasonWebAppFactory>
    {
        [Fact]
        public void using_automatic_accounts()
        {
            this.scenario(
                given_new_credit_reason_that_uses_automatic_accounts,
                when_calling_the_endpoint,
                then_valid_response_is_returned
                );
        }

        [Fact]
        public void invalid_reason_gets_validation_errors()
        {
            this.scenario(
                given_new_reason_to_be_created_is_invalid,
                when_calling_the_endpoint,
                then_valid_response_with_validation_errors_is_returned
                );
        }

// some unit tests
{
    public class code_is_validated : _validating_context
    {
        [Fact]
        public void code_not_provided()
        {
            this.scenario(
                given_code_not_provided,
                when_being_validated,
                then_validation_error_should_be_reported_on_code_field
            );
        }
        
        [Fact]
        public void code_provided()
        {
            this.scenario(
                given_code_is_provided,
                when_being_validated,
                then_validation_error_should_NOT_be_reported_on_code_field
            );
        }

        [Fact]
        public void code_length_exceeds_limit()
        {
            this.scenario(
                given_code_is_provided,
                given_code_length_exceeds_limit,
                when_being_validated,
                then_validation_error_should_be_reported_on_code_field
            );
        }

        [Fact]
        public void code_already_exists()
        {
            this.scenario(
                given_code_already_exists,
                when_being_validated,
                then_validation_error_should_be_reported_on_code_field
            );
        }

        [Fact]
        public void code_is_unique()
        {
            this.scenario(
                given_code_is_unique,
                when_being_validated,
                then_validation_error_should_NOT_be_reported_on_code_field
            );
        }

```

# 三人成虎
The Chinese idiom **"三人成虎"** (sān rén chéng hǔ) translates literally to **"Three people create a tiger"**, but its deeper meaning is more nuanced. Here are two common English interpretations:

---

### **Literal Translation**  
**"If three people say there’s a tiger, others will believe it exists."**

### **Idiomatic Translation**  
**"Repeat a lie often enough, and it becomes the truth."**  
*(or)*  
**"A rumor repeated by many is mistaken for reality."**

---

### **Origin & Meaning**  
This idiom comes from a Warring States Period (475–221 BCE) story. A minister warned his king:  
*"If one person claims there’s a tiger in the marketplace, you’d dismiss it. If a second person says the same, you might doubt. But if a third repeats it, you’ll believe the tiger truly exists—even though it’s impossible."*  

The phrase critiques how **repetition of falsehoods can sway public belief**, emphasizing the dangers of misinformation and herd mentality. It parallels the English concept of **"the bandwagon effect"** or the adage **"A lie told a thousand times becomes the truth"** (often misattributed to propaganda).

---

### **Usage Notes**  
- Applies to politics, media, or social dynamics where unchecked rumors spread.  
- Warns against blind trust in hearsay and encourages critical thinking.  

Example:  
*"The conspiracy theory went viral online—it’s a classic case of 三人成虎."*

Let me know if you'd like further details! 😊

# 朝闻道夕可死矣

The Chinese phrase **"朝闻道，夕可死矣"** (zhāo wén dào, xī kě sǐ yǐ) is a classical saying from Confucian philosophy, often attributed to Confucius in *The Analects* (《论语》). Here are two common English translations, along with context:

---

### **Literal Translation**  
**"If one learns the Way in the morning, one may die content in the evening."**

### **Idiomatic Translation**  
**"To grasp the truth by dawn, one could die at dusk without regret."**  
*(or)*  
**"If I learn the Truth in the morning, I am ready to die that evening."**

---

### **Meaning**  
The phrase emphasizes the supreme value of pursuing and understanding **truth** (道, *dào*) or moral principles. Once a person attains enlightenment or wisdom, even a single day of living with that understanding makes life complete, rendering the fear of death meaningless. It reflects Confucius’ focus on lifelong learning and moral cultivation.

---

### **Key Notes**  
1. **道 (*dào*)**: Refers to the "Way" or universal truth, often linked to virtue, ethics, or cosmic order in Confucianism.  
2. **Metaphorical Use**: Not about literal death, but about prioritizing spiritual or intellectual fulfillment over mere longevity.  
3. **Cultural Context**: This line (from 《论语·里仁》) underscores Confucius’ belief that the pursuit of knowledge and virtue is life’s highest purpose.

Let me know if you'd like deeper analysis! 😊


# last name: column length
## chatgpt
## please suggest best practices for column length for last name
Great question! Choosing the right column length for a **last name** field is important for both **efficiency** and **flexibility** in your database design. Here are some best practices:
### **Recommended Length**
- **50–100 characters** is a reasonable default in most cases.
- The average last name is **20–30 characters**, but some **hyphenated or multi-part surnames** can be much longer.
- A **VARCHAR(100)** would accommodate most names while keeping storage efficient.

### **Considerations**
1. **Global Name Variability**:  
   - Some cultures have longer last names. For example, **Portuguese & Spanish** names can be **multiple words**, while **Thai and Indonesian** surnames can exceed 50 characters.
   - Some last names include **special characters or accents**, so consider **UTF-8 encoding** if needed.

2. **Hyphenation & Spaces**:  
   - Names can include **hyphens, apostrophes, and spaces** (e.g., *O’Connor, Smith-Jones*), so allow for diverse formats.

3. **Indexing Performance**:  
   - If the column is indexed, a **shorter length** can improve **query performance**.
   - A fixed length **VARCHAR(100)** or **VARCHAR(255)** provides flexibility without excessive space consumption.

4. **Validation Rules**:  
   - Consider setting **input validation** to ensure **realistic** last name lengths and prevent unnecessary long entries.

Would you like guidance on **first name** or **full name** fields as well? I’m happy to refine the approach further!


## please suggest best practices for column length for last name in US
For **last name fields in the U.S.**, best practices remain similar to global standards but can be optimized for common naming conventions in the country. Here's what to keep in mind:

### **Recommended Length**
- A safe default is **VARCHAR(50)** to **VARCHAR(100)**, depending on system constraints.
- While many U.S. last names fall within **20–30 characters**, longer surnames (especially **hyphenated or multi-word names**) can push past **50**.
- **VARCHAR(100)** gives flexibility while maintaining efficiency.

### **U.S.-Specific Considerations**
1. **Hyphenated & Multi-Part Last Names**  
   - Many U.S. last names contain hyphens (e.g., *Smith-Johnson*) or multiple parts (e.g., *Van der Meer*).
   - Allowing **spaces and punctuation** (apostrophes, hyphens) ensures accurate storage.

2. **Common Long Last Names in the U.S.**  
   - Some longer last names: *Featherstonehaugh (18)*, *Beauchamp (9)*, *Montgomery (10)*.
   - Rare but possible **very long surnames** include **Hernandez-Rodriguez** (20+) or names from **Eastern European origins**.

3. **Optimizing for Performance**  
   - **Shorter VARCHAR sizes** improve **indexing and query speed**.
   - If indexing last names, keep the field length **just above the expected maximum** for efficiency.

4. **Data Standardization & Validation**  
   - Prevent excessive lengths (e.g., **VARCHAR(255)** might be unnecessary).
   - Enforce realistic limits while allowing flexibility for **legal name variations**.

If you’re designing a **full name field**, consider using **VARCHAR(150–200)**, as first names can add extra length. Need help deciding on **first name field length**? I can refine the details further.




# bat file to open windows terminal
wt -M; split-pane -p "PowerShell BlueDolphin" -s .7; split-pane -V -p "PowerShell Ubuntu"
wt -M -p "PowerShell BlueDolphin"; split-pane -V -p "PowerShell Ubuntu"


# monorepo

### some links
https://www.reddit.com/r/rust/comments/1d1oi3i/why_are_monorepos_a_thing/
https://en.wikipedia.org/wiki/Monorepo
https://www.sonarsource.com/blog/mono-repository-support-for-github-and-azure-devops/

## is monorepo better

Whether a monorepo (monolithic repository) is "better" depends on your team's goals, scale, workflow, and tooling. There is no one-size-fits-all answer, but here’s a breakdown to help decide:

---

### **Advantages of a Monorepo**
1. **Unified Codebase**  
   - All projects and dependencies are in one place, simplifying code sharing, reuse, and collaboration.
   - Easier to enforce consistent coding standards and tooling (e.g., linting, testing).

2. **Simplified Dependency Management**  
   - Avoid version mismatches by sharing a single version of dependencies across all projects.
   - Atomic commits allow updating multiple components in one go (e.g., fixing a shared library and its consumers).

3. **Cross-Project Refactoring**  
   - Large-scale changes (e.g., API updates) can be done atomically without coordinating across repos.

4. **Centralized Tooling**  
   - Unified CI/CD pipelines, code reviews, and issue tracking (e.g., linting, testing, and deployment workflows).

5. **Visibility**  
   - Developers can explore the entire codebase, fostering better understanding and reducing silos.

6. **Popular Examples**  
   - Google, Facebook, Microsoft, and Twitter use monorepos for their core products.

---

### **Disadvantages of a Monorepo**
1. **Scalability Challenges**  
   - Large repositories can slow down Git operations (cloning, branching, etc.).
   - Requires advanced tooling (e.g., **VFS for Git**, **sparse checkouts**) to manage size.

2. **Complex Access Control**  
   - Harder to restrict access to specific parts of the codebase (e.g., open-source vs. proprietary code).

3. **CI/CD Complexity**  
   - Testing and building the entire repo for small changes can be resource-intensive.
   - Requires incremental build tools (e.g., **Bazel**, **Nx**) to optimize workflows.

4. **Tight Coupling Risk**  
   - Teams might unintentionally create dependencies between unrelated components.

5. **Learning Curve**  
   - Requires expertise in monorepo-specific tools (e.g., **Lerna**, **Turborepo**) and practices.

---

### **When to Use a Monorepo**
- Your projects are tightly coupled (e.g., microservices with shared libraries).
- Your team values atomic changes and cross-project collaboration.
- You have the infrastructure to handle large repos (e.g., scalable CI, efficient build systems).
- You’re building a product suite with shared design systems or components (e.g., a web + mobile app).

---

### **When to Avoid a Monorepo**
- Projects are independent with separate release cycles (e.g., unrelated client work).
- Your team lacks tooling expertise or infrastructure to manage scalability.
- You need granular access control (e.g., open-source and private code coexisting).
- Your codebase is small or experimental.

---

### **Alternatives**
- **Polyrepo (Multi-Repo)**: Separate repos for each project/module. Better for isolation but harder to coordinate changes.
- **Hybrid Approach**: Combine monorepos for related components and polyrepos for independent ones.

---

### **Final Take**
A monorepo can be **better** if your team prioritizes collaboration, code reuse, and unified workflows **and** has the tooling to manage scale. However, polyrepos are simpler for smaller teams or projects requiring isolation. Evaluate your team’s needs, size, and tooling capabilities before deciding.


## how to configure sonarqube in azure devop for monorepo

```reasoning
Okay, the user is asking how to configure SonarQube in Azure DevOps for a monorepo. Let me break this down. First, I need to recall the steps for setting up SonarQube in Azure DevOps. But since it's a monorepo, there are additional considerations. Monorepos can be large, so analysis might take longer. Also, they might have multiple projects or components within the same repo, which SonarQube needs to handle properly.

First, the user probably knows the basics of SonarQube and Azure DevOps, but maybe not how to adapt it for a monorepo. I should start with the prerequisites. They'll need a SonarQube server, the extension installed in Azure DevOps, and a service connection. Then, the setup steps.

In a monorepo, each project or module might need separate analysis. SonarQube uses a project key, so I need to mention how to set unique keys for each module. Maybe using a sonar-project.properties file in each directory. Also, if they're using different languages, they might need different build steps.

Another point is incremental analysis. Since monorepos are large, analyzing the entire repo every time is inefficient. SonarQube's incremental mode can help, but I should explain how to enable that. Also, caching might be useful to speed up builds.

The Azure Pipeline setup is crucial. They'll need to use the SonarQubePrepare task, then build tasks, then SonarQubeAnalyze and Publish. For multiple modules, they might need to loop through each module and run the analysis steps. Maybe using a matrix strategy in the pipeline.

I should mention the importance of specifying the module paths in the SonarQube tasks. Also, exclusions if some directories shouldn't be analyzed. Maybe using the sonar.exclusions property.

Handling test coverage in a monorepo could be tricky. Each module's coverage reports need to be correctly specified. They might need to adjust the paths in the SonarQube tasks.

Caching dependencies like the .sonar directory can save time. Using the Azure DevOps caching task with a key based on the project key or something unique.

Advanced tips could include using the SonarQube branch analysis if they're working with feature branches, and quality gate checks to fail the build if issues are found. Also, scaling up the build agents if the monorepo is very large.

Troubleshooting common issues like long analysis times, memory errors, or incorrect module paths. Suggesting to check logs and adjust heap size if needed.

A sample pipeline YAML would help. Maybe a structure with stages for each module, or a matrix to loop through modules. Including steps for preparing, building, analyzing, and publishing results.

Wait, the user might not be familiar with YAML pipelines, so the example should be clear. Also, mentioning tools like SonarScanner for different languages (Maven, .NET, etc.) depending on their tech stack.

I should also note that if they have a mono-language monorepo, the setup might be simpler, but for multi-language, they need to handle each appropriately. Maybe using the correct SonarScanner for each language.

Security is another aspect—ensuring the SonarQube token is stored securely as a secret variable in Azure DevOps.

Putting it all together, the steps would be: set up SonarQube server, install extension, create service connection, configure the pipeline with tasks for each module, handle test coverage, use caching, and apply advanced configurations as needed. The example YAML should illustrate a multi-module setup with separate project keys and analysis steps for each.
```
Configuring SonarQube for a monorepo in Azure DevOps requires careful setup to ensure proper analysis of multiple projects/modules within a single repository. Here's a step-by-step guide:

---

### **Prerequisites**
1. **SonarQube Server**: Set up a SonarQube instance (cloud or self-hosted).
2. **Azure DevOps Project**: With a monorepo containing multiple projects/modules.
3. **SonarQube Extension**: Install the [SonarQube Azure DevOps extension](https://marketplace.visualstudio.com/items?itemName=SonarSource.sonarqube) in your Azure DevOps organization.
4. **Service Connection**: Create a SonarQube service connection in Azure DevOps (**Project Settings → Service Connections**).

---

### **Configuration Steps**

#### **1. SonarQube Project Setup**
- **For each module** in your monorepo, create a corresponding project in SonarQube (e.g., `monorepo-frontend`, `monorepo-backend`).
- Use unique `sonar.projectKey` and `sonar.projectName` values for each module.

---

#### **2. Configure `sonar-project.properties`**
Create a `sonar-project.properties` file **in each module’s root directory** to define module-specific settings:
```properties
# Example for a frontend module
sonar.projectKey=monorepo-frontend
sonar.projectName=Monorepo Frontend
sonar.sources=src
sonar.tests=test
sonar.sourceEncoding=UTF-8
sonar.exclusions=**/node_modules/**, **/dist/**
sonar.testExecutionReportPaths=test-report.xml
```

---

#### **3. Azure Pipeline Setup**
Use the **SonarQubePrepare**, **SonarQubeAnalyze**, and **Publish Code Coverage** tasks in your `azure-pipelines.yml`.

##### **Example Pipeline (YAML):**
```yaml
trigger:
  branches:
    include: [main]

variables:
  sonarCloudServiceConnection: 'your-sonarqube-service-connection-name'
  buildConfiguration: 'Release'

stages:
- stage: BuildAndAnalyze
  jobs:
  - job: SonarQube_Analysis
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    # Prepare SonarQube for the entire monorepo
    - task: SonarQubePrepare@5
      inputs:
        SonarQube: $(sonarCloudServiceConnection)
        scannerMode: 'CLI'
        configMode: 'manual'
        cliProjectKey: 'monorepo'
        cliProjectName: 'Monorepo'
        cliSources: '.' # Root of the monorepo
        extraProperties: |
          sonar.modules=frontend,backend
          sonar.frontend.sonar.projectBaseDir=frontend
          sonar.backend.sonar.projectBaseDir=backend

    # Build the monorepo (e.g., using npm, maven, dotnet, etc.)
    - script: |
        cd frontend
        npm install
        npm run build
        npm run test
      displayName: 'Build Frontend'

    - script: |
        cd backend
        dotnet build
        dotnet test
      displayName: 'Build Backend'

    # Run SonarQube analysis
    - task: SonarQubeAnalyze@5

    # Publish test results and coverage
    - task: PublishCodeCoverageResults@2
      inputs:
        codeCoverageTool: 'Cobertura' # Or Jacoco, lcov, etc.
        summaryFileLocation: '**/coverage.xml'
```

---

### **Key Considerations for Monorepos**
1. **Module-Specific Analysis**:
   - Use `sonar.modules` in `extraProperties` to define sub-projects.
   - Specify `sonar.[module].sonar.projectBaseDir` to point to each module’s directory.

2. **Incremental Analysis**:
   - Enable SonarQube’s [incremental analysis](https://docs.sonarqube.org/latest/analysis/ci-based-analysis/#incremental-analysis) to speed up scans for large repos.

3. **Exclude Unnecessary Files**:
   - Use `sonar.exclusions` in `sonar-project.properties` to ignore generated files (e.g., `node_modules`, `dist`).

4. **Parallel Analysis**:
   - Split analysis into parallel jobs using Azure DevOps [matrix strategies](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/phases?view=azure-devops&tabs=yaml#multi-job-configuration).

5. **Caching**:
   - Cache SonarQube’s `.sonar` directory to avoid re-downloading plugins:
     ```yaml
     - task: Cache@2
       inputs:
         key: 'sonar | "$(Agent.OS)" | **/sonar-project.properties'
         path: '.sonar'
     ```

---

### **Handling Test Coverage**
- **Frontend (JavaScript/TypeScript)**:
  - Use `lcov` or `cobertura` reporters (e.g., with `jest`, `karma`, or `nyc`).
  - Specify the coverage path in `sonar-project.properties`:
    ```properties
    sonar.javascript.lcov.reportPaths=coverage/lcov.info
    ```
- **Backend (C#, Java, etc.)**:
  - Configure coverage tools like `OpenCover`, `JaCoCo`, or `dotnet-coverage`.

---

### **Advanced: Multi-Module Analysis**
For complex monorepos, use **SonarQube’s multi-language/multi-module support**:
```yaml
extraProperties: |
  sonar.modules=frontend,backend
  sonar.frontend.sonar.projectBaseDir=frontend
  sonar.frontend.sonar.sources=src
  sonar.backend.sonar.projectBaseDir=backend
  sonar.backend.sonar.sources=src
```

---

### **Troubleshooting**
1. **Long Analysis Times**:
   - Use [scanner caching](https://docs.sonarqube.org/latest/analysis/ci-based-analysis/#caching) and exclude non-critical files.
2. **Memory Errors**:
   - Increase the pipeline agent’s memory or configure SonarQube’s `-Xmx` JVM options.
3. **Incorrect Module Paths**:
   - Double-check `sonar.projectBaseDir` and `sonar.sources` in `sonar-project.properties`.

---

### **Sample Pipeline for Multiple Modules**
```yaml
jobs:
- job: Frontend
  steps:
  - task: SonarQubePrepare@5
    inputs:
      SonarQube: $(sonarCloudServiceConnection)
      scannerMode: 'CLI'
      configMode: 'manual'
      cliProjectKey: 'monorepo-frontend'
      cliProjectName: 'Monorepo Frontend'
      cliSources: 'frontend/src'
  - script: npm install && npm run build && npm test
  - task: SonarQubeAnalyze@5

- job: Backend
  steps:
  - task: SonarQubePrepare@5
    inputs:
      SonarQube: $(sonarCloudServiceConnection)
      scannerMode: 'CLI'
      configMode: 'manual'
      cliProjectKey: 'monorepo-backend'
      cliProjectName: 'Monorepo Backend'
      cliSources: 'backend/src'
  - script: dotnet build && dotnet test
  - task: SonarQubeAnalyze@5
```

---

By following these steps, you can efficiently integrate SonarQube with Azure DevOps for a monorepo, ensuring each module is analyzed independently while maintaining centralized reporting. Adjust the pipeline and properties based on your tech stack (e.g., Java, .NET, JavaScript).


## who use monorepo
```reasoning
Okay, the user is asking "who use monorepo?" after previously discussing the pros and cons of monorepos and how to set up SonarQube for one in Azure DevOps. They might be looking for examples to validate if monorepos are a good choice by seeing who else uses them.

First, I need to recall the major companies known for using monorepos. The previous response mentioned Google, Facebook, Microsoft, Twitter. I should expand on that list and maybe include more recent examples.

Also, the user might be interested in understanding the industries or types of projects where monorepos are common. For example, tech giants, open-source projects, specific frameworks. Maybe they're considering a monorepo for their own project and want to see if similar companies or projects use it.

I should categorize the users into different groups: tech giants, open-source projects, startups, specific frameworks/tools. That structure can help the user see the context in which monorepos are applied.

Including some benefits those companies gain from monorepos would add value. For example, Google's unified codebase, Facebook's cross-project refactoring. Also, mentioning challenges they face, like scalability, can provide a balanced view.

The user might also be curious about the tools these companies use to manage their monorepos, such as Bazel, Nx, Lerna. Including that information can be helpful for someone planning to implement a monorepo.

I should make sure to mention both successful cases and the trade-offs involved. Maybe add a section on when it's practical to use a monorepo based on these examples. Also, clarify that not all companies use monorepos, and it's a choice dependent on specific needs.

Need to check if there are any recent updates or new companies adopting monorepos. For example, Uber or Airbnb might have case studies. Also, Microsoft's use with TypeScript and VS Code is a good example.

Including open-source projects like React, Angular, Babel can show that monorepos aren't just for big companies. Startups and smaller teams might use them too for certain benefits.

I should structure the answer with clear headings for each category, examples under each, key benefits, challenges, and tools. Ending with a summary to help the user decide if a monorepo suits their needs based on who else uses them.

Make sure the answer is comprehensive but not overwhelming. Use bullet points for readability. Also, link back to the previous discussion on pros and cons to maintain context.
```
Many prominent tech companies, open-source projects, and organizations use monorepos to manage their codebases. Here are some notable examples and their use cases:

---

### **1. Tech Giants**
#### **Google**
- **Use Case**: Google’s entire codebase (billions of lines of code) is stored in a single monorepo.
- **Benefits**: Unified versioning, atomic changes, and simplified dependency management.
- **Tools**: Custom tools like **Piper** (version control) and **Bazel** (build system).

#### **Meta (Facebook)**
- **Use Case**: Manages core products (Facebook, Instagram, WhatsApp) in a single monorepo.
- **Benefits**: Cross-project refactoring, shared libraries, and unified CI/CD.
- **Tools**: **Mercurial** (with extensions) and **Buck** (build system).

#### **Microsoft**
- **Use Case**: Uses monorepos for products like **TypeScript**, **VS Code**, and parts of Windows.
- **Benefits**: Streamlined collaboration between teams and shared tooling.
- **Tools**: **Git Virtual File System (GVFS)** for handling large repos.

#### **Twitter (X)**
- **Use Case**: Consolidated backend services into a monorepo to reduce dependency conflicts.
- **Benefits**: Faster iteration and simplified code reuse.

#### **Uber**
- **Use Case**: Migrated to a monorepo for its web and mobile apps to improve consistency.
- **Benefits**: Reduced duplication and centralized testing.

---

### **2. Open-Source Projects**
#### **React, Jest, Babel (Meta OSS)**
- **Use Case**: Meta’s open-source projects are managed in a single monorepo ([`facebook/react`](https://github.com/facebook/react)).
- **Benefits**: Simplified cross-project updates (e.g., React and React Native).

#### **Angular**
- **Use Case**: Angular’s framework, CLI, and documentation are in one monorepo.
- **Tools**: **Nx** for workspace management.

#### **Vue.js**
- **Use Case**: Core libraries (Vue 2/3, Vue Router, Vuex) are in a monorepo.
- **Tools**: **pnpm** workspaces.

#### **Babel**
- **Use Case**: Plugins, presets, and core compiler are managed in a monorepo.
- **Tools**: **Lerna** and **Yarn** workspaces.

---

### **3. Startups and Scaleups**
- **Startups**: Many use monorepos for full-stack apps (frontend + backend + shared libraries) to avoid code duplication.
- **Examples**: Companies like **Netflix**, **Airbnb**, and **Spotify** have experimented with monorepos for specific teams or projects.

---

### **4. Tools/Frameworks Built for Monorepos**
- **Nx**: Used by enterprises like **Cisco** and **SAP** for monorepo management.
- **Turborepo**: Adopted by startups and teams for JavaScript/TypeScript monorepos.
- **Rush**: Microsoft’s tool for large-scale monorepos (used internally and by external teams).

---

### **Why These Companies/Projects Choose Monorepos**
1. **Atomic Changes**: Update multiple projects in a single commit (e.g., fixing a shared library).
2. **Code Reuse**: Shared utilities, design systems, and configurations.
3. **Simplified CI/CD**: Unified testing and deployment pipelines.
4. **Cross-Team Collaboration**: Break down silos between frontend, backend, and infrastructure teams.
5. **Consistency**: Enforce coding standards, linting, and tooling across all projects.

---

### **Challenges They Face**
- **Scalability**: Large repos require advanced tooling (e.g., **sparse checkouts**, **scalable CI**).
- **Tooling Overhead**: Companies like Google and Meta build custom tools to manage their monorepos.
- **Access Control**: Harder to restrict visibility in open-source projects or mixed public/private codebases.

---

### **Should You Use a Monorepo?**
- **Yes, if**:
  - Your team values tight collaboration and code reuse.
  - You’re building interconnected projects (e.g., microservices, mobile + web apps).
  - You can invest in tooling (e.g., **Bazel**, **Nx**, **Turborepo**).
- **No, if**:
  - Your projects are unrelated or have independent release cycles.
  - Your team lacks resources to manage scalability.

---

### **Key Takeaway**
Monorepos are widely adopted by companies and projects that prioritize **collaboration**, **code sharing**, and **unified workflows**. However, they require robust infrastructure and tooling to scale effectively. If your workflow aligns with the needs of these organizations, a monorepo might be a good fit.
# build

## youtube
https://www.youtube.com/@virenautomationtesting/videos

Azure DevOps Tutorial: Integrating SonarCloud with Code Coverage Step-by-Step​
	https://www.youtube.com/watch?v=Cg_vthULRAQ&ab_channel=TheJourneyofDevOps	

Azure DevOps: Adding unit tests and code coverage to YAML pipelines
	https://www.youtube.com/watch?v=bGV7SWySK04&ab_channel=BogdanBujdea

How to calculate code coverage in .NET and integrate into Azure DevOps
	https://www.youtube.com/watch?v=9qQ1dNN9CQY&ab_channel=ArtemGrabovski

Azure Pipeline - Jacoco Code Coverage
	https://www.youtube.com/watch?app=desktop&v=nflwvk2cJ2o&ab_channel=crudsinfotechNG

How to collect the code coverage of your tests in .NET
	https://www.youtube.com/watch?v=xwMWGYD8rgk&ab_channel=NickChapsas

Coverlet Integration with xUnit in C# 
https://www.youtube.com/watch?v=Dg6UtkcCNh0&ab_channel=TechnoSharp

## articles
https://r-vm.com/sonarqube-code-coverage-dotnetcore-multiple-test-projects



//////////////////////

How to structure a .NET Solution (project separation & architecture)
	https://www.youtube.com/watch?v=YiVqwoFMieg&ab_channel=NickChapsas

https://www.youtube.com/@RahulNath/videos



# global variables vs "Favor Local Variables and Function Parameters"

## does global variable make unit testing difficult
==Yes, global variables make unit testing significantly more difficult== primarily because they introduce **shared mutable state** and **hidden dependencies**. 

Core Difficulties in Unit Testing

- **Test Pollution and Lack of Isolation**: Global variables persist between tests. If one test modifies a global variable and doesn't reset it, subsequent tests may fail or pass erroneously because they started with an unexpected state.
- **Hidden Dependencies**: When a function relies on a global variable, its inputs are no longer just its parameters. This makes it unclear what "context" needs to be set up before calling the function to ensure a predictable result.
- **Difficulty in Parallelization**: Modern test runners often run tests in parallel to save time. Tests that read and write to the same global variables will interfere with each other (race conditions), leading to "flaky" tests that fail intermittently.
- **Brittle Setup and Tear-down**: To ensure a "clean" environment, you must manually reset every global variable in a `setUp()` or `tearDown()` function. This is error-prone; if you add a new global and forget to add it to your test reset logic, you introduce hidden bugs.
- **Challenges with Mocking**: It is often harder to replace a global variable with a "mock" or "stub" (for example, to simulate a database failure) compared to variables passed via Dependency Injection. 

Better Alternatives

To make code more testable, developers typically replace global variables with: 

- **Dependency Injection**: Passing necessary data or objects as function arguments so dependencies are explicit and easily mocked.
- **Configuration Objects**: Grouping related settings into a single object passed where needed, rather than using individual global flags.
- **Constants**: If a value never changes (immutable), it is generally safe to keep global as it cannot cause side effects or state pollution.
## Favor Local Variables and Function Parameters
Favoring local variables and function parameters is ==a core principle of modular and clean programming==. This approach prioritizes keeping data within the narrowest possible scope to improve code reliability and maintainability. 

**Core Benefits**

- **Reduced Side Effects:** Local variables exist only within the function or block where they are declared. This prevents accidental modification of data by other parts of the program, which is a common source of bugs when using global variables.
- **Improved Readability:** When you pass data as parameters, the function’s requirements are explicitly stated in its definition. This makes it clear what information the function needs to operate, without requiring a developer to hunt through the entire codebase for hidden global dependencies.
- **Easier Debugging:** Because a local variable's value can only be changed within its specific function, you only need to look at a small segment of code to track down where an error might be occurring.
- **Memory Efficiency:** Local variables are typically stored on the stack and are only allocated memory while the function is executing. Once the function finishes, that memory is automatically reclaimed.
- **Encapsulation:** Using local variables allows you to hide implementation details. A function can perform complex internal calculations using temporary variables without exposing those details to the rest of the application. 

**Local Variables vs. Parameters**

While both have local scope, they serve distinct purposes:

- **Function Parameters:** Act as the "input" for the function. They are initialized with the values (arguments) provided by the caller.
- **Local Variables:** These are declared inside the function body to hold intermediate results or manage internal state during execution. 

**Best Practices**

- **Avoid Global Variables:** Treat globals as a "code smell". If you find yourself needing to share data across many functions, consider passing it through parameters or using object-oriented design.- 
- **Keep Parameters Read-Only:** It is generally considered good practice to treat parameters as immutable within the function. If you need to modify an input, assign it to a new local variable first to maintain clarity and avoid confusing the caller.
- **Narrow Scope:** Declare variables as close to their point of use as possible to make the code easier to follow.


# funny addresses

New York
	Bowery
	Broadway
Cleveland
	Bivens
	Cherie

New Caney has many single word streets
Cleveland TX has many long two number streets with trailing words after Rd


* 3224 124th St SE Everett WA 98208

* Southwood Drive San Francisco
* Southwood Drive South San Francisco
* Grand Avenue San Francisco
* Grand Avenue South San Francisco

* East End North Palm Beach
* West End West Paml Beach

* Ibis Boulevard West        Palm Beach                 WPB
* Ibis Way West North        Palm Beach                 NPB
* Ibis Way North             Palm Beach                 NPB
* Ibis Isle Rd               Palm Beach                 PB
* Ibis Isle Rd East          Palm Beach                 PB
* Ibis Isle Rd West          Palm Beach                 PB
* Ibis Way                   Palm Beach                 PB


* Ibis Way West North Palm Beach FL
* Ibis Way Palm Beach FL
* Ibis Way North Palm Beach FL
* Ibis Isle Rd Palm Beach FL
* Ibis Isle Rd East Palm Beach FL
* Ibis Isle Rd West Palm Beach FL
* Ibis Blvd West Palm Beach FL




####				WPB
* Hibiscus Avenue West Palm Beach
* Hibiscus Circle West Palm Beach
* Hibiscus Drive  West Palm Beach
* Hibiscus Lane  West Palm Beach
* Hibiscus Street  West Palm Beach
####				PB
* Hibiscus Avenue Palm Beach
####				NPB
* Hibiscus Avenue North Palm Beach


* Via del Lagos     West Palm Beach

* Via Del Lago      Palm Beach
* Via Del Mar       Palm Beach


* 3966 W Clark Vw Cv Salt Lake City, Salt Lake County
* 3966 W Clark Vw Cv, West Valley City, Salt Lake County, UT 84120

* 4757 S Coopers Hawk Bay, Millcreek, UT 84117
* 4758 S Coopers Hawk Bay, Salt Lake City, UT 84117

# evaluating


The approach below works whether you're their manager, a peer, or a stakeholder; only the weight of each section changes.

## 1. Gather evidence first

Don't write from memory, because you'll over-weight the last two months. Collect:

- Delivery data: milestones hit or missed, release dates vs. plan, scope changes, incidents, budget
- Input from the team (a few short questions to 3-5 people works), product owners, and stakeholders
- Their own notes, status reports, retros, and any goals set at the start of the year

With 2-3 products, check each one separately. A PM can be excellent on one and struggling on another, and a blended impression hides that.

## 2. Evaluate on the dimensions that matter for a PM

- **Delivery and predictability:** Do plans hold? Are risks raised early or only when they become problems?
- **Prioritization and scope control:** Can they say no, and manage trade-offs across products competing for the same people?
- **Team health:** With 10-15 people, look at workload balance, morale, turnover, conflict handling, and whether people are growing.
- **Communication:** Clarity and honesty with stakeholders, bad news delivered early, useful status reporting rather than just frequent reporting.
- **Collaboration with tech leads and product owners:** Do they enable the team or become a bottleneck?
- **Process and improvement:** Do retros lead to real changes? Are they reducing recurring problems?
- **Ownership and judgment:** How do they act when things are ambiguous or go wrong?

## 3. Structure the feedback

1. **Short summary** (3-4 sentences): overall impression and the one or two things that defined the year.
2. **Strengths**: 3-4 points, each backed by a concrete example.
3. **Growth areas**: 2-3 points, each with a specific example and why it matters.
4. **Impact by product** (optional but useful): a line or two on how they handled each one.
5. **Next year**: 2-3 goals or focus areas, ideally measurable.

## 4. Make every point specific

Replace vague labels with observable behavior and its effect:

- Vague: "Good communicator."
    
- Better: "During the Q2 release delay on Product A, you told stakeholders within a day with a revised plan and options, which kept trust intact and avoided escalation."
    
- Vague: "Needs to be more proactive."
    
- Better: "The dependency on the payments team in Product B was visible in March but only raised in May, when it had already cost us two weeks. Earlier escalation would have given us options."
    

A simple pattern: situation, what they did, the impact, and (for growth areas) what you'd like to see instead.

## 5. Common pitfalls

- **Recency bias:** review the whole year, not just recent events.
- **Judging effort instead of outcomes**, or the reverse. Look at both, and at circumstances outside their control.
- **Praise sandwiches that bury the message:** be clear about the growth areas rather than softening them into nothing.
- **Surprises:** nothing in a yearly review should be news. If it is, that's a gap in ongoing feedback worth acknowledging.
- **Only judging the people-management side or only the delivery side:** a PM needs both.
- **Ignoring context:** two products with shared resources, reorgs, or shifting priorities all affect results.

## 6. Quick template

> **Summary:** This year you led [X, Y] through [key outcome]. Overall, [one-line assessment].
> 
> **What went well:**
> 
> - [Strength] — example and impact
> - [Strength] — example and impact
> 
> **Where to grow:**
> 
> - [Area] — example, impact, what to try differently
> 
> **Focus for next year:**
> 
> - [Goal 1], [Goal 2]

If you tell me your role relative to them (their manager, a peer, or a team member) and the tone you want (formal HR form vs. a conversation), I can draft a version with example phrasing for you to adapt.

////
Thanks, that changes the approach. As a team member giving upward feedback, you can't see budgets or stakeholder conversations, so write from what you directly observe. Your Scrum context and your three values give you a clear lens for that.

## Frame it around your three values

**Trust**

- Does the PM follow through on what they say?
- Are they transparent about priorities, changes, and bad news from above?
- Does the team feel safe raising problems or disagreeing?

**Empowering the team**

- Does the team own the "how" (estimates, sprint planning, technical decisions), or does the PM step in?
- Do they shield the team from mid-sprint scope changes and pressure from outside?
- With 2-3 products, do they delegate and give people room, or become a bottleneck?

**Learning culture**

- Do retros lead to real changes, or are they a ritual?
- Is it safe to fail and talk about mistakes without blame?
- Do people get time and support to grow (training, new areas, mentoring)?

## Scrum-specific things worth commenting on

- How well they protect the sprint, and how they handle work shared across products
- Quality of backlog refinement and collaboration with the product owners
- Whether the team's workload and focus are sustainable across products
- Whether they enable self-organization rather than directing the work

## How to write it

1. Pick 2-3 strengths and 2-3 growth areas. Fewer, well-supported points land better than a long list.
2. Give a specific example for each: what happened, what the PM did, and the effect on the team.
3. Phrase growth areas as what would help you and the team, not as a verdict on them. "It would help me if..." works better than "You don't...".
4. Include one or two suggestions for next year.
5. Say only what you'd be comfortable saying to them in person.

## Draft you can adapt

> **Overall:** This year, working with you across [Product A and B], I valued [one or two things, e.g. how much space the team had to make its own decisions]. Below are the things that helped most and a few ideas for next year.
> 
> **What worked well**
> 
> - **Trust:** [Example: when the release in Q2 slipped, you told us early and explained the reasoning from stakeholders, so we could adjust without surprises.]
> - **Empowering the team:** [Example: you let us own the technical approach for X and backed our estimates when pressure came from outside. It made me feel responsible for the outcome.]
> - **Learning culture:** [Example: after the incident in Y, the retro stayed blameless and led to a concrete change (Z), which made it feel safe to speak up.]
> 
> **What would help even more**
> 
> - [Area, e.g. protecting the sprint]: [Example: in sprint N, new work arrived mid-sprint for Product B. It would help if we could discuss trade-offs together before it's added, so we can keep our commitments.]
> - [Area, e.g. learning time]: [Example: retro actions sometimes lose priority when delivery pressure rises. Reserving a small share of capacity for them would help the team keep improving.]
> 
> **Ideas for next year**
> 
> - [e.g. Review retro actions at the start of each sprint]
> - [e.g. Agree on how mid-sprint requests are handled]
> 
> Thank you for [something sincere and specific].

If you share a few real situations from this year (good and difficult ones), I can turn them into specific, balanced points and adjust the tone to match your team's culture.

///
This is worth raising, but in a feedback document about your manager, the way you frame it matters a lot.

## Frame it as a team-level pattern and the manager's role, not a complaint about a person

Naming the teammate turns the feedback into a verdict on him, and the manager may get defensive or focus on the personality. Describe the pattern and its impact instead. That also fits your values, because the real question is how the manager keeps a shared sprint goal and individual initiative in balance.

- **Trust:** Others commit to the sprint goal and rely on each other. When one person consistently works elsewhere, it quietly erodes that trust.
- **Empowering the team:** Empowerment works within shared goals. Part of the PM's job is making sure autonomy doesn't pull away from the commitment the team made together.
- **Learning culture:** Independent ideas can be valuable, so the issue isn't initiative. It's that good ideas need a path (backlog, refinement, a spike, innovation time) rather than competing silently with the sprint goal.

## Check yourself before you write it

- How often has this happened, and in which sprints? Concrete examples make it credible.
- What was the concrete impact: goal missed, work carried over, others covering gaps, dependencies blocked?
- Has the manager actually seen it, or is it only visible in the daily work? "May not realize" is a fair assumption, but say it as something you've noticed rather than a certainty about what they know.
- Are his ideas sometimes valuable? Acknowledging that makes your point more balanced.

## Suggested wording

> **What would help even more:** Over the last [few] sprints I've noticed that [some of our work on the sprint goal] was affected because one person's focus was often on other ideas rather than the committed sprint items. The rest of the team works toward the goal together, so when this happens, others pick up the slack or the goal slips. [Example: in sprint N, X wasn't delivered for this reason.]
> 
> I don't think the ideas themselves are the problem; some are interesting. What would help is a clearer way to handle them, for example making the sprint goal a stronger shared commitment, checking progress against it in the daily, and giving good ideas a visible path (backlog items, refinement, or a small share of capacity). I think this would protect the team's trust in each other and still keep room for initiative and learning.

## Before or alongside the written feedback

- **Raise it earlier if you can.** A yearly review is a poor place for a manager to first learn about something ongoing. A short heads-up like "I'd like to talk about how we protect sprint goals" gives them a chance to respond.
- **Use the retro.** A team-level topic like "how do we handle ideas that compete with the sprint goal?" gets the pattern discussed without singling anyone out.
- **If you haven't talked to your teammate**, a direct, friendly conversation can sometimes resolve it, though that depends on your relationship with him.

If you give me one or two concrete examples (without needing his name), I can fold them into this section so it reads as specific and fair.



# The role and value of project leaders
### The Role and Value of Project Leaders

If I were to ask you to envision an effective leader, who would come to mind? For some of you, maybe the answer is a great orator, someone who can lay out a vision for the future and inspire others to follow them toward that goal. For others, it might be the coach that seems to know exactly how and when to use every player on their team and how to bring together strong personalities in such a way that they don't turn to infighting, but instead focus their egos on becoming unstoppable together. Still, others might think of a general or admiral, someone in charge of an expansive list of people and equipment, able to give clear direct orders and ensure that everyone understands their place in the greater mission. Perhaps you see things from almost the exact opposite perspective, that a great leader doesn't work from the top down, but rather from the bottom up, focusing relentlessly on empowering and serving team members, striving to remove obstacles from their team's way rather than focusing so directly on how the team does its work. In reality, there are many different leadership archetypes that we could choose to examine and learn from. But the lessons that we learn from one may often seem to be the exact opposite of what we learn from another. The one thing that all great leaders we might choose to model ourselves after have in common though is that they all remain true to themselves while also exhibiting a core set of skills and competencies that anyone can learn and benefit from. What makes project leadership so exciting and so valuable to today's organizations is also what makes it so challenging to be truly effective. Project leaders today are bombarded by a wide array of different responsibilities, kinds of information, and varying communication needs that they must navigate in order to help their teams meet their goals. These responsibilities can be fulfilled through a variety of business, technical, and leadership skills. And these are the areas on which we'll focus in this course, exploring what type of skills and what sort of competencies can help project leaders to succeed. I'm Casey Ayers, and this is The Skills of Effective Project Leaders. In this course, we'll explore the leadership and communication skills that are central to project management. We'll learn what facilitation skills and political skills can help leaders to achieve their goals. Then, we'll look at how we can understand how analytical and technical skills relate to the effective project leadership before moving on to how we can relate general business skills and resource management techniques to project leadership as well. In this module, we'll begin by looking a little more closely at the fundamentals of project leadership, how project managers serve as the hinge point for the relationship that exists between the project team and organizational strategy, and why the best PMs demonstrate both effective management and effective leadership skills. Then, we'll explore the array of skills that the world's best PMs exhibit and how they empower them to succeed. From there, we'll also look beyond skills to the underlying qualities the great project leaders demonstrate in how they approach their work and their relationships with stakeholders. After that, we'll turn our attention to the communication skills that allow effective project leaders to bring together all of these different types of skills in order to help their team succeed and in order to ensure that the initiatives they lead meet their objectives and generate great value. I'm excited to get started and to have you with me. Let's jump right in.

### Fundamentals of Project Leadership

At the most fundamental level, project managers and leaders stand at a point between our organization's strategy at a broader level and the work that a project team itself is able to undertake. Of course, project management and project leadership are concepts that are related to each other, but are not, in fact, synonymous. 

Project management involves directing team members to accomplish activities in order to meet objectives, 
project leadership involves guiding and influencing team members and stakeholders in order to ensure that objectives are, in fact, met. 

This means that project leadership actually ends up taking on two different components. 

	One, the more technical management related side of ensuring that our objectives are actually met and that work gets accomplished, 

	two, it's helping to drive the machine of human teams forward in order to accomplish these objectives, making sure that there's a common understanding of what our goals should be, ensuring that the resources are allocated that are necessary for the project team to accomplish its goals, and ensuring that the vision is clear enough for us to understand what, in fact, represents the generation of new value and the accomplishment of our objectives. Project leaders must develop consensus and build support in order for their change initiatives to succeed. 

And this is far more important than any single technical task that they might accomplish as part of the overall management of the project initiative. This means that managing stakeholder relations is central to any effective project leader. We have to speak with these stakeholders in order to understand what their motivations, needs, and capabilities might be. Then take this information and figure out how we can disseminate it to others, letting them know what our requirements are, why we're seeking to build or develop something on this project, what value we're creating, and so forth, how we can allocate our resources in order to accomplish those goals, and how we should prioritize our actions accordingly. The incorporation of stakeholder perspective is absolutely central to success as a project leader. Accomplishing this goal means being able to take advantage of a variety of collaboration techniques in order to both lead and influence stakeholders to form that kind of common consensus, especially once we've received information from them and begin to understand their unique perspectives. We have to be able to adopt our message to the perspectives and priorities of various stakeholder groups as well. If, for example, we're working on a new internal piece of software that can accomplish many different goals for an online retailer, it may not be very helpful to the fulfillment division to let them know about the sort of features that might be built into the customer acquisition side of our overall new software platform. Rather, they care most about what matters to them, what might impact them most on a daily basis, where they might find the most value and so forth. This is not a matter of trying to shape our message in order to make sure that everyone hears what they want to hear, but rather simply focusing our message in the directions that they might care about most as we begin to refine our vision into something that can accomplish objectives on behalf of all of our stakeholders. We have to be able to form and communicate a clearly expressed and impactful definition of what our post change future will look like. Why are we going to this trouble in the first place? What is it that our stakeholders can see in terms of benefit from our labors? And why might it be worth any of the inconvenience or challenges that they might face, as well as the financial and other resource toll that it might take on our organization in order for the project team to do its work at all? After all, if we're unable to create value in excess of what it takes in order to accomplish our work, then our project is just a big waste of time. And so it's really important for us to be able to define and clearly express this vision to others. Increased trust and decreased resistance to change from stakeholders can be the benefits that we see from being able to communicate this vision clearly and in cases where we can deliver value incrementally, such as in agile projects, show that, in fact, we are meeting our goals. We are beginning to show some of that value from as early on as possible, helping to confirm and validate that vision for a better future. Effective activation of stakeholders in support of the initiative is another key role for project leaders to undertake. In cases where our stakeholders may be key decision‑makers in the organization, determining the allocation of resources we may have available to the project, and in situations where we may need to work and collaborate along with others in order to understand what their needs might be in the first place. In each of these cases, we have to be able to build consensus and support in some sort of fashion in order for the project to be able to move forward. This means that project leaders are constantly at the heart of a variety of conversations taking place with a wide array of different stakeholders. Some of these may be members of the project team, over which a project leader might have some formal authority to direct their actions as a project manager would. But in many cases, we have to exercise a type of soft power here, seeking to influence, seeking to coordinate, seeking to get others to join in the vision that we're able to lay out. 

Our goals for leadership as such should begin with gaining stakeholder trust and respect. Without doing so, we simply won't be able to accomplish our goals because we won't be able to move others toward action. 

We have to develop a reputation for ethical behavior and fairness. It may be that stakeholders are disappointed sometimes when on our road map of new features we might not prioritize something that they personally care about quite so highly as something else, or we may need to take the entire project in a direction that they are not necessarily fully supportive of. 

Helping them to understand how we arrived at that decision and how it might be in the best interest of the project and of the organization at large is important to developing this reputation for fairness, just as delivering on what we say we will is critical to being able to develop a reputation for credibility. 

We have to accomplish our work on schedule and in line with expectations accordingly. 

And we should seek to consistently deliver high value, high quality results so that others know that they can depend on the work that teams undertake when taking action under our leadership. 

We should also adapt to changing circumstances and organizational needs both over time as the project evolves and in each different project that we encounter. It's rare for project leaders to only oversee one initiative in their career. Rather, we may be faced with many different projects, sometimes several simultaneously, that require a different approach, perhaps a different tone, a different communication strategy, a different number and type of stakeholders who have different types of orientations to the project work that's being undertaken, higher and lower amounts of potential risk, more or less resources being involved in the project at large and so forth. Each of these factors should play into the approach that we are able to develop while using as our compass the ability to generate maximum value and to satisfy stakeholder needs most comprehensively.

### Skills of Effective Project Leaders

Regardless of the type of initiative you might be overseeing, there are some skills that are central to any effective project leader. 

These include not only our leadership skills at a broad level, but also 
* communication skills, 
* facilitation skills, 
* political skills, 
* analytical and technical skills, 
* as well as business skills, which is why these will be at the heart of what we discuss for the remainder of this course. 

Leadership skills refer to 

	the ability to direct and motivate project team members to accomplish objectives, 

	as well as the ability to direct and motivate project stakeholders to support the work that the project team is undertaking. 

Problem solving, critical thinking, and communication skills are among those that are associated with effective leadership. So we can think of this as kind of a high‑level category in which some of our other skills might also make themselves apparent. 

Communication skills comes next, referring to the ability to both understand others and to be understood. 
Too often, we think about communication as simply our ability to speak or communicate with others, but, of course, just as central to this relationship, perhaps even more so for most effective project leaders, is the ability to understand what others are saying to us as well. 
If we're not spending at least as much time listening as we are communicating and speaking with others ourselves, then we probably aren't doing a very good job of understanding where our stakeholders are at, how our project team is doing in meeting its objectives and so forth. 
Our job is to listen as much as it is to speak. 
Because communication is essential to understanding and achieving our project objectives, this is a process that has to be continued throughout the entire life span of the initiative. 

Facilitation skills refer to empowering others to work and to work together effectively. 
This includes providing necessary resources and information, as well as fostering teamwork skills between our various team members and between stakeholders who may have conflicting viewpoints on what the project's objectives should be. 
In each of these cases, we can help to facilitate a resolution, facilitate a clearer vision for our work taking place, and then facilitate the actual accomplishment of meeting those objectives. 

Political skills go hand in hand with our facilitation skills in many cases. 
This refers to the skills that are needed to navigate differing stakeholder perspectives and preferences. Stakeholder groups and their relationship to the project should be defined, and sources of influence and power should be identified. 
It's important for us to have a clear and objective understanding of where our resources come from, which voices and opinions matter most in determining the future of our project, how we can help to tamp down on any contentious sorts of attitudes between stakeholder groups that might impact our ability to meet objectives, and how we can constantly navigate our work in the best interests of the organization at large. These sort of political dynamics and this political knowledge are very important to us being able to facilitate the types of resolutions and compromises that we've described previously. 

Analytical skills come next, referring to 
the ability to analyze information in order to arrive at judgments regarding performance and to evaluate options effectively. 
How are we to know if we've actually met our project objectives? Well, we need to understand what should be measured and then what to do with the measurements that we've received. 
This is critical to our ability to analyze our work and validate that we, in fact, are creating the value that we set out to create with our initiative. 
This is also critical to being able to evaluate various options for action as well, to determine which pathways we might seek to take, what sort of road map and priority we might develop for our project work, and what types of items we might consider to be in scope versus those that might be out of scope because they simply don't deliver the type of value that we need, even if it's something we might like to have down the road. 

Technical skills come next. This refers to 
the details of project management, not the project itself. In other words, these are 
the sort of skills and knowledge areas that you might expect to develop that are related to 
managing any different type of project initiative, 
how to schedule out resources, 
how to create communications that are effective in nature, 
how to manage our stakeholder relationships, 
how to budget out our resources over time, 
and so forth. 
These skills include all of these different sorts of abilities, as well as our ability to prioritize work and to tailor the approach that we take to best meet the needs of each individual project. 

Next, business skills refer to 
the ability to understand a project's role in context and to be able to share it effectively with others. 
Remember, in almost every case, our project initiative is not the organization. 
Rather, it is simply a component within the broader organization. 
We have to understand our role, what it is we seek to create, and how we are able to actually offer value based on the broader context in which our project work takes place. 
Knowledge of the organization's mission, goals, and priorities allow for this sort of effective project management to take place. 
Without this context, we may, indeed, create something that would have great value on its own in a vacuum, but might, in fact, conflict with other sorts of existing tooling or objectives in the organization or simply fail to provide the sort of optimized value that we could if we understood where we fit in the broader puzzle.

### Qualities of Effective Project Leaders

In addition to some of the skills that effective project leaders are able to exhibit, there are 
some qualities or personality traits that we can develop over time that are also very vital to our success as project leaders. 

These include 
having a strong ethical framework, 
holding ourselves accountable and being able to hold others accountable for their work, 
being able to exhibit trustworthiness to others, 
to manage our time effectively, 
and to be adaptable to changing factors over time. 

Ethical behavior mandates that we exhibit fairness, not necessarily positive outcomes, for all stakeholder groups. 
This doesn't mean that everyone will be happy every time, but rather that we make decisions in a very consistent and, whenever possible, transparent manner that helps others to understand how we've arrived at these decisions and how we are seeking to best serve the needs of the initiative and the organization at large. 
By maintaining this kind of focus on the value that we can generate rather than on what perhaps some of our favorite team members might prefer, certain stakeholders who might be louder than others might prefer during our elicitation efforts and conversations with them and so forth, by not allowing these sort of factors to really interfere with our decision‑making, but rather keep our eye on the ball of maximizing value generation, we can help to ensure that we're operating in an ethical manner. 
Finally, by being moral in our approach, making sure that we aren't causing others to have reason to distrust us, ensuring that we aren't unduly influenced by factors that shouldn't come into play when we make our decisions and so forth, we can also help to ensure that our ethical framework is strong. 
Stakeholders should understand why decisions are made and how they may be impacted by them over time. 
This is critical, especially in situations where there may be feelings of contentiousness between various stakeholder groups who feel like they might be arguing over a limited set of resources or priorities that might only benefit one group or the other. 
Helping them to understand why you've made your decisions in a broader context can help to build, if not, in fact, active support, for the project moving in this direction with those who might be disappointed, at least respect for your decision‑making and an understanding that you are operating in the best interests of the overall big picture. 

Accountability helps leaders to build their credibility with stakeholders that is critical to project success and ties in directly with maintaining a high level of ethical behavior as well. 
This credibility is built over time by us continuing to achieve objectives that we've set out and communicated to others by performing in a way that allows them to set expectations where they can rely upon us. For example, if we say that we're going to have a budgetary document ready at a certain point for review, we should do exactly that, and we'll find that we build some credibility in doing so. When we come back with design documents on time and as expected, this helps to build our credibility as well. When we give a presentation about what the roadmap of overall project work might look like, our credibility can increase further. And then later on if we identify an opportunity for our project scope to be increased and for us to undertake more work, take in additional resources in order to generate a higher new level of value, our ambitious proposal is more likely to be accepted because we have this track record of maintaining a high level of credibility in our work. 
If we build this credibility over time, then people will trust when we come to them and tell them that we should change, shift, move, expand, or perhaps even contract our project scope into a different direction. 
We can build this accountability by ensuring that our work meets expectations, that we deliver it on time, that we eliminate loose ends and parts of our project work that might be out of scope or distracting or cause issues with other areas. 
We should follow up with stakeholders, ensuring that they understand and have the context necessary to know where we're going and why we're doing it this way. 
And we should track our tasks and priorities to ensure that we're doing a good job with the nuts and bolts of project management, as well as the broader communication needs that we might have. 

This leads directly into trustworthiness. Being considered trustworthy is essential to functioning effectively as a project leader. 
That's because it can involve the discussion of sensitive information both above and below where our position might be in the organization. We have to be trustworthy to ensure that our team members feel like they can come to us in a safe manner to share any qualms or challenges or concerns that they might have or be encountering. 
If we aren't able to do that, then we can't really know how our project work is unfolding. We have to have these sorts of relationships with our team members. 
But just as importantly, we also have to be able to protect relationships with decision‑makers and others within the organization, understanding their context, what's driving their perspective in decision‑making and how that might impact the work of our project team accordingly. 
We have to consider how these differing perspectives cause other stakeholders to approach our project in different ways. 
Support and advocacy of our project objectives is one way to ensure that we remain trustworthy and can develop this high level of trust with our stakeholders. If they know that we're focused on what's best for the team overall rather than what might simply be best for us as project leaders or best for our project team internally, then this can help to ensure that we build the trust that must go hand in hand with accountability. Fulfilling expectations, exhibiting confidence in the progress that our team is making and in the benefits that our project can derive and generate, maintaining availability for conversations with stakeholders, addressing concerns that they might have, and continuing to act in an ethical and honest way help to bring all of these sorts of factors together in creating a high level of trust between us and others. 

Time management, of course, is important to the practical realities that we face as project leaders as well. Leaders have to juggle many elements at any given time, and this requires a mix of organization and initiative in order to accomplish effectively. We have to be able to prioritize tasks, ensure that work items are, in fact, completed and not left half done, undone, or done incorrectly. And we have to be able to simply manage not only our time, but the time of our team members effectively as well, helping to guide their efforts and ensure that they are as effective as possible. Information management procedures are also needed in order to help project leaders organize and accomplish this work. This includes ways for us to intake, analyze, and capture stakeholder feedback, performance data, and project status information, as well as our project plans and requirements as they continue to change and evolve over time. We should set specific goals in order to help understand what needs to be done and when it must be accomplished. Create plans of action that allow our team to succeed and empower our team members to accomplish their work. Develop checklists for the sorts of repetitive tasks that we might have to return to time and time again in order not only to save the work of not reinventing the wheel each time, but to ensure that we do, indeed, see to each of those different items in our checklist that must be addressed and not miss anything important. We should set time limits for tasks. Deadlines are a very powerful tool in helping not only us, but other members of our team ensure that work is accomplished. And we should use priorities in order to guide what our focus looks like moving forward. In addition to these other skills, project leaders have to navigate a variety of possible futures as project work continues to unfold, determining when it might make sense to hop from one option tree to another in order to ensure that we actually create the most value and generate the best possible outcome for all of our stakeholders. This sort of adaptability is key to the success of any project leader. Project leaders should be firm about their standards and ethics, but very pragmatic regarding the methods and techniques that they use in order to help their project team achieve goals. This can mean modifying the approach that we take with stakeholders based on what best fits the project's needs and, well, what best fits those stakeholders themselves, adapting our approach to changing goals and realities over time. This, of course, goes hand in hand with agile methods in particular and tailoring our communication methods to ensure that in any case, we're getting information where it needs to go to best serve these project objectives. A willingness to shift approach to fit changing conditions is a central feature of an adaptable project manager. Maintaining a positive mindset, and active management approach when facing ambiguous circumstances, is also a central factor here. Especially when the path forward might not be terribly clear, it's incumbent on us as effective leaders to help to show others the way. Consistently seeking out opportunities to learn and adapt new techniques in order to accomplish work, as well as applying new information and skills and addressing new challenges are both central to being effective as adaptable leaders. Finally, meeting stakeholders where they are in communicating project information is another form of adaptability on our part that helps to also generate trust and ensure that we're being very ethical in our approach. All of these factors tie in together, the sorts of knowledge that we need to develop to operate effectively and the sort of personality traits and soft skills that we have to bring to bear in order to help our team achieve its goals as a singular unit focused on the vision that the organization has set forward and the value that we can create for others.

### Communication Skills of Effective Project Leaders

We've seen now how critical communication skills are to project leaders being effective. After all, standing at the center of so many different stakeholders with so many different perspectives and perhaps even differing priorities means that we have to tailor our communication approach to understanding those priorities and being able to coordinate all of these different motivations in a positive manner. This means being able to generate conceptual understanding both for us to understand what stakeholders are talking about and to be able to share with them what we seek to accomplish with our project, developing shared terminology so that we can make sure that we all are speaking the same language and understand what a certain feature might actually look like once it's developed. Our tone of communications is important as well, in addition to our body language and our ability to interpret the tone and body language of others. Understanding the context of communication that we might send out or that we might receive from others is certainly important, as are any language differences that we might need to surmount, especially in the case of global teams trying to collaborate. Cultural differences that might make themselves apparent between different teams working in different places, different divisions, different people with different life experiences, understanding what those sorts of contexts might look like, as well as stakeholder knowledge. What do they know? What do we not know? What do we know that we can share with them and so forth? What method is most appropriate in order to share this sort of content? And what sort of stakeholder preferences regarding communication might exist? Each of these different factors and many more should come into play as we consider whether we should broadly decide to communicate in either a verbal, nonverbal, or written sort of manner. Of course, we must remember that in addition to these communication methods, listening is the most important communication method for us to employ of all. Verbal communications are often the most efficient way to convey information back and forth, especially between two people or between small groups. It's most incorporative of the sort of subtlety, emphasis, and body language, emotional resonance, all of these things that are between the words that we say and help others to understand our intent and the underlying meaning of what we're trying to share with them. The choice of format here impacts the amount of unique value that can be gained by verbal communications. After all, speaking on the phone to someone or giving a keynote address in front of 10,000 people in a large auditorium are very different than having a very intimate one‑on‑one conversation with someone where you can discuss details back and forth. Verbal communications can include both synchronous methods, as well as those that are asynchronous in nature. Synchronous, of course, would mean that we're speaking with someone on the phone or perhaps attending a video conference of some sort where we're able to speak back and forth in real time. This is an example of asynchronous communication where I'm speaking to you, but doing so from the past. I've recorded this course for you to be able to hopefully learn from in the future. When not speaking in person, the fidelity of connection or recording quality can also impact the value of our verbal communication. After all, if a signal is constantly breaking up, we might not be able to hear someone. Or if the video is very low resolution, we might not be able to see some of the same body language we'd be able to with even a higher definition picture, much less if we were in the same room as someone else. Audio communication, video communication, and in‑person communication are all possible versions of verbal communication taking place. When it comes to our verbal communication skills, we should seek to tailor our messages and concept to ensure stakeholder understanding. And we can often benefit from the fact that in synchronous communication, we have the opportunity to check in and validate that this is the case, ask others to ensure that they are following along, they do understand, they do agree with what we're saying, and so forth. If not, then we should have some conversation to ensure that we're able to refine our message and the understanding on both sides of the conversation. We can facilitate conversations between others as well. Verbal communication doesn't necessarily mean that we're speaking, but rather we might be able to facilitate these conversations between others in order to help advance the goals of our initiative. Coordinating communication materials and verbal presentation can often be more effective than simply speaking alone. This is why in this case, we include slides and we don't simply offer an audio file of some sort that you would listen to without this visual accompaniment. This is a good way to ensure that we're able to drive home these concepts in a more effective manner. We should maintain a professional demeanor and communicate rationally in all circumstances. It does no good for anyone to fly off the rail, to be irrationally angry or upset if things don't go our way or if others aren't able to understand us. Rather, we should seek to understand opinions, even those we might disagree with very strongly. It's important for us to incorporate this sort of feedback in our decision‑making. It could be that they have a perspective that should shift the way that we think about the entire project. And isn't that something that we should pay attention to if so? We should seek to convey information regarding solution options in a clear manner to stakeholders and decision‑makers as well to help to facilitate their work, not necessarily lobby or influence them in a certain direction, aside from a recommendation that we might explicitly make, but rather ensure that they have the necessary details to make the right choice for the organization. Nonverbal kinds of communication include the sort of body language that we might see when having a conversation face to face. Kinesthetic information can tell us quite a bit. How rapidly is someone moving? How engaged do they seem in the subject? Are they making broad motions that might indicate a level of excitement that goes along with that information? How is their posture and demeanor? Do they seem to be slumped forward, very reserved in the way that they're presenting? That might indicate that they have some reservations about this particular approach, that they're not certain that this is what we should be doing, that they're not very excited or engaged in the work, or that they simply don't have a very strong opinion at all. What can we learn from facial expressions and gestures, as well as from the eye contact that we're able to maintain with others? All of these sorts of body language are things that others perceive from us when we are communicating with them and from which we can learn a great deal when listening to others. Invaluable context can be gleaned from these sorts of cues. Understanding of how cultural background may influence nonverbal cues though, however, is key to ensuring that we actually understand accordingly. If we know that someone comes from a culture where it's very broadly accepted to speak your mind very plainly and to do so perhaps with a great level of animation, then we should interpret them telling us something a certain way very differently than if we hear from someone who is themselves typically very reserved in their approach. If they come forward and are very animated and excited about something, that might mean it's a very high priority, something perhaps shocking and very important to the project's work. Maintaining awareness of body language and nonverbal cues when communicating, as well as paying attention to body language displayed by stakeholders can help us in advancing our message and in understanding the signals that others are sending to us. We should resist the temptation to assume complete understanding of stakeholder body language though. Just because we might interpret it a certain way doesn't mean that that's exactly how it's meant. And so, oftentimes, we might use this as an opportunity to ask a clarifying question. If someone seems like they are disinterested, not excited, has reservations, or so forth, broaching that subject with them and seeking to help have them clarify what their concerns or challenges might be, if there are any, can be very valuable. We can foster trust and improve communication through nonverbal communication as well and by paying attention to these signals and asking clarifying questions of others that we work with accordingly. Identifying and addressing instances when verbal and non‑verbal cues are in conflict with one another can also be of vital importance. Written communications include various forms of text, as well as symbols and visualizations like these slides or models and diagrams that can also be used in order to convey information. Written communication allows information to be conveyed asynchronously and in a fashion that empowers stakeholders to find useful information on their own. We should seek to tailor our writing style and scope in order to best fit different stakeholder groups. After all, the very technical report that we might share with a set of engineers should look very different from the executive summary that we would send to high level decision‑makers in the organization. We must ensure that utilizing correct grammar and spelling is always a high priority. One of the great drawbacks of written communication is that it can be misunderstood without the ability for a correction to quickly be issued the way that it could be if we were having a conversation face to face. If I use a word incorrectly in person, you can ask a clarifying question to understand what my actual intent was. If I write something incorrectly, if I use a critical misspelling that might result in it being a different word entirely, if I am subject to victimization by autocorrect on a mobile device and so forth, these can all lead to the sort of misunderstandings that break the chain of communication taking place. We also should select styles and formats that best suit the information and stakeholder groups in question in each case. This may mean employing more visuals, having a greater or lesser degree of detail in the text that we write, creating easily navigable databases of information, or providing very robust tables of contents in the case of a long report to ensure that those stakeholders can immediately scan and identify the information most critical to them. We should choose vocabulary that best conveys meaning and ensures stakeholder understanding. This means understanding the cultural dynamics of those that we are working with. Is there a common and very firm grasp of the language in which we are communicating? Do we have an array of very technical terms at our disposal that are used in our industry and are widely understood that can help us to be very straightforward and specific in what we're saying, or should we be more general, a bit more basic and simplistic in the way that we communicate, more thorough in how we use a more basic set of terminology in order to arrive at that same level of understanding? Ensure recipients can convey information to others effectively as well. Part of our role as project leader is certainly to exemplify and model good behaviors to our project team and to others, but if we have trouble in understanding the written communications that we receive from others, we have a particularly important responsibility to communicate that back to them and to help them understand how you could have better been communicated to in that particular instance. After all, listening equals hearing plus understanding, and this is true whether we're speaking directly or through the form of text. Stakeholder trust can be built purely through effective listening, even when no other elements are changed, making it the most vital form of communication that we undertake. Seeking to understand the underlying context and meaning that others are sharing with us often requires interpreting more than spoken words, but rather relating back to their body language, the context that we have with them, information that they may think that we're familiar with, that we may or may not be. Rephrasing and confirming understanding as such is a key active listening skill. Oftentimes getting back to the old cliche of, here's what I think I heard you say, is that correct, is actually a really useful tool to ensuring that a common understanding is, in fact, held. Maintaining complete focus on a speaker or very complete focus on the correspondence we might have received in written form is a way to ensure that we have fully heard and understood the context that's been shared with us. Providing appropriate verbal and nonverbal cues such as nodding to indicate that we are, in fact, listening, maintaining eye contact so that it's clear that the speaker has our attention, and so forth, can help to confirm that we, in fact, are fully intaking the message that's being shared with us. Asking insightful questions to ensure complete understanding of the speaker is another way to forward and evolve the conversation in a fruitful manner. Providing relevant feedback that confirms understanding of the speaker is also a way to further validate that we, in fact, are not just listening, but have a correct understanding of what's being conveyed to us. Finally, dismissing the reflexive instinct to judge what is being heard until it is fully understood is something that we can all benefit from and improve on moving forward. We all may have our existing biases, and we may have some judgments that we subject arguments to when we first hear them, but if we can take the time to fully hear someone out, it may be that they change our minds or at the least provide us with some additional important context that can help us to understand how they've arrived at that perspective and how we might work together more effectively.