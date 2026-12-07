# bfc-blog-content

Blog posts for **bfc.tax**. The website reads `posts.json` from the `main`
branch of this repository every 5 minutes, so a post added here appears on
the site without a code change or a Republish.

## Rules

- Only posts approved by Kyei Baffour are added here.
- Every post goes in `posts.json` as one entry. Nothing else in this
  repository is read by the website.
- Posts are public as soon as they are committed here, even before their
  `publishAt` time, because this repository is public. Keep drafts out of
  it; draft and review in SharePoint, then add the approved post.

## Post format

```json
{
  "id": "art-2026-12-14-example",
  "slug": "example-post-address",
  "title": "Post title",
  "excerpt": "One or two sentences for the blog listing.",
  "content": "<p>Full article as HTML.</p>",
  "date": "December 14, 2026",
  "modified": "December 14, 2026",
  "author": "Kyei Baffour",
  "imageUrl": "https://bfc.tax/...",
  "metaDescription": "Up to about 155 characters.",
  "keywords": ["keyword one", "keyword two"],
  "categories": ["Corporate Tax"],
  "tags": ["owner-manager"],
  "status": "published",
  "publishAt": "2026-12-14T09:00:00-05:00"
}
```

- `slug`: lowercase letters, numbers and hyphens only. It becomes
  `bfc.tax/blog/<slug>`. Reusing the slug of an existing article replaces
  that article on the site.
- `status`: `published` or `draft`. Drafts are never shown.
- `publishAt`: the post appears once this time has passed (Toronto time
  shown as `-05:00` in winter and `-04:00` in summer).
- Required: `id`, `slug`, `title`, `excerpt`, `content`, `date`. Entries
  missing any of these are ignored by the site.
