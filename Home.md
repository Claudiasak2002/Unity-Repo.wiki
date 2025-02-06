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
    
    class People {
People()
Person1()
Person2()
Person3()
Person4()
    }

    class ArrayList {

    }

    class ArrayList {
name: String
netid: String
hometown: String
biography: String
Person(...)


    }


    
    RestFulAPIRequest <|-- ConfigRequest
    People --> ArrayList
    Team --> ConfigRequest
    People --> ConfigRequest
    People --> Person
```