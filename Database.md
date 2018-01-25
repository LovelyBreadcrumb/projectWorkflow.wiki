## Database structure
### Projects table
```
CREATE TABLE "projects" (
	`PROJECT_ID`	INTEGER PRIMARY KEY AUTOINCREMENT,
	`PROJECT_TYPE`	TEXT,
	`PROJECT_NAME`	TEXT,
	`PROJECT_BODY`	TEXT
)
```
The *PROJECT_ID* is a unique identifier used to link data from other tables with a particular project. *PROJECT_TYPE* distinguishes between print & other deliverables to allow for the appropriate statuses to be available in the progress reports.  *PROJECT_NAME* is displayed on the index page and is intended to be a brief (define character limit - @PangolinPaw) title for the project. *PROJECT_BODY* contains the main body of the project (usually it's description or a populated brief) in Markdown. This content is converted to HTML using [showdown](https://github.com/showdownjs/showdown) before it is displayed on the front end.

### Attachments table
```
CREATE TABLE `attachments` (
	`PROJECT_ID`	INTEGER,
	`ATTACHMENT_NAME`	TEXT,
	`ATTACHMENT_PATH`	TEXT UNIQUE,
	`ATTACHMENT_ADDED_DATE`	TEXT,
	`ATTACHMENT_ADDED_BY`	TEXT
)
```
All files attached to a project (whether during creation or subsequently) are stored in a directory named after that project's ID. Each attachment has a user-friendly *ATTACHMENT_NAME* and a `<a href=[] download></a>`-type link to the *ATTACHMENT_PAH* can be used to download a copy. *ATTACHMENT_ADDED_DATE* and *ATTACHMENT_ADDED_BY* should be set automatically as an attachment is uploaded.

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
CREATE TABLE `tags` (
	`PROJECT_ID`	INTEGER,
	`TAG_TEXT`	TEXT
)
```
All tags currently assigned to a project are recorded in the tags table. A single project may have multiple tags and a single tag may be assigned to multiple projects.

### Status table
```
CREATE TABLE `status` (
	`PROJECT_ID`	INTEGER,
	`STATUS_TEXT`	INTEGER,
	`STATUS_DATE`	INTEGER
)
```
The statuses assigned to each project are recorded in the status table. While a single project can have multiple statuses assigned in this table, only the one with the most recent *STATUS_DATE* is considered it's current status. All others are recorded for reporting & auditing purposes (a status in this table is never deleted or updated). *STATUS_TEXT* corresponds with one of the *STATUS* or *PRINT_STATUS* values in the flags table.

### User table
```
CREATE TABLE `users` (
	`USER_USERNAME`	TEXT UNIQUE,
	`USER_NAME`	TEXT,
	`USER_DEPARTMENT`	TEXT,
	`USER_LEVEL`	INTEGER
)
```
Details of all team members are recorded in the user table. An individual's *USER_USERNAME* matches that used to access their computer and access permissions are controlled via the value of USER_LEVEL*. *USER_NAME* is the name by which they are identified on the front end and can be used alongside the *USER_DEPARTMENT* for assigning projects.

### Assigned table
```
CREATE TABLE `assigned` (
	`PROJECT_ID`	INTEGER,
	`USER_USERNAME`	TEXT
)
```
All designers assigned to work on a particular project are recorded in the assigned table. A single project may have multiple designers assigned and a single designer may be assigned to multiple projects.