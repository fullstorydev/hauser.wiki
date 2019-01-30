Keep two things in mind when analyzing your Data Export data:

1. Rows are individual events created during sessions
2. Individual sessions can be found by grouping on a compound key of `sessionid` + `userid`

More information about how FullStory defines sessions can be found [here](https://help.fullstory.com/using/133790-what-defines-a-session-in-fullstory).

All SQL examples are written in Postgres SQL.

## Individual session count
```sql
select count(*) as "total recorded session count for your org"
from 
(select sessionid, userid
from fsexport 
group by sessionid, userid)
```
![image](https://user-images.githubusercontent.com/45576380/51409323-7614d380-1b2f-11e9-9f73-e5d5be26b16f.png)

## Most active sessions
You can find session activity (the number of events generated per session) by counting the aggregated rows once they are grouped by `sessionid` and `userid`. 

This example also demonstrates how you can construct FullStory session replay URLs. You can find `your org id` by going to the JavaScript snippet on the settings page in the FullStory application: `window['_fs_org'] = 'your org id';` 
```sql
select count(sessionid) as "events per session",
'https://app.fullstory.com/ui/'||'your org id'||'/session/'||userid||':'||sessionid as "session replay URL"
from fsexport 
group by sessionid, userid
having "events per session" > 35
order by "events per session" desc
```
![image](https://user-images.githubusercontent.com/45576380/50705678-90c45400-1029-11e9-8c06-8b9bfa10f354.png)

## Sessions by length
You can compute session length by finding the difference between the Min and Max `eventstart` values.
```sql
select trunc(extract(second from (Max(eventstart) - Min(eventstart)))/60, 2) as "session length (minutes)",
count(sessionid) as "events per session",
'https://app.fullstory.com/ui/'||'your org id'||'/session/'||userid||':'||sessionid as "session replay URL"
from fsexport 
group by sessionid, userid
order by "session length (minutes)" desc
```
![image](https://user-images.githubusercontent.com/45576380/50705875-295ad400-102a-11e9-9e5a-a79b9159b26a.png)

## Top users
Grouping on `userid` and counting `distinct sessionid` will provide the number of sessions for each user. You can use this to discover your most active users. Users that have been identified with [FS.indentify()](https://help.fullstory.com/develop-js/identify) will have email addresses.
```sql
select userid as "user id", 
useremail as "email", 
count(distinct sessionid) as "sessions per user",
count(sessionid) as "total events"
from fsexport 
group by userid, useremail
order by "sessions per user" desc
```
<img src="https://user-images.githubusercontent.com/45576380/51942995-68403780-23e6-11e9-8b62-355dff824d8f.png" width=75% />

## Top pages
You can discover the top pages visited by your users by grouping on `pageurl` and then calculating the average sessions per user for each page.
```sql
select pageurl as "page", 
count(distinct userid) as "unique users", 
count(sessionid) as "total sessions",
"total sessions"/"unique users" as "avg sessions per user"
from fsexport 
group by pageurl
order by "avg sessions per user" desc

```
![image](https://user-images.githubusercontent.com/45576380/51939928-9f124f80-23de-11e9-9b75-945a24adcdd6.png)