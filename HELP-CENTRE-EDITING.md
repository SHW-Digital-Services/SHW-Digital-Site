# Editing the SHW Help Centre

The website reads the Help Centre from Markdown files in `KnowledgeBase/`. You do not need Obsidian to manage or publish these articles.

## Edit an article

1. Open the SHW Digital Services project in Visual Studio Code.
2. Open the `KnowledgeBase` folder and choose a category folder, such as `Billing` or `Client Portal`.
3. Edit an article ending in `.md.md`. Category introductions are the `about.md.md` files. Files in `temps/` are unpublished templates.
4. Keep the YAML frontmatter at the top of the file. A published article should include:

   ```yaml
   ---
   title: Article title
   category: Billing
   published: true
   isCategoryHome: false
   ---
   ```

5. Write the article body in standard Markdown. Use regular Markdown links, for example `[Payment methods](payment-methods.md.md)`.
6. Preview locally with `npm run dev:vinext`, then publish the update with `npm run deploy:vinext`.
7. Commit the change to Git so it has a recoverable history.

The Help Centre is built from the files in this folder. The Supabase `knowledge_base` table is not the current content source.
