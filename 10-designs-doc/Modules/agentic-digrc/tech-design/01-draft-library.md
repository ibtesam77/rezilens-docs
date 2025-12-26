
# 🧩 Sample: Department/Expert-Based Library Isolation

## 1️⃣ Concept

* **Library** = a collection of tools grouped by **department or expertise domain**.
* Each **tool** has:

  * Name
  * Description
  * Input/output parameters
  * Access rules (optional)
* The **orchestrator** ensures only relevant libraries/tools are exposed to the model for a session.

---

## 2️⃣ Example Libraries

### 🏢 2.1 Analysis Library (Data/Analytics Experts)

**Purpose:** Allow analysts to fetch and process data from multiple sources.

```go
var AnalysisLibrary = Library{
    Name: "Analysis",
    Description: "Tools for data analytics and querying from DBs and vector stores",
    Tools: map[string]interface{}{
        "QuerySQL": func(query string) string {
            // Run query against relational DB
            return "SQL results"
        },
        "QueryVectorDB": func(prompt string, topK int) []string {
            // Run semantic search against vector DB
            return []string{"document1", "document2"}
        },
        "GenerateReport": func(data string, format string) string {
            // Convert data into PDF/Excel report
            return "Report generated"
        },
    },
    Tags: []string{"analytics", "data", "vector", "SQL"},
}
```

---

### 🏢 2.2 Entry Library (Form/Data Entry Team)

**Purpose:** Tools for filling forms, updating records, and logging activity in ERM/Risk systems.

```go
var EntryLibrary = Library{
    Name: "Entry",
    Description: "Tools for data entry, ERM, and risk workflow activities",
    Tools: map[string]interface{}{
        "FillForm": func(formID string, values map[string]string) string {
            // Simulate filling a form
            return "Form submitted"
        },
        "LogRiskActivity": func(activityID string, details string) string {
            // Record risk/ERM activity
            return "Activity logged"
        },
        "ValidateData": func(values map[string]string) bool {
            // Simple validation
            return true
        },
    },
    Tags: []string{"entry", "ERM", "risk", "forms"},
}
```

---

### 🏢 2.3 Compliance/Knowledge Library (ISO & Policy Experts)

**Purpose:** Access knowledge base documents, ISO standards, or policies.

```go
var ComplianceLibrary = Library{
    Name: "Compliance",
    Description: "Knowledge base access for ISO standards and organizational policies",
    Tools: map[string]interface{}{
        "SearchISO": func(keyword string) []string {
            return []string{"ISO 9001: Clause 7.1", "ISO 27001: Clause 5.2"}
        },
        "ExplainClause": func(clauseID string) string {
            return "Detailed explanation of clause..."
        },
        "CompareStandards": func(standard1 string, standard2 string) string {
            return "Comparison result between standards"
        },
    },
    Tags: []string{"compliance", "ISO", "policy", "knowledge"},
}
```

---

## 3️⃣ Session Example: User Context

### 🔹 Scenario: Analyst session

* Libraries loaded: `AnalysisLibrary` only
* Only analysis tools are available for tool calling.

```go
activeLibraries := []Library{AnalysisLibrary}
```

---

### 🔹 Scenario: Data Entry session

* Libraries loaded: `EntryLibrary` only
* Model sees only `FillForm`, `LogRiskActivity`, `ValidateData`

```go
activeLibraries := []Library{EntryLibrary}
```

---

### 🔹 Scenario: Mixed session (Compliance + Entry)

* Libraries loaded: `EntryLibrary` + `ComplianceLibrary`
* Analysts or compliance auditors can access both knowledge retrieval and risk entry tools.

```go
activeLibraries := []Library{EntryLibrary, ComplianceLibrary}
```

---

## 4️⃣ Dispatcher Logic (Pseudo-Code)

```go
func executeToolCall(call FunctionCall, activeLibs []Library) (interface{}, error) {
    for _, lib := range activeLibs {
        if fn, ok := lib.Tools[call.Name]; ok {
            // Dispatch call to the function
            return callFunction(fn, call.Arguments)
        }
    }
    return nil, fmt.Errorf("tool %s not found in active libraries", call.Name)
}
```

* **Key point:** The model can only call functions registered in **active libraries**, keeping context small and domain-focused.

---

## 5️⃣ Benefits

1. **Isolation:** Each department/expert sees only relevant tools.
2. **Context efficiency:** Avoids sending hundreds of irrelevant tools in the model context.
3. **Governance:** You can define per-library permissions (who can use which library).
4. **Scalability:** Add new libraries (departments) without affecting others.
5. **Human-in-the-loop friendly:** AG-UI can show only active libraries per session.

