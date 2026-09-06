# blog-schema

PostgreSQL database schema for the blog.

## Apply the schema

```bash
psql <connection_string> -f schema.sql
```

The script is wrapped in a single transaction and is meant to run once against a
fresh database. It creates:

- extensions: `pgcrypto`, `citext`
- enums: `user_role`, `post_status`, `comment_status`
- a `set_updated_at()` trigger function applied to every table with an
  `updated_at` column

## Entity-relationship diagram

![ERD](erd.png)

Regenerate the PNG after editing `erd.mmd`:

```bash
docker run --rm -u root -v "$PWD":/data minlag/mermaid-cli \
  -i /data/erd.mmd -o /data/erd.png -b white -w 1600 -s 2
```

## Tables

| Table        | Purpose                                                              |
|--------------|-----------------------------------------------------------------------|
| `users`      | Authors/editors/admins. `role` gates permissions.                     |
| `categories` | Single taxonomy per post. Self-referencing `parent_id` allows nesting.|
| `tags`       | Free-form labels, many-to-many with posts via `post_tags`.            |
| `media`      | Uploaded images/files; a post can reference one as its cover image.   |
| `posts`      | Blog posts. `search_vector` is a generated column (title/excerpt/content, weighted A/B/C) backing full-text search via a GIN index. |
| `post_tags`  | Join table for the posts↔tags many-to-many relationship.              |
| `comments`   | Threaded via self-referencing `parent_id`. Supports guest commenters (`author_name`/`author_email`) or a logged-in `user_id`. `status` drives moderation. |
| `site_settings` | Singleton (`id` fixed to `1`) holding site-wide branding — title, tagline, banner/avatar `media` references — not tied to any one user. |

## Notes

- Primary keys are `BIGINT GENERATED ALWAYS AS IDENTITY` rather than UUIDs —
  posts/categories are addressed by `slug` externally, so sequential internal
  IDs are simpler and faster to index/join.
- `email`/`username`/`author_email` use `citext` for case-insensitive uniqueness
  without extra `lower()` indexes.
- Deleting a user does not delete their posts (`ON DELETE RESTRICT` on
  `posts.author_id`) — reassign or archive posts before removing an author.
  Comments and media instead fall back to an orphaned state
  (`ON DELETE SET NULL`) so history isn't lost.
- `site_settings` uses the classic Postgres singleton trick: `id SMALLINT
  PRIMARY KEY DEFAULT 1 CHECK (id = 1)`, seeded with one row on init. This
  guarantees at most one row can ever exist, so the app can always query
  `WHERE id = 1` without needing a "settings exist yet?" check.
