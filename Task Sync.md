---
tags: google-app-script, todoist, google-tasks
---

The purpose of this to synchronise google task with todoist. Right now only supports Creation and completion of Task.

### Why

Google task has very good support from other apps in the ecosystem such as GChat, gmail etc
It is very easy to create/add task from these apps. 

### Problem 
While google task has very good integration from other apps (same ecosystem), it is not a good task manager such as Todoist which provides lot of easy functionality from UI and Productivity perspective. 

### Solution
To create synchronisation using google scripts (which is a free tool from google workspaces) with some limitation on daily quota. _Also I will be using word Task for google task and Todo for task/item on todoist._ 

For interaction with todoist, I am using sync api v9.

Every hour an script will run that will take all Tasks and categorise it into four buckets.

1. **Tasks complete and db entry not found** - This would mean that task is complete as well as todo is completed and we need not to take any action.
2. **Task Complete and DB entry found** - This would mean that the Task is complete and we need to mark Todo as complete and delete the db entry.
3. **Task not complete and db entry not found** - This would mean that Task is created freshly now we need to create Todo and add a db entry.
4. **Task not complete and db entry found** - This would mean that the task is completed and todo was created. Now we have to check the status of the Todo to see if this was completed and if completed then we have to mark Task as completed as well, along with this delete the db entry as well.

	#### DB Entry
	Since todoist can not store ids of the Task we need to create a mapping of Task and Todos. we can user Script's Properties DB for this purpose. Which is nothing but a key-value pair. Note that its storage is really low, but in our case  entries in this store will be low and whenever the need is done we can just remove the entry from the store.

	### Script Trigger
	I have enabled an hourly trigger to run the script. 


### Limitations
- Only sync if the task or todo is marked completed, doest do update if any other field such as due date, title etc is updated. But overall logic can be extended to support this.
- Only accounts for creation of Task means if the task is created then it will create a todo opposite is not true, does not create task if the todo is created. My idea was not to create a mirror for this.