## Database structure
### Projects table
```
CREATE TABLE "projects" (
	`PROJECT_ID`	INTEGER PRIMARY KEY AUTOINCREMENT,
	`PROJECT_NAME`	TEXT,
	`PROJECT_BODY`	TEXT
)
```
The *PROJECT_ID* is a unique identifier used to link data from other tables with a particular project. *PROJECT_NAME* is displayed on the index page and is intended to be a brief (define character limit - @PangolinPaw) title for the project. *PROJECT_BODY* contains the main body of the project (usually it's description or a populated brief) in Markdown. This content is converted to HTML using [showdown](https://github.com/showdownjs/showdown) before it is displayed on the front end.

### Attachments table
```
```
All files attached to a project (whether during creation or subsequently) are stored in a directory named after that project's ID. Details of each attachment are recorded in this table.

### Flags table
```
CREATE TABLE `flags` (
	`FLAG_TYPE`	TEXT,
	`FLAG_TEXT`	TEXT
)
```
"Flag" is the term used to identify any non-user item that can be assigned to a project; e.g, a tag. *FLAG_TYPE* indicates the type of a particular flag; flag types included for v1.0 are:
 - STATUS - a state in which any project can be in; e.g. *New*, *Internal Review* or *Complete*
 - PRINT_STATUS - a state in which only a print-based (e.g. poster) project can be in; e.g. *Artwork* or *Production*
 - TAG - used for classifying projects; e.g. *Cafe briefing*, *Motor* or *Video*

*FLAG_TEXT* is the value of a particular flag such as any of the examples given above and is displayed on the front end when that flag is assigned to a project.

### Tags table
```
```
All tags currently assigned to a project are recorded in the tags table. A single project may have multiple tags and a single tag may be assigned to multiple projects.

### Status table
```
```
The statuses assigned to each project are recorded in the status table. While a single project can have multiple statuses assigned in this table, only the one with the most recent date is considered it's current status. All others are recorded for reporting & auditing purposes.

### Team table
```
```
Details of all team members are recorded in the Team table. Individuals' usernames in here match those used to access their laptops and access permissions are controlled via the settings in this table.

## Assigned table
```
```
All designers assigned to work on a particular project are recorded in the assigned table. A single project may have multiple designers assigned and a single designer may be assigned to multiple projects.