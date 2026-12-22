# Topic 6: Maintainability

## 1. What is Maintainability?

Maintainability is how easily a software system can be understood, fixed, modified, tested, and improved over time.

A maintainable system allows developers to add new features or fix bugs without causing unnecessary problems in other parts of the system.

## 2. Why is Maintainability Important?

- Makes bug fixing easier.
- Makes adding new features faster.
- Reduces development and maintenance costs.
- Helps developers understand existing code.
- Reduces the risk of breaking existing features.

## 3. Example

Imagine a scholarship application website.

A new scholarship eligibility rule needs to be added.

**Good Maintainability:**
The developer updates the Eligibility module without changing unrelated modules.

**Poor Maintainability:**
The developer must change many files and risks breaking the entire application.

## 4. Techniques to Improve Maintainability

| Technique | Purpose |
|---|---|
| Modular Design | Divides the system into smaller components |
| Clear Naming | Makes code easier to understand |
| Documentation | Explains how the system works |
| Automated Testing | Detects bugs after changes |
| Low Coupling | Allows components to change independently |
| Separation of Concerns | Gives each component a clear responsibility |

## 5. Maintainability in System Design

A system can be divided into separate modules:

- Scholarship Module
- Eligibility Module
- Search Module
- Application Tracking Module

If one module changes, unrelated modules should require minimal changes.

## 6. Key Takeaway

Maintainability means making future changes easier, safer, and less expensive.

A well-maintained system is easier to develop and improve over time.