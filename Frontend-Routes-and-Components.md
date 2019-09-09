### Root Components
`Root`
* `App`
* `WorkspaceHeaderNav`
* `SideNav`
* (main component - based on hash routes)

### Main Component
`/` 
(NOT LOGGED IN)
Redirect to `/samasana`
    * CompanyHomeHeaderNav
    * CompanyHomeMain
`/samasana/signup`
    * SessionForm
`/samasana/login`
    * SessionForm

(LOGGED IN)
Redirect to `/` 
    * WorkspaceHomeMain
        * ProjectList
            * ProjectThumbnail

`/createProject`
    * ProjectForm

`/project/board`
    * ProjectHeaderNva
    * ProjectMain
        * Sections
            * SectionTaskList

`/project/board/viewTask`
    * TaskDetail(overlay modal) 
    * ProjectHeaderNva
    * ProjectMain
        * Sections
            * SectionTaskList

`/myTasks`
    * TodaySection
        * TaskLists
            * TaskItem
    * UpcomingSection
        * TaskLists
            * TaskItem