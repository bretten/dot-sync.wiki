# What design patterns are used?

- `Domain driven design` - Breaks the libraries up into logical domains and layers (Domain -> Application -> Infrastructure)

## What does each layer in a domain do?
- `Domain` - Where the business/domain logic, events and entities lives. I try to make this as **dependency-agnostic** as possible. The fewer nuget packages, the better
- `Application` - It orchestrates the main parts of the domain layer into services that can be executed during runtime
- `Infrastructure` - Implementations of contracts in the Domain/Application layer that rely on external dependencies

## What are the domains?

- `FileSystem` - Represents a file system that contains storage locations, files, and how the interact with each other.

### FileSystem
The entities are:
- [File](https://github.com/bretten/dot-sync/blob/main/src/FileSystem/DotSync.FileSystem.Domain/FileSystems/Entities/DotFile.cs): A file in a file system that is to be synced with the system - it will be pushed to all cloud storages
- [StorageLocation](https://github.com/bretten/dot-sync/blob/main/src/FileSystem/DotSync.FileSystem.Domain/FileSystems/Entities/StorageLocation.cs): A storage location. A local storage location represents a storage on the host machine and a cloud storage location (like S3) represents cloud storage
- [SyncedFile](https://github.com/bretten/dot-sync/blob/main/src/FileSystem/DotSync.FileSystem.Domain/FileSystems/Entities/SyncedFile.cs): A join table entity that represents if a File has been synced to a StorageLocation
