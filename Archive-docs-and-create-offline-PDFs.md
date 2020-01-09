When we add a new minor version of Sensu Go or remove docs that are more than three minor versions old from the docs.sensu.io website, we create an offline PDF copy of the docs and update the Supported Versions page. This article describes how.

- [Create an offline PDF copy of docs](#create-an-offline-pdf-copy-of-docs)
- [Archive a docs version](#archive-a-docs-version)
- [Update the Supported Versions page](#update-the-supported-versions-page)

## Create an offline PDF copy of docs

Follow these steps to create an offline PDF copy of a version of the docs:

1. Clone a local copy of the docs repo, /sensu-docs.
2. Delete the `versions.md` file from your local copy of the docs version you want to PDF.
3. Run a local hugo server with offline layouts:

```
yarn
yarn run server --layoutDir=offline
```

4. Navigate to http://localhost:1313/ and select the product and version you want to PDF. Copy the local URL.
5. Open Acrobat and navigate to *File* → *Create* → *PDF from Web Page* to open the *Create PDF from Web Page* window.
6. Paste the local URL in the *URL:* field.
7. Click **Capture Multiple Levels** and select the following **Settings** options:

- Leave **Get only ... level(s)** selected and change the number of levels to *10*.
- Select **Stay on same path** and **Stay on same server**.

8. Click the **Settings...** button to open the *Web Page Conversion Settings* window. Make sure the *File type* is **HTML**. Under *PDF Settings*, select only **Create bookmarks**.
9. In the *Web Page Conversion Settings* window, click **OK**.
10. In the *Create PDF from Web Page* window, click **Create**.
11. Save the generated PDF file with this naming convention: `sensu-go-5-12_sensu-docs`
12. Save the PDF in Sensu's Amazon S3 account in the `sensu-docs` bucket, inside the `pdfs` folder.

## Archive a docs version

Here's how to remove a version of the docs from docs.sensu.io:

1. Clone a local copy of the docs repo, /sensu-docs, and cd in.
2. Create the archived and product directory. Run:

   `mkdir -p archived/sensu-go`

   The sensu-docs site already includes this folder, so if you're archiving a Sensu Go docs version, you can skip this step.

3. Use git to move the target version into the archive:

   `git mv content/sensu-go/5.0/ archived/sensu-go/`

4. Edit config.toml to remove the version being archived:

   - `vi config.toml`
   - `i` to insert
   - `esc` to exit insert
   - `:w` to write and `:q` to quit vim

5. Edit static.json to update the regex to include the version being archived:

   - `vi static.json`
   - `i` to insert
   - In `"~ ^/sensu-go/5.1[0-2]/?((?<=\/).*)?$": {`, update the range inside `[]` to include the version being archived. For example, to archive version 5.13, update to `[0-3]`.
   - `esc` to exit insert
   - `:w` to write and `:q` to quit vim

6. Commit changes to the sensu-docs repo and create a pull request.

### Create offline PDF of an archived version

If you need to re-create the offline PDF of an archived version of the docs (for example, if you make a major correction in the docs), here's how:

1. Clone a local copy of the docs repo, /sensu-docs, and cd in.
2. Symlink the archived version into the live site content for local server usage.

   a. Change working directory to the product root:
   
   `cd content/sensu-go`
   
   b. Create a relative symlink to the archived doc content:
   
   `ln -sfv ../../archived/sensu-go/5.0`

3. Run `yarn` and `yarn run server --layoutDir=offline`
4. Open `http://localhost:1313/sensu-go/5.0/` and create the offline PDF.

## Update the Supported Versions page

Update the supported versions page (versions.md) each time we release a version of Sensu Go. The required updates depend on whether the release is a new minor version or a patch release:
- If the release is a new minor version (with a new version of documentation):
   - Create an offline PDF of the new docs version.
   - Add a row in the versions.md table for the new minor version.
   - Update the link to the release notes and the offline PDF copy in AWS.
   - Mark the fourth previous version as "Not supported" in the versions.md table. For example, if you add version 5.15, mark version 5.12 as "Not supported."
- If the release is a patch release (e.g., 5.x.x with no new version of documentation):
   - Add a row in the versions.md table for the new release.
   - Update the link to the release notes for the new version. Use the link for the offline PDF copy in AWS as for the last minor version. For example, the 5.14.2 release should link to the same offline PDF copy as 5.14.1 and 5.14.0.