GAnalytics4SP brings it own settings-page.  
Go to "Site Settings" and open "Google Analytics" under "Site Collection Administration".

![settings](https://raw.githubusercontent.com/nils-a/ganalytics4sp/wiki/Images/Google%20Analytics%20SiteSettings.png)

The page is rather simple - there is only one setting: **Tracking-ID**. If you set it to empty, no tracking will be done - if you set it to non-empty tracking will be done using the given tracking-id. 

There is no validation of the tracking-id - so use the right one or tracking will break... (I'd suggest "[Google Tag Assistent](https://chrome.google.com/webstore/detail/tag-assistant-by-google/kejbdjndbnbjgmefkgdddjlbokphdefk)" to check if tracking works...)