## Conversion drop-off
You can find individual sessions where users completed one action in a conversion funnel, but not a subsequent action. In this example, we're finding users who clicked a "Checkout" button but not a "Purchase" button on an ecommerce site.

This example also demonstrates how you can construct FullStory session replay URLs. You can find `your org id` by going to the JavaScript snippet on the settings page in the FullStory application: `window['_fs_org'] = 'your org id';`

```sql
select fs1.eventtargettext as "checkout event",
fs2.eventtargettext as "purchase event",
fs1.useremail as "email",
'https://app.fullstory.com/ui/'||'your org id'||'/session/'||fs1.userid||':'||fs1.sessionid as "session replay URL"
from fsexport fs1
left outer join
(select userid, sessionid, eventtargettext
from fsexport
where eventtargettext = 'Purchase') fs2
on fs1.userid = fs2.userid and fs1.sessionid = fs2.sessionid
where "checkout event" = 'Checkout' and "purchase event" is null
```
![image](https://user-images.githubusercontent.com/45576380/52014689-34c8e000-24ae-11e9-91f9-ff98966bf385.png)