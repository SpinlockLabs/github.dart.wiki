GitHub.dart is going to transition to a new service based API. This should help keep the `GitHub` class from being too cluttered.

## Issue

The `GitHub` class is a bit crowded with a lot of API methods. They could be grouped together into individual service classes (see the `GitService` for an example). 

This would also make unittests and integration tests much cleaner.

Possible groups that could result in a separate Serviceinto the following categories:
* CollaboratorService
* CommitService
* ContentsService
* GitService (already implemented)
* RepositoryService
* PullRequestService
* ... and more ...

An good place for inspiration are the Java and Go GitHub client libraries:
* https://github.com/eclipse/egit-github/
* https://github.com/google/go-github/