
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