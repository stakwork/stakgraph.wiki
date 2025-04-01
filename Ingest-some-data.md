### how to get repo data into a graph

#### LSP

check the main [README.md](../blob/master/README.md) file on how to install LSPs. Install the Go and Typescript ones

```
export REPO_URL="https://github.com/stakwork/demo-repo.git"
export LSP_SKIP_POST_CLONE=1
OUTPUT_FORMAT=jsonl cargo run --bin urls
```

this will clone the demo-repo into your /tmp directory, and parse it, creating 2 jsonl files (nodes and edges) in ast/examples

#### in mcp directory

bring up neo4j:

`docker-compose up -d`

run the server:

`yarn`

`yarn dev`

#### in main dir

```
curl -X POST \
 -F "nodes=@./ast/examples/demo-repo-nodes.jsonl" \
 -F "edges=@./ast/examples/demo-repo-edges.jsonl" \
 http://localhost:3000/upload
```

You can see in the server logs, it takes a second to write the data to neo4j

Navigate to 

http://localhost:3000/map?name=App&node_type=Function

In your browser to see a simple sub-tree of links from the main App component in the frontend