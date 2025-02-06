```mermaid
    classDiagram
    class RestFulAPIRequest {
        requestType: String
        buildResponse(): void
    }
    
    class ConfigRequest {
        features: List<String>
        team: Team
        people: People
        buildResponse():Void
    }
    
    class Team {
        name: String
number: String
mission: String
Team()

    }
    
    class D {
        +value: double
        +display(): void
    }
    
    A <|-- B
    A <|-- C
    B --> D
    C --> D
```