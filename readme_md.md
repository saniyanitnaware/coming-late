# Warehouse Shipment Summary

## What This Page Does
This project runs a Python script (`shipment_summary.py`) directly inside a web page (`index.html`). It reads monthly warehouse order data from `orders.csv`, calculates revenue from shipped orders by warehouse, counts cancelled orders, finds the warehouse with the most pending orders, and lets you download the final report as `summary.txt`.

## How to Open It
- **Online (GitHub Pages):** Once published, open your GitHub Pages website link in any web browser on your computer or phone. Wait a few seconds for Python to load, then click **Run the summary**.
- **On Your Computer:** Because browsers block loading local CSV and Python files directly from your hard drive for security reasons, open the folder in a local web server (such as the VS Code Live Server extension, or by running `python -m http.server` in your terminal and visiting `http://localhost:8000`).

## How to Change the Data in `orders.csv`
1. Open `orders.csv` in any plain text editor (like Notepad, TextEdit, or VS Code) or directly on GitHub by clicking the pencil icon.
2. Keep the first header line exactly the same:
   `order_id,warehouse,item,quantity,unit_price,status`
3. Add, edit, or delete rows below the header using commas to separate values. Make sure `status` is `Shipped`, `Pending`, or `Cancelled`.
4. Save the file and refresh the web page to run the summary with your updated data.