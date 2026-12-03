# Fan Game Wishlist API

A backend API that lets a gaming channel's audience build a wishlist of games they want to see played, and shows the channel the **most-wanted games** ranked by real demand.

> Status: 🚧 In progress (MVP)

---

## Project Card

| Dimension     | Value                                  |
|---------------|----------------------------------------|
| Sector        | Gaming & Creator Economy               |
| Project Type  | Creator Tools › Wishlist               |
| Core Concern  | Reporting (aggregation & ranking)      |
| Audience      | B2C                                    |
| System Type   | OLTP                                   |
| Architecture  | Monolith                               |
| Stack         | C#, ASP.NET Core (.NET 10), EF Core, SQL Server, xUnit |

---

## The Problem

Gaming channels get hundreds of comments asking for different games, scattered across videos.
There is no simple way to know, **with numbers**, which games the audience actually wants most.

This API collects each fan's wishlist in one place and turns it into a ranked list the channel can act on.

---

## Users & Roles

| Role  | Can do                                                        |
|-------|---------------------------------------------------------------|
| Fan   | Register, log in, browse games, manage **their own** wishlist |
| Admin | Everything a guest can, plus add / edit / delete games in the catalog |
| Guest | Browse games and view the most-wanted ranking                 |

---

## Features & Success Criteria

| # | Feature            | Done when                                                         |
|---|--------------------|-------------------------------------------------------------------|
| 1 | Register & login   | A valid login returns a JWT that works on protected endpoints     |
| 2 | Browse games       | Search by name, paginated (default 20, max 50 per page)           |
| 3 | Manage catalog     | Admin can add, edit and soft-delete games                         |
| 4 | Add to wishlist    | The game appears in the fan's wishlist immediately                |
| 5 | Remove from wishlist | The game disappears from the fan's wishlist                    |
| 6 | My wishlist        | A fan sees only their own list, newest first                      |
| 7 | Most wanted        | Top N games ranked by number of fans who added them (default 10, max 50) |

---

## Business Rules

1. A fan **cannot add the same game twice** to their wishlist.
2. A fan can have **at most 20 games** in their wishlist.
3. Only an **Admin** can add, edit or delete games in the catalog.
4. Deleting a game is a **soft delete**: it disappears from the catalog and from the ranking, but wishlist history is kept.
5. A fan's identity always comes from the **JWT**, never from the request body.

---

## Out of Scope (MVP)

- Comments or reviews on games
- Image uploads
- Notifications
- YouTube integration
- Frontend (Swagger / Postman are used to test the API)

---

## API

| Method | Endpoint                          | Who   | Success | Errors              |
|--------|-----------------------------------|-------|---------|---------------------|
| POST   | `/api/auth/register`              | Guest | 201     | 400, 409            |
| POST   | `/api/auth/login`                 | Guest | 200     | 401                 |
| GET    | `/api/games?search=&page=&pageSize=` | Guest | 200  | 400                 |
| POST   | `/api/games`                      | Admin | 201     | 400, 401, 403, 409  |
| PUT    | `/api/games/{id}`                 | Admin | 204     | 400, 401, 403, 404  |
| DELETE | `/api/games/{id}`                 | Admin | 204     | 401, 403, 404       |
| GET    | `/api/wishlist/me`                | Fan   | 200     | 401                 |
| POST   | `/api/wishlist`                   | Fan   | 201     | 400, 401, 404, 409, 422 |
| DELETE | `/api/wishlist/{gameId}`          | Fan   | 204     | 401, 404            |
| GET    | `/api/games/most-wanted?top=10`   | Guest | 200     | 400                 |
| GET    | `/health`                         | Guest | 200     | —                   |

### Error meanings

| Code | Meaning in this API                                              |
|------|------------------------------------------------------------------|
| 400  | Invalid input (missing field, bad email, page size too large)    |
| 401  | Not logged in, or the token is invalid                           |
| 403  | Logged in, but the role is not allowed                           |
| 404  | Game not found (or soft-deleted)                                 |
| 409  | Duplicate: email already registered, game name exists, or game already in wishlist |
| 422  | Valid request, but a business rule refuses it (wishlist limit of 20 reached) |

All errors are returned in the standard `ProblemDetails` format.

---

## Getting Started

_To be completed in Step 2._

---

## Design Decisions

_To be completed as the project is built._

---

## Future Improvements

_To be completed at the end._

**Live demo:** http://wishlist-api.runasp.net/swagger
