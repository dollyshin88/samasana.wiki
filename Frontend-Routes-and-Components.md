## Root Components
### `Root`
* `App`
* `WorkspaceHeaderNav`
* `SideNav`
* (main component - based on hash routes)

## Main Component
 
### `/` => Redirect to `/samasana` if not logged in
* CompanyHomeHeaderNav
* CompanyHomeMain
### `/samasana/signup`
* SessionForm
### `/samasana/login`
* SessionForm

 
### `/` => Redirect to `/home` if logged in
* WorkspaceHomeMain
  * ProjectList
     * ProjectThumbnail

### `/createproject`
* ProjectForm

### `/project/board`
* ProjectHeaderNva
* ProjectMain
   * Sections
      * SectionTaskList

### `/project/board/viewtask`
* TaskDetail(overlay modal) 
* ProjectHeaderNav
* ProjectMain
   * Sections
      * SectionTaskList

### `/mytasks`
* TodaySection
    * TaskLists
        * TaskItem
* UpcomingSection
    * TaskLists
        * TaskItem