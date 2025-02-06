Welcome to the Unity-Repo wiki!
```mermaid
classDiagram
    class User {
        - username: String
        - email: String
        + createRepository()
        + forkRepository()
        + createPullRequest()
        + openIssue()
    }
    
    class Repository {
        - name: String
        - owner: User
        - branches: List<Branch>
        - issues: List<Issue>
        - pullRequests: List<PullRequest>
        + createBranch()
        + mergeBranch()
    }
'''