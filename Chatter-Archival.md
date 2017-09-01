"What is the retention policy on Chatter?  If we had an HR issue with a salesperson using the tool inappropriately do we have the capability to pull his/her chatter communication for the past 6 months, 8 months, 12 months, etc.?"

Posts and comments that users make -- Posts and comments that users make in Chatter are retained during the entire time that a customer's applicable org remains provisioned. These stay around forever until the customer does something with them. We don't delete or archive chatter posts automatically. 
 
Tracked Feed Updates -- Posts created due to changes made to records(not posted by users) are handled slightly differently. Currently tracked feed updates that are older than 45 days and have no likes or comments are deleted automatically. The tracked feed updates no longer appear in the feed. However, if auditing is enabled for a tracked field, the audit history for that field is still available.
 
Source: https://developer.salesforce.com/docs/atlas.en-us.salesforce_app_limits_cheatsheet.meta/salesforce_app_limits_cheatsheet/salesforce_app_limits_chatter.htm
 
Chatter Groups - There is group archiving, but it still does not delete feed items. See more info here: https://help.salesforce.com/articleView?id=collab_group_archive_admin.htm&type=0
 
Customers do also have options for setting more granular retention policies using AppExchange apps. One example is here: https://appexchange.salesforce.com/listingDetail?listingId=a0N30000009viBiEAI