# shopping-product-labeler
Google Ads script that auto-labels your entire product catalog (Top Sellers, Mid Sellers, Zombies) based on ROAS. Includes email reports &amp; Google Sheets export (for supplemental feed).
# Google Ads Product Performance Labeler

Automatically categorize your entire Merchant Center catalog based on 30-day ROAS performance.

**Features:**
- ✅ Labels ALL products (not just active ones)
- ✅ Direct Merchant Center API integration
- ✅ No feed tool subscription required
- ✅ Email summaries + Google Sheets tracking
- ✅ Fully configurable thresholds

**Categories:**
- 🟢 Top Sellers (ROAS > 3.2) - configure as you like directly in script
- 🟡 Mid Sellers (ROAS 2.5-3.2) - configure as you like directly in script
- 🔴 Zombies (€0 spend) - configure as you like directly in script
- ⚪ Others (everything else)

Here's how you can automatically label your entire product catalog based on ROAS performance:

𝗦𝘁𝗲𝗽 𝟭: 𝗧𝗵𝗲 𝗚𝗼𝗼𝗴𝗹𝗲 𝗦𝗵𝗲𝗲𝘁

Create a new, empty Google Sheet. This will track your labeled products.
Copy the URL of this sheet (you'll need it in Step 3).


𝗦𝘁𝗲𝗽 𝟮: 𝗚𝗲𝘁 𝗬𝗼𝘂𝗿 𝗠𝗲𝗿𝗰𝗵𝗮𝗻𝘁 𝗖𝗲𝗻𝘁𝗲𝗿 𝗜𝗗

Go to Merchant Center.
Look at the URL: https://merchants.google.com/mc/products/overview?a=123456789
Copy the numbers after a= (this is your Merchant Center ID).


𝗦𝘁𝗲𝗽 𝟯: 𝗧𝗵𝗲 𝗚𝗼𝗼𝗴𝗹𝗲 𝗔𝗱𝘀 𝗦𝗰𝗿𝗶𝗽𝘁

Go to your Google Ads account > Tools & Settings > Scripts.
Create a new script and paste the code. Make sure the Google account used has admin access to your Merchant Center.
Enable the API: Inside the script editor, click "Services" (left sidebar), find "Content API for Shopping v2.1", and enable it.


𝗦𝘁𝗲𝗽 𝟰: 𝗖𝗼𝗻𝗳𝗶𝗴𝘂𝗿𝗮𝘁𝗶𝗼𝗻
Edit the CONFIG section at the top of the script:

- MERCHANT_CENTER_ID: Your MC ID from Step 2
- SPREADSHEET_URL: The link from Step 1
- EMAIL_RECIPIENT: Your email address
- CUSTOM_LABEL: Which label to use (customLabel0-4, default is customLabel2)
- Thresholds: Adjust ROAS thresholds if needed (default: Top Sellers > 3.2, Mid Sellers 2.5-3.2)
- Market Settings: Set CONTENT_LANGUAGE and TARGET_COUNTRY to match your feed (e.g., 'de' and 'DE' for Germany)
- Lookback window to calculate ROAS: default is 30 days, change as you like

Keep DRY_RUN: this ensures the script updates Google sheet (your supplemental feed)

𝗦𝘁𝗲𝗽 𝟱: 𝗧𝗲𝘀𝘁 𝗥𝘂𝗻

Click Preview to test the script.
Authorize when prompted (grant permissions for Ads, Merchant Center, Sheets, and Email).
Check Logs to verify it worked: you should see product counts for each label.
Check your email and Google Sheet - both should have the summary.

𝗦𝘁𝗲𝗽 𝟲: 𝗦𝗰𝗵𝗲𝗱𝘂𝗹𝗲 & 𝗔𝘂𝘁𝗼𝗺𝗮𝘁𝗲

Click Create schedule (clock icon in the script editor).
Set frequency to Every 2 weeks, pick a day (e.g., Monday), and time (e.g., 6 AM).
Save the schedule.

𝗦𝘁𝗲𝗽 7: 𝗦𝗰𝗵𝗲𝗱𝘂𝗹𝗲 & 𝗔𝘂𝘁𝗼𝗺𝗮𝘁𝗲
Attach the created Google Sheet to your Main Product feed as Supplemental feed.


