``` mermaid

graph TD
    subgraph Frontend (React/Vue.js)
        UI[User Interface]
    end

    subgraph Spring Boot Backend
        direction LR

        subgraph REST Controllers
            AuthC[AuthController]
            BookC[BookController]
            ReviewC[ReviewController]
            UserListC[UserListController]
            FollowC[FollowController]
            UserC[UserController]
        end

        subgraph Services
            AuthS[AuthService]
            UserS[UserService]
            BookS[BookService]
            GoogleBooksS[GoogleBooksService]
            ReviewS[ReviewService]
            ReadingListS[ReadingListService]
            FollowerS[FollowerService]
            RecommendationProducerS[RecommendationProducerService]
            RecommendationConsumerS[RecommendationConsumerService]
        end

        subgraph Repositories
            UserR[UserRepository]
            BookR[BookRepository]
            ReviewR[ReviewRepository]
            ReadingStatusR[ReadingStatusRepository]
            FollowerR[FollowerRepository]
            UserListR[UserListRepository]
            ListBookR[ListBookRepository]
            RecommendationR[RecommendationRepository]
        end

        subgraph Kafka Topics
            UserInteractionsTopic(user-interactions)
            BookRecommendationsTopic(book-recommendations)
        end

        subgraph Databases
            AppDB[(App Database)]
            RecDB[(Recommendations DB/Cache)]
        end
    end

    subgraph External Services
        GoogleBooksAPI[Google Books API]
    end

    UI -- HTTP/S Requests --> AuthC
    UI -- HTTP/S Requests --> BookC
    UI -- HTTP/S Requests --> ReviewC
    UI -- HTTP/S Requests --> UserListC
    UI -- HTTP/S Requests --> FollowC
    UI -- HTTP/S Requests --> UserC

    AuthC --> AuthS
    AuthC --> UserS
    UserC --> UserS

    BookC --> BookS
    BookS --> BookR
    BookS --> GoogleBooksS
    GoogleBooksS --> GoogleBooksAPI

    ReviewC --> ReviewS
    ReviewS --> ReviewR
    ReviewS -- Publishes ReviewPostedEvent --> UserInteractionsTopic

    UserListC --> ReadingListS
    ReadingListS --> ReadingStatusR
    ReadingListS -- Publishes ReadingListUpdatedEvent --> UserInteractionsTopic

    FollowC --> FollowerS
    FollowerS --> FollowerR

    UserInteractionsTopic -- Consumed by --> RecommendationConsumerS
    RecommendationConsumerS --> RecommendationR
    RecommendationR --> RecDB
    RecommendationConsumerS -- Publishes RecommendationUpdatedEvent --> BookRecommendationsTopic

    BookRecommendationsTopic -- Consumed by --> UserC
    BookRecommendationsTopic -- Consumed by --> BookC
    UserC --> RecommendationR
    BookC --> RecommendationR
    
    AuthS --> UserR
    UserS --> UserR
    ReviewS --> UserR
    ReviewS --> BookR
    ReadingListS --> UserR
    ReadingListS --> BookR
    FollowerS --> UserR
    AppDB <--> UserR
    AppDB <--> BookR
    AppDB <--> ReviewR
    AppDB <--> ReadingStatusR
    AppDB <--> FollowerR
    AppDB <--> UserListR
    AppDB <--> ListBookR