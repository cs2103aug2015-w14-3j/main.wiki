## Quick Start
1. Install JDK 8u60 or later: You can get the latest Java [here][java_dl].
2. Download TaskBuddy: You can get the latest release [here][release_dl]. (Not ready yet)
3. Launch TaskBuddy: Simply double click on TaskBuddy.jar file to start TaskBuddy.
4. TaskBuddy is ready! Try out these commands:
	5. `add <task name>` - Add your first task e.g. `add build flux capacitor`.
	6. `list` - List out all the tasks you have added.

Learn more features and commands at Features details below. 

## Feature Details
Different actions will be triggered via different commands from the users.

The following table shows the different signs that will be used when explaining the various system input and output notations used below.

Sign|Description
---|---
`<`|Denotes user input
`>`|Denotes system output
`o 	<<`|Denotes a system output that is copied to the user input for editing

### Adding task
Task can be added by using `add <task name>`.

```
< add meeting with boss at 10pm
> Added : meeting with boss at 10pm
```

### Deleting task
Task can be deleted by specifying the task name using `delete <task name>`.

```
< delete complete PC1222 assignment
> Removed : complete PC1222 assignment
```

If more than one tasks match the task you specified, a list will be displayed with index.

```
< delete CS2010
> [3] Tasks on 'CS2010'. Which do you wish to delete?
>   1. CS2010 Project with Zander
>   2. CS2010 Assignment 2
>   3. Watch CS2010 webcast after dinner
< delete 3
> Removed : Watch CS2010 webcast after dinner
```

### Updating Existing Task
Task can be updated or modified by specifying the task name using `update <task name>`.

```
< update buy cookies from bakery
> Type in a new title:
o 	<<   buy cookies from Donald
> Updated: buy cookies from bakery 
>      To: buy cookies from Donald
```

User will be prompt to enter the new task name. The existing task name will be copied to user input for easier editing.

If more than one tasks match the task you specified, a list will be displayed with index.

```
< update buy cookies
> [3] Tasks on 'buy cookies'. Which do you wish to update?
>   1. Buy cookies for Tracy
>   2. buy cookies from bakery
>   3. buy cookies before Cookie Monster eats them
< update 2
o     << buy cookies from bakery
> Updated: buy cookies from bakery
>      To: buy cookies from Donald
```

### Mark Tasks
Task can be marked as done by specifying the task name using mark <task name>.

```
< mark buy cookies from bakery
> Marked “buy cookies from bakery” as done
```

If more than one tasks match the task you specified, a list will be displayed with index.

```
< mark buy cookies
> [3] Tasks on 'buy cookies'. Which do you wish to mark for completion?
>   1. Buy cookies for Tracy
>   2. buy cookies from bakery
>   3. buy cookies before Cookie Monster eats them
< mark 2
> Marked “buy cookies from bakery” as done
```

### Search Task
Task can be searched using `search <task name>`. Search results will be returned as a list.

```
< search cake
> [4] Tasks on 'cake'.
>   1. Learn how to make a cake
>   2. Gather ingredients for making cake
>   3. Bring the cake to Michelle's party
>   4. Buy a cake knife
```

After the list is displayed, further operations can be performed by specifying the number.

```
< search cake
> [4] Tasks on 'cake'.
>   1. Learn how to make a cake
>   2. Gather ingredients for making cake
>   3. Bring the cake to Michelle's party
>   4. Buy a cake knife
< delete 3
> Removed : Bring the cake to Michelle's party
< update 1
o     >> Learn how to make a cheese cake
> Updated: Learn how to make a cake
>      To: Learn how to make a cheese cake
```

### Undo
Revert the action of the most recently used command (`add`, `delete` or `update`) using `undo`.

```
< add meeting with boss at 10pm
> Added : meeting with boss at 10pm
< list
> [2] Task in the list.
>   1. CS2010 Assignment 2
>   2. meeting with boss at 10pm
< undo
> “add meeting with boss at 10pm” reverted
< list
> [1] Task in the list.
>   1. CS2010 Assignment 2
```

### List All Task
All tasks can be listed out using `list`. 

```
< list
> [10] Tasks in the list.
>   1. meeting with boss at 10pm
>   2. CS2010 Project with Zander
>   3. CS2010 Assignment 2
>   4. buy cookies from Donald
>   5. Buy cookies for Tracy
>   6. buy cookies from bakery
>   7. buy cookies before Cookie Monster eats them
>   8. Learn how to make a cheese cake
>   9. Gather ingredients for making cake
>  10. Bring the cake to Michelle's party
```

After the list is displayed, further operations can be performed by specifying the number.

### Get help with commands
Help and manual can be brought up using `help`

```
< help
> ------ [ List of commands ] --------
> Add a task    : add <task name> 
> Delete a task : delete <task name>
> Update task   : update <task name>
> Search task   : search <task name>
> List tasks    : list
> Mark tasks    : mark <task name>
> Undo	        : undo
```

[java_dl]: https://www.java.com/download "Java download"
[release_dl]: https://github.com/cs2103aug2015-w14-3j/TaskBuddy/release "Github Release"