These options show up, according to your user role.

## User Profile
## Alarms
* Left menu shows already created alarms
* To create a new alarm, press blue **+** button
  * Setup your alarm name and sql command properly
  * If you want to send an email message, insert email addresses into Recipients and use ; as separator
  * If you want to send a specific url with this email, insert this url into Url
  * If you want to send a team message, insert your MS Teams webhook into Microsoft Teams
> Example of sql command (more than 4 workplaces are offline):<br>`select (select count(id) from state_records where id in (select distinct max(id) as id from state_records group by workplace_id) and state_id=3)>4 as result`
## Bookmarks
## Breakdowns
## Checklists
## Downtimes
## Faults
## Layouts
## Operations
## Orders
## Packages
## Parts
## Products
## Reports
## Devices
## States
## Users
## Workplaces
## Workshifts
## Settings