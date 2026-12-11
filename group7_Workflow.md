# WeGoToCalStateLA workflow

Visitors view public content in the browser. Signed-in members can submit posts and replies. The application server manages database access.

```mermaid
flowchart TD
    User["Visitor or signed-in user"] --> UI["Browser interface"]
    UI -->|"Open a page or submit a form"| API["Application server"]
    API --> Access{"Request type"}
    Access -->|"Read resources or discussions"| Read["Retrieve public content"]
    Access -->|"Create a post or reply"| Auth["Verify sign-in and validate input"]
    Auth -->|"Authorized"| Write["Save post or reply"]
    Auth -->|"Rejected"| UI
    Read --> DB[("Database")]
    Write --> DB
    DB -->|"Data returned through server"| API
    API -->|"Page content or error"| UI
```
