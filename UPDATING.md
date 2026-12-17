# Updating your site

Every change you save on GitHub goes live in about two minutes. You can make all of these edits in your web browser: open the file on github.com, click the pencil icon, make your change, and click "Commit changes."

## Common edits

- **Add a blog post:** open the `content/blog` folder, click "Add file" → "Create new file," and name it something like `my-new-post.md`. Start it with:

  ```
  ---
  title: "Your Title"
  date: 2027-01-15
  summary: "One sentence that appears on the blog list."
  ---
  ```

  Then write the post underneath. Leave a blank line between paragraphs.
- **Add your Calendly link:** in `hugo.yaml`, put the link between the quotes on the `booking:` line. A "Book a time to talk" button then appears on the Work with me page.
- **Edit your bio:** `content/_index.md`
- **Edit your tagline, email, or title:** `hugo.yaml`
- **Edit jobs:** `data/experience.yaml`
- **Edit boards and service:** `data/service.yaml`
- **Edit "What I do," skills, education, or news:** `data/skills.yaml`
- **Edit career highlights:** `data/highlights.yaml`
- **Edit the flip-book pages on the home page:** `data/flipbook.yaml` (one page per position, newest first; `post:` is the file name of a related blog post, without `.md`)
- **Replace your CV:** upload a new PDF to `static/files/` named `Catherine_Breen_CV.pdf`
- **Replace your photo:** upload to `static/images/` named `cathy-breen.jpg`

In the `.yaml` files, keep the indentation and the quote marks just as they are.

## Settings

- `params.mysite.credit` in `hugo.yaml`: set to `false` to remove the "Created using GaryKing.org/mysite" footer line.
- `params.mysite.discovery`: set to `false` to remove the hidden generator tag and search-engine data.

You can also just ask your AI assistant to make any of these changes.
