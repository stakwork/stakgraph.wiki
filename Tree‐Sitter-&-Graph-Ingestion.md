# Tree-Sitter
To create graphs, we use abstract syntax trees, which we can query for nodes and patterns of interest using Tree-sitter. Using Tree-sitter queries, we identify programming patterns of interest and use these queries to capture nodes and relationships in the code base. Treesitter has official support for many languages, as seen on the playground, [Treesitter Playground](https://tree-sitter.github.io/tree-sitter/7-playground.html). The community develops the rest and are not hosted on a playground. 

## How to use the Tree-sitter playground. 
The Tree-sitter playground at [Playground](https://tree-sitter.github.io/tree-sitter/7-playground.html) has three critical sections:
### Code Snippet
    - This is where you paste the code snippets of interest
### Query Section
    - This section is where we write our Treesitter queries
### Abstract Syntax Tree
    - This section presents the AST of the code snippet that we use to write effective queries

# Graph Ingestion Flow
The following steps outline how code is processed when build a graph from code:

  [ ] Repository and Language Nodes

  [ ] Files and Directories (including package files and configuration files)

  [ ] Libraries Nodes

  [ ] Imports Nodes (section at top that includes all the modules, dependencies, and libraries within that file)

  [ ] Variables Nodes

  [ ] Classes Nodes

  [ ] Instances and Traits Nodes

      [ ] Instance - Of → Class Edges

      [ ] Class  - Contains → DataModel Edges

  [ ] DataModel Nodes

  [ ] Functions and Tests Nodes

     [ ]Class - Operand → Function 

     [ ] Function - Calls → Requests

     [ ] Endpoint Nodes

     [ ] Function - Contains → DataModel

     [ ] Function - Contains → Var

  [ ] Page Nodes

     [ ] Function  - Renders → Page

     [ ] Class - Renders → Page (like Angular and Ruby)

     [ ] Page - Renders → Page (like Angular)

  [ ] Process Endpoints 

     [ ] Collect Endpoint Nodes

     [ ] Endpoint - Handler → Function 

     [ ] Resolve Endpoint Groups

  [ ] Finalize Graph

     [ ] Import Edges: File - Imports → Var/Function/Class/DataModel

     [ ] Collect integration Tests

     [ ] Function - Calls → Function: Function Calls

     [ ] Clean Graph: Remove Classes that are not implemented (they are now DataModels)

  [ ] Linker

     [ ] Request - Calls → Endpoint (for full-stack repositories like Next.js)


And then we have a complete Graph.