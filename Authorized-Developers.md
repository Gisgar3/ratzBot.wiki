*This page is meant as a reference for authorized developers of **ratzBot**.*  
# File Information and Reference  
**ratzBot** was developed to record information by appending data to specific files (which are excluded from public releases.) This is a list of files excluded and their main purpose:  

**`./exclude/approvedmessage.ratz`** | Messages that were banned by **ratzBot**, but have been approved for viewing by administration.  

**`./exclude/bannedmessages.ratz`** | Messages that were banned by **ratzBot** for relating to blocked topics.  

**`./exclude/bannedusers.ratz`** | Users banned from messaging channels.  

**`./exclude/errors.ratz`** | Errors returned by **ratzBot**; currently only relates to *WebSocket* connection errors.  

**`./exclude/removedauthmessages.ratz`** | Messages that were removed from un-authorized users.  

**`./exclude/users.ratz`** | Users that have been authorized to message channels.  
# Message Content Structure  
**ratzBot** checks messages in Discord by using ``if`` statements. For example:  
```javascript
if (message.content.toString() == "/ratz showcommands") {
     // Do something  
}
```
**ratzBot** will check each chat message and see if it equals ``/ratz showcommands`` and if it does, it will run the code given within the statement. Some commands *also* require user-preference values; for example:  

```javascript
if (message.content.startsWith("/ratz steamuserinfo ") {  
     var result = message.content.slice(20);  
     // Do something  
}
```
This will let **ratzBot** know that it is a command with user-preference values and will then ``slice`` out the command itself and leave just the user value (which will later be used within the code execution.)
