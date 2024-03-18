# Meeting Minutes
## Meeting Information
**Meeting Date/Time:** March 18, 2024, 6pm  
**Meeting Purpose:** Sprint 4 
**Meeting Location:** virtual 

## Attendees
- Ayman Agamy
- Alvin Avinante
- Cedric Berard 
- Vishal Singh Heer
- Obaid Ali

## Agenda Items
- Sprint 4 due April 4
	- Need security scanning
	- Load testing?
	- Back end testing improvement?
- Final Project Presentation
- Final Project Deliverable
- Original project proposal we had features not yet implemented.
	- repost/share.
	- dedicating post ? one user could dedicate post to an other user.
- Bugs found by Ayman should be on github issues and assigned.
- Final presentation is April 4

## Action Items
- Ayman will implement the Security Scanning.
- Ayman will implement load testing.
- Ayman will implement dedicate.
- Obaid will implement share post.
- List of Bug in discord
- Ayman will work on some bugs (10, 11, 12)
- Obaid will work on some bugs (3, 4)
- Cedric will work on some bugs (1, 2, 5, 6)
- Vishal will work on some bugs (7, 8, 9)
- Alvin will work on some bugs (13, 14, 15)
- Bug fixes should be merged to main by next meeting.

## Next Meeting
- March 25 6pm

## List of Bugs
- 1 - When viewing a user account without being signed in, followers and following just becomes 0.
- 2 - Posting just returns Connection Refused instead of no valid session when the user tries to post something after their session has become invalid (should direct to login).
- 3 - Sometimes, if the user clicks on the username on a post (while inside the profile page), the app is fooled into thinking that it is going to another user profile page instead of the current user and so it show follow/unfollow instead of the edit/heart button
- 4 - The profile page enters an endless loading screen instead of directing to log in if there is no valid session
- 5 - Sometimes uploading pictures/videos (in registration, edit profile, or posting) returns an error even though  the picture is uploaded, this usually happens with large picture files or weird file formats like CR2 or a RAW to png
- 6 - user list does not redirect to login upon finding an invalid session (failing to fetch the current user that is) yet it does when you refresh the page somehow
- 7 - The media in the post object seems to control its size with no maximum limit, example I post a really tall picture in a post so the post takes up the entire feed to show the whole picture
- 8 - Sometimes home page does not redirect to login if it failed to fetch the current user in the user context (let’s say you are in the profile, cookie session got deleted, then you click on the logo to go home)
- 9 - Post release and creation time does not account for time zones properly, example if I posted from a place where the time is after Winnipeg by 8 hours, the app will the think the post is in the future and would not show the post even if the user posted it for now.
- 10 - Deleting a post with media does not actually delete the post media right now.
- 11 - Bio has no size limit when registering or editing the profile
- 12 - Name and username size limit is too big and breaks UI element like user-list-items in the search page, profile page name and username holder, post username especially in smaller screen sizes or if you just make your browser window take half of the screen (either make the limit smaller or account for bigger sizes)
- 13 - When editing a profile, registering, or making a new post, uploading media fails if you do this: upload a picture, remove it, then try to upload the same picture again (this is a front end problem not back end)
- 14 - For registration password validation happens only on the front end not the back end (i.e. an api request from terminal, or tests can break db)
- 15 - Clicking out of the options menu that appears when you click on the profile pic in the navigation bar sometimes does not work if the elements in the page are not taking the entirety of the page. Example, you open a page with one post at the top, you click on the bottom of the page to close the options menu, it does not close.