# Contact — User Lookup & Search

All requests use BOT identity:
```
nyxid proxy request api-lark-bot /open-apis/contact/v3/...
```

---

## Resolve a user's open_id

Most Lark APIs (IM, calendar free/busy, etc.) require an `open_id` (`ou_xxx`). Use this decision tree:

```
Need someone's open_id?
├── Know their name → Search users (below)
├── Know nothing → List users by department (department_id=0 = root = all)
└── Need "myself" → List users from root dept, match by name
    (DO NOT use /users/me — requires contact:contact.base:readonly
     which is different from contact:user.base:readonly and rarely granted)
```

---

## List users by department

- **Method:** GET
- **Path:** `nyxid proxy request api-lark-bot "/open-apis/contact/v3/users?user_id_type=open_id&department_id=0&page_size=50"`
- **Scopes:** `contact:user.base:readonly`

`department_id=0` is the root department — returns **all users in the org**.

Response `data.items[]` contains:
```json
{
  "name": "Auric",
  "open_id": "ou_5b4954036cfb67d989596874ff5a1de6",
  "user_id": "c466cbd9",
  "union_id": "on_xxx",
  "department_ids": ["0"]
}
```

Paginated — check `data.has_more` and `data.page_token`.

---

## Get user info

- **Method:** GET
- **Path:** `nyxid proxy request api-lark-bot "/open-apis/contact/v3/users/{user_id}?user_id_type=open_id"`

Query params:
- `user_id_type`: `open_id` (default), `union_id`, `user_id`

Returns: `name`, `en_name`, `email`, `mobile`, `avatar`, `department_ids`, `status`.

---

## Search users

- **Method:** POST
- **Path:** `nyxid proxy request api-lark-bot "/open-apis/contact/v3/users/search?user_id_type=open_id" -m POST -d '...'`
- **Scopes:** `contact:user.base:readonly` + `search:user`
- **Body:**
```json
{
  "query": "keyword",
  "page_size": 20,
  "page_token": ""
}
```

Searches by name, email, or mobile. Returns matching users with pagination.

---

## Notes
- **Always use bot identity** for contact lookups — user OAuth scope `contact:contact.base:readonly` is almost never granted
- `/contact/v3/users/me` (user identity) requires `contact:contact.base:readonly` — this is a **different scope** from `contact:user.base:readonly` and is rarely available. Do not attempt.
- To find "myself", list users from root department (`department_id=0`) and match by name

---

## Permissions

| Operation | Scope |
|-----------|-------|
| List users by department | `contact:user.base:readonly` |
| Get user info | `contact:user.base:readonly` |
| Search users | `contact:user.base:readonly`, `search:user` |
