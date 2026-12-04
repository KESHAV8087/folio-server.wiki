# Design

Folio is a book discovery and reading community. Book data comes from the Open Library API; Folio stores users, reviews, shelves, follows, reading lists, and a local copy of each book people interact with in MongoDB through Mongoose.

## UML class diagram

```mermaid
classDiagram
    direction LR

    class User {
        <<abstract>>
        +ObjectId _id
        +String username
        +String password
        +String firstName
        +String lastName
        +String email
        +String phone
        +String bio
        +Role role
        +Date createdAt
    }
    class Reader {
        +String[] favoriteGenres
        +Number readingGoal
    }
    class Curator {
        +String expertise
        +String website
    }
    class Admin {
        +String department
        +Date moderatorSince
    }
    User <|-- Reader
    User <|-- Curator
    User <|-- Admin

    class Book {
        +String _id
        +String title
        +String[] authors
        +Number coverId
        +Number firstPublishYear
    }
    class Review {
        +ObjectId _id
        +Number rating
        +String text
        +Date createdAt
    }
    class ReadingList {
        +ObjectId _id
        +String title
        +String description
        +Date updatedAt
    }
    class ShelfEntry {
        +ObjectId _id
        +ShelfStatus status
        +Date updatedAt
    }
    class Follow {
        +ObjectId _id
        +Date createdAt
    }
    class Role {
        <<enumeration>>
        READER
        CURATOR
        ADMIN
    }
    class ShelfStatus {
        <<enumeration>>
        WANT_TO_READ
        READING
        READ
    }

    User "1" --> "0..*" Review : writes
    Book "1" --> "0..*" Review : receives
    Curator "1" --> "0..*" ReadingList : curates
    ReadingList "0..*" --> "0..*" Book : contains
    Reader "1" --> "0..*" ShelfEntry : shelves
    Book "1" --> "0..*" ShelfEntry : shelved in
    User "1" --> "0..*" Follow : follower
    User "1" --> "0..*" Follow : followee
```

Notes on the diagram: `Book._id` is the Open Library work id (for example OL27482W). `Review.rating` is 1 to 5. `User.email` and `User.phone` are private: only the user and admins can see them.

## Relationships

| Kind | Relationship | Implemented as |
| --- | --- | --- |
| One to many | Book has many Reviews; User writes many Reviews | `reviews.book`, `reviews.user` (one review per user per book) |
| One to many | Curator curates many ReadingLists | `lists.curator` |
| Many to many | Reader and Book, through ShelfEntry with a status | `shelves` collection (`user`, `book`, `status`) |
| Many to many | User follows User | `follows` collection (`follower`, `followee`) |
| Many to many | ReadingList and Book | `lists.books` array of book ids |

## User models

Users share one `users` collection with a Mongoose discriminator on `role`, so each role has its own model and attributes:

- **Reader**: `favoriteGenres`, `readingGoal`. Keeps shelves (Want to read, Reading, Read) and writes reviews.
- **Curator**: `expertise`, `website`. Creates, edits, and deletes reading lists, adds books to them, and writes reviews.
- **Admin**: `department`, `moderatorSince`. Admin dashboard to change member roles, delete members, and remove any review or list.

## Domain models

Book, Review, ReadingList (plus ShelfEntry and Follow as association models).