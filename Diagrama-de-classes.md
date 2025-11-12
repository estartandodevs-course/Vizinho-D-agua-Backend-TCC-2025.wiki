```mermaid
classDiagram
    title Class Diagram - VizinhosDAgua

    %% ===========================
    %%   Definição das Entidades
    %% ===========================

    class User {
        +int id
        +string name
        +string email
        +bool isAdmin
        +string password
        +string profileImage
        +List~Community~ communities
    }

    class Report {
        +int id
        +User reporter
        +string description
        +string status
        +string reportType
        +Location location
        +List~string~ attachments
    }

    class Location {
        +string city
        +string road
        +string postalCode
        +string neighborhood
        +string state
        +string coords
    }

    class Community {
        +int id
        +string title
        +string description
        +string coverImage
    }

    class CommunityPost {
        +int id
        +User author
        +Community communityId
        +string content
        +List~string~ images
    }

    class EducationContent {
        +int id
        +string title
        +string image
        +User author
        +string contentType
    }

    %% ===========================
    %%   Relações entre Entidades
    %% ===========================

    %% Um usuário pode participar de várias comunidades
    %% Uma comunidade pode ter vários usuários
    User "*" -- "*" Community : participa

    %% Um usuário pode fazer várias denúncias
    %% Uma denúncia pertence a um único usuário
    User "1" -- "*" Report : reports

    %% Um usuário pode criar vários posts em comunidades
    %% Um post pertence a um único autor
    User "1" -- "*" CommunityPost : posts

    %% Um usuário pode criar vários conteúdos educacionais
    %% Um conteúdo pertence a um único autor
    User "1" -- "*" EducationContent : contents

    %% Uma denúncia está associada a uma localização
    %% Uma localização pode estar presente em várias denúncias
    Report "*" -- "1" Location : location

    %% Uma comunidade pode conter vários posts
    %% Cada post pertence a uma comunidade
    Community "1" -- "*" CommunityPost : posts
```