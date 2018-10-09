# Overview
In interest of transparency and making our team's work more accessible and digestible to the org, Team Bleed sends out a monthly update to staff (via email) summarizing the work we completed and why it is important to the org. In this email, we only include work done that is relevant to the org at large. Here, we'll post the monthly technical updates specific to the Chompy app. 

## September 2018
- Rock the Vote & Turbo Vote import jobs now broken into two separate jobs to help with uploading large files. 
  - One job to process CSV
  - One job to create post in Rogue
- Update to Rock the Vote import - adds an additional check before we use the given campaign id and run id. We used to just use them if both existed, now we only use them if both exist and are integers.

## August 2018
- Clockwork is now added to Chompy
- Users are now able to import CSVs from Excel
- Chompy will only try a job once (before it was set to three tries)
  - This was done when we started seeing Chompy re-import some Historic FB shares. At the time, the Historic FB share job didn’t have logic to check if a post existed already in Rogue before creating a new one so there were dupes (3 for each record that was imported since the job tried 3 times). 
- Historic FB share job now includes logic to check if a post already exists in Rogue before trying to create a new one (determines by `northstar_id`, `campaign_id`, `type`, and `created_at` match).

## June 2018
- Killed Horizon in favor of running the queue directly. 
- Added React in order to have a simple progress bar when records are being chomped.
