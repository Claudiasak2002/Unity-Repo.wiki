```mermaid
    classDiagram
    class A {
        +id: int
        +name: string
        +printInfo(): void
    }
    
    class B {
        +attributeB: float
        +calculate(): int
    }
    
    class C {
        +attributeC: string
        +process(): void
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