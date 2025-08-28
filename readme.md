# 'Cockers' Calander App for Team Sync
## Project Foundation
### Project Goal
- Get familiar with react native by using it to develop a web app that can be used to sync all calanders in one place. End goal will be creating "team" calander that finds opennings in team schedules for meetings.

### Tech Stack
- **Frontend (Expo React Native + Web)**: Handles UI/UX and initial OAuth login. Using typescript.
- **Backend (Python for API handling)**: Manages authentication, token storage, sync logic.
- **Calendar APIs**: Google, Outlook (Microsoft Graph), and Apple (CalDAV/iCloud).
- Package Manager: expo

*running `expo start --web` when testing*
*this is web focused but using native to get used to for our planned mobile development*


### Planned API Implementations (in this order)
1. Google calander
2. Outlook calander
3. Apple/iCloud calander
*using python to better handle APIs (mostly apple's API)*

## Calander APIs
### Nylas Calander API
- [Nylas API Docs](https://developer.nylas.com/docs/v3/calendar/)
- easier than working which each api on their own

### Reference Video
- [Calendar Scheduling Platform using Next.js, Nylas, Auth.js](https://youtu.be/3CMgznBdl-M?si=VrjIIeW4P4wKlvGC)
- This is react rather than react native, could complete tutorial, then redo my own version in react native. Uses typescript though.
- Video starts at 5 min (next.js npm setup)


