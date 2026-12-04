# How to Publish Your Project on GitHub Pages

Follow these steps to put your project online for free using GitHub Pages:

1. **Create a Public Repository:**
   * Log in to your account at [github.com](https://github.com).
   * Click the **+** icon in the top-right corner and select **New repository**.
   * Give your repository a name (for example, `warehouse-shipment-summary`).
   * Make sure **Public** is selected, then click **Create repository**.

2. **Upload Your Five Files:**
   * On your new repository page, click the **uploading an existing file** link.
   * Drag and drop all five files (`index.html`, `shipment_summary.py`, `orders.csv`, `README.md`, and `PUBLISHING.md`) directly into the upload box.
   * Make sure all five files are at the top level and **not** inside a folder.
   * Scroll down and click **Commit changes**.

3. **Turn On GitHub Pages:**
   * Click the **Settings** tab near the top of your repository page.
   * In the left sidebar, click **Pages**.
   * Under **Build and deployment**, find **Source** and make sure **Deploy from a branch** is selected.
   * Under **Branch**, change `None` to **main**, leave the folder set to **/ (root)**, and click **Save**.

4. **Open Your Live Website:**
   * Wait 1 to 2 minutes, then refresh the **Pages** settings screen.
   * A box will appear at the top saying *"Your site is live at..."* with your link. Click **Visit site** to open your project!

## Troubleshooting

### A file cannot be found on the page
* Check the main code tab of your GitHub repository to ensure all five files (`index.html`, `shipment_summary.py`, `orders.csv`, `README.md`, `PUBLISHING.md`) are listed directly at the top level, not inside a subfolder.
* Check the spelling and capitalization of every filename. GitHub Pages is case-sensitive, so `orders.csv` must be all lowercase (not `Orders.csv` or `orders.csv.txt`).

### Changes do not appear yet
* GitHub Pages usually takes 1 to 3 minutes to update after you edit or upload a file. Wait a couple of minutes and refresh the page.
* Your browser may be showing an older saved version of the page. Force a fresh reload by pressing **Ctrl + Shift + R** (Windows/Linux) or **Cmd + Shift + R** (Mac), or open the link in a private/incognito window.