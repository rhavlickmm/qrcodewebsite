# Website content

These files drive parts of multimodal.ventures. Edit them here on GitHub and
the site picks the change up within an hour — there is no deploy to run.

| File | Controls |
| --- | --- |
| `portcos.json` | The full portfolio list |
| `batches.json` | Which YC batches are shown |
| `news.json` | The News page |
| `featured.json` | The companies on the home page |

## Editing

Click a file, then the pencil icon, make the change, and **Commit changes**.

Two rules that cover almost every mistake:

- Every entry sits between `{` and `}`, and entries are separated by commas —
  but the **last** entry must not have a comma after it.
- Text goes in `"double quotes"`. Numbers and `true` / `false` do not.

If the file ends up invalid, the site keeps showing the last good version
rather than breaking. Fix the file and it recovers on its own. You can also
undo any change from the file's **History** tab.

## news.json

Items appear top to bottom in `sortorder` order. An item is either a video or
an image.

```json
{
  "id": 4,
  "title": "Shown under the item",
  "video_provider": "wistia",
  "video_id": "rbtjrhisnb",
  "link": "https://optional-link.com",
  "sortorder": 4,
  "public": true
}
```

| Field | Notes |
| --- | --- |
| `title` | Required. Shown under videos, and used as the image's alt text. |
| `video_provider` | `"wistia"` or `"vimeo"`. |
| `video_id` | Just the ID, not the whole URL — e.g. `rbtjrhisnb`. |
| `image` | For an image item instead of a video. See below. |
| `image_width` / `image_height` | Optional, in pixels. Stops the page jumping as the image loads. |
| `link` | Optional. Makes the item clickable. |
| `sortorder` | Lower numbers first. |
| `public` | Set to `false` to hide an item without deleting it. |

### Adding an image

1. Open the `logos` folder → **Add file** → **Upload files**, and commit.
2. Click the uploaded file, then the **Raw** button, and copy the address bar URL.
3. Use it as `image`:

```json
{
  "id": 5,
  "title": "Press clipping, December 2026",
  "image": "https://raw.githubusercontent.com/rhavlickmm/qrcodewebsite/refs/heads/main/logos/clipping.png",
  "sortorder": 5,
  "public": true
}
```

## featured.json

Same field names as `portcos.json`, so an entry can be copied straight across.

| Field | Notes |
| --- | --- |
| `name`, `description`, `website` | All required. |
| `logo` | Required. A URL, same as in `portcos.json`. |
| `ycpage` | `null` if they never went through YC. |
| `status` | `"active"`, `"acquired"` or `"inactive"`. Only `acquired` shows a badge. |
| `showlogobackground` | `true` puts a white disc behind a logo drawn for light backgrounds. |
| `sortorder` | Lower numbers first. |
| `public` | `false` hides the company. |
