# Where do the URLs lead us?
## /
Index Page
### Action
src\webui\src\actions\home\index.cr
`Home::Index < BrowserAction`
if logged in redirects to /me
else shows `Home::IndexPage < AuthLayout`

### Page
From here you can log in or proceed as guest.
Login directs you to `SignIns::Create < BrowserAction`
src\webui\src\actions\sign_ins\create.cr
Proceeding as guest results in being redirected to /me

## /me
Create Task
### Action
src\webui\src\actions\me\show.cr
`Me::Show < BrowserAction`

### Page
Renders page with form which will be save by action src\webui\src\actions\me\task_check_show.cr `Me::TaskCheckPage < BrowserAction` and the one is redirected to src\webui\src\actions\me\update_show.cr `Me::UpdateShow < BrowserAction` which refreshes every 10s through src\webui\src\js\me.js


![where_do_pages_lead_to_0-1-1](https://github.com/WyvernIXTL/webtrans/assets/100924950/233c2dab-2bce-466c-8871-69dc5587a058)


