# Smart Expense Tracker

Track daily expenses in Indian rupees, compare monthly spending with a budget and see which categories account for the most spending.

## Run on your laptop

1. Choose **Code → Download ZIP** on GitHub and extract the folder.
2. Open **index.html** in a modern browser. No installation or account is required.
3. Choose a month and select **Set budget**. Use **Add expense** to enter a description, amount, category and date.
4. Use **Edit** to correct an entry or **Delete** to remove it. Changing an entry's date moves it to that month.
5. Choose **Export CSV** to download the selected month's expenses for a spreadsheet.

## Data and privacy

The app uses browser local storage and makes no network requests. Entries are visible to anyone using the same browser profile and are not encrypted by the app. They do not sync between devices. Keep the file at the same location and use the same browser. Local file storage varies by browser. Clearing site data or ending a private session can erase entries. CSV export excludes budgets and there is no import feature.

## Quick check

Set a ₹100 budget and add ₹123.45 for lunch. The dashboard should show ₹23.45 over budget. Edit lunch to ₹50 and check that ₹50 remains. Switch months and back, reload, then export and check the amount in the CSV.

## Contributing

The layout, styles and JavaScript are in index.html. Amounts are stored as whole paise. Please use fictional data in bug reports.
