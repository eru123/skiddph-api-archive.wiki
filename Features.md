## Core
### Routing
 - base URL support
 - Parent-Childs Model
 - GET and POST Method Support
 - Custom Method Support (e.g. PUT, DELETE, PATCH)
 - Pipeline-Arguments Based Handler
 - Parent Route Exception Handler
 - Parent Route Error Handler

### Request
 - Dynamically Get IP Address from Origin
 - Get JSON Request
 - Get Query
 - Get Header
 - Allow CORS Origin on Request
 - Structured JSON/POST data Schema-based validation

### Fetch
 - Simple GET and POST Curling methods

### Config
 - Global Shared Configuration
 - Handles all types of configuration for the App

### Bootstrapper
 - Smart load of ENV file
 - Smart Load of App and Plugin Config
 - Supports pre and post config loader

### Functions
 - global accessible functions for easy access
 - object mapper support

## Plugins

### SMTP
 - Multiple SMTP Connections
 - Dynamic Configurable SMTP Model

### Database
 - Multiple Database Connection Support
 - Database Model for Simple CRUD Operations
 - Eloquent Row for Basic CRUD Operations
 - Database Custom Query Support
 - Database Raw Query Parser with data binding
 - Table abstract Model with dynamic functions and Row fields casting
 - Temporarily used [Phinx](https://phinx.org) for Migrations and Seeding

### File Uploader
 - Connector for Local as Storage
 - Connector for AWS S3 Bucket as Storage
 - Upload, Stream and Download Handler
 - Support Storing of File hash for File Integrity
 - Support file access privacy for Public, Private and Protected with Password

### Authentication
 - Custom JWT Model
 - JWT-based Authentication
 - Role-based API Access Control
 - Support for Email 2FA
 - Custom Email Templates for Verifications

## Helpers

### DateTime
 - Supports Time Emulation
 - Dynamic DateTime Parser
 - Time Translator

### Args
 - Create Arguments returnable for Pipes

### File
 - Clean path
 - Support for Magic Directory that auto creates missing path
 - Smart file data handling
 - Smart file touch with path fixer
 - Get file extension

### Rand
 - Safely Randomize a number

### Arr
 - Custom Array Object for Mapping data inspired by lodash




