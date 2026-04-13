# Wiki — Knowledge Base

## API Reference

### List spaces
- GET /open-apis/wiki/v2/spaces

### Get space info
- GET /open-apis/wiki/v2/spaces/{space_id}

### Get node
- GET /open-apis/wiki/v2/spaces/{space_id}/nodes/{node_token}
- CRITICAL: wiki token ≠ doc token. Use this endpoint to extract obj_token and obj_type

### List child nodes
- GET /open-apis/wiki/v2/spaces/{space_id}/nodes?parent_node_token=xxx

### Create node
- POST /open-apis/wiki/v2/spaces/{space_id}/nodes

## Common Pitfalls
- Wiki links require resolution: get node → extract obj_token → use obj_token for doc/sheet/bitable operations
