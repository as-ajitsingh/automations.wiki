---
tags: google-app-script
---

The purpose of this to synchronise google task with todoist

### Why

Google task has very good support from other apps in the ecosystem such as GChat, gmail etc
It is very easy to create/add task from these apps. 

### Problem 
While google task has very good integration from other apps (same ecosystem), it is not a good task manager such as Todoist which provides lot of easy functionality from UI and Productivity perspective. 

### Solution
To create synchronisation using google scripts (which is a free tool from google workspaces) with some limitation on daily quota. 

Every hour an script will run that will take all Tasks and categorise it into four buckets.

1. **Tasks complete and db entry not found** - This would mean that the completed task is already created and checked on the todoist and we don't need to take any action.
2. **Task Complete and DB entry found** - This would mean that the Task is complete and we need to mark Todo as complete and delete the db entry.
3. **Task not complete and db entry not found** - This would mean that Task is created freshly now we need to create Todo and add a db entry
4. **Task not complete and db entry found** - This would mean that the task is completed and was created on todoist. Now we have to check the status of the Todo to see if this was completed and if completed then we have to mark Task as completed as well, along with this delete the db entry as well.

#### DB Entry

Since todoist can not store ids of the Task we need to create a mapping of Task and Todos. we can user Script's Properties DB for this purpose. Which is nothing but a key-value pair. Note that its storage is really low, but in our case  entries in this store will be low and whenever the need is done we can just remove the entry from the store.