# Contact — User Lookup & Search

## API Reference

### Get user info
- GET /open-apis/contact/v3/users/{user_id}
- Also: /open-apis/contact/v3/users/me (user identity only)

### Search users
- POST /open-apis/contact/v3/users/search
- Body: query (keyword), page_size, page_token

## Notes
- Bot can look up any user in the org by open_id
- User identity for /users/me requires contact:user.base:readonly scope (hard to get)
- Prefer bot identity for contact lookups
