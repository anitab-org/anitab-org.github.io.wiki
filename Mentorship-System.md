## Origin

Mentorship System was founded by Isabel Costa as an original project for Systers Open Source for a project submitted to [Google Summer of Code 2018](https://summerofcode.withgoogle.com/archive/2018/projects/6592097335377920/).

## Project Summary

Mentorship System is an application that matches women in tech to mentor each other, on career development, through 1:1 relations during a certain period of time. There is a backend written with Python and an Android application of this system written in Kotlin.

## Status

- Build the Android application or download the latest release [apk](https://github.com/anitab-org/mentorship-android/raw/apk/app-debug.apk) file.

- Backend API is available at https://mentorship-backend-temp.herokuapp.com/

## Repo Links
- [Mentorship Backend](https://github.com/anitab-org/mentorship-backend)
- [Mentorship Android](https://github.com/anitab-org/mentorship-android)

## Project ideas

The idea for this GSoC edition is to release the MVP of this app to the community. So we won't need to add big new features unless it is critical for the app's usage.

### Backend + Frontend (full features)

| Idea      | Description | 
| --------- | --------------------- | 
| Approve sign-ups | Limit users that can actually access the app, allow admins to select who registers, to eventually limit the users for a BETA release | 
| Deactivate accounts | Ability for a user to shut down an account, removing any sensitive data, while still keeping data integrity. This is very important if a user wishes to be removed from the app. |
| Report violations | Report Member violations of Code of Conduct | 
| Third-party apps authentication (OAuth) | Authenticate using Slack, Facebook, Twitter, Google+, etc |
| Notifications | Define settings configuration for types and frequency of notifications the user receives / Different types of notifications: Push Notifications; Email and in-app notifications screen; |
| Meetings scheduling | Create Meetings between members or two users in a relation. Possibly integration with Google Calendar |
| Shared resources | A mentor can share resources such as links to websites, pdfs, google docs. There can be a screen dedicated to these items |
| Gamification feedback | When a mentor or mentee reach an achievement together, being an item from a checklist, they can receive feedback in the form of points, or just congratulation messages |
| Mentorship Agreements from One Mentor to Many Mentees | A mentor can mentor many mentee’s on one topic, at the same time… Group Mentoring (to be discussed: the initial idea is for the mentor to focus on one mentee only instead of sharing attention with many mentees) |
| Mentor and Mentee recommendation | Users can be recommended to each other according to their interests, skills, availability to mentor and be mentored |
| Option to share more of less details depending on members | A user can share certain details of the profile only with current/past mentors/mentees, such as contact email?! |
| Differentiate mentor’s feedback on tasks | Have a special mark from mentor, like a reaction or seal of approval |

### Backend Only

| Idea      | Description | Difficulty | 
| --------- | ----------- | --------- |
| Show if user is currently on a relation | Show on /users API if a user is currently unavailable due to being in a current relation (instead of just showing the availability) | Easy | 
| Typehints | Add typehints to all of the functions including defining specific classes of types when necessary | Easy |
| Define tuple type response | Refactor functions status and message response, to avoid handling these using index on tuple and improve readability | Easy |
| --- | --- | --- |


### Frontend Only

| Idea      | Description | Difficulty | 
| --------- | --------------------- | --------- |
| Implement redesign of the app | Implement redesign of the app to have a consistent design across screens and follow AnitaB.org branding styles | |
| Tutorial | A tutorial screen, explaining what a user can do in the app, in its first login in the app would be helpful | Hard |
| Search filter | Search filter by skills, interests, name | Hard |
| Accessibility audit | Audit the app for accessibility, report points of improvement, implement improvements, ... | |
| Add more UI tests | Add tests and increase test coverage | |
| Add icons for users’ social media | If the user has a linkedin link, show off the icon with the username and forward the current user to it profile on the browser. | | 
| Audit and Improve UX/UI | | |
| Offline support | | |

## Development Environment

**Android Development Environment**
* Technologies Used: Kotlin 
* Difficulty: Novice to Intermediate

**Web Development Environment**
* Technologies Used: HTML, CSS, Python
* Difficulty: Novice to Intermediate

## Communicate with Us on Zulip!

If you have an idea of how to improve Mentorship System, drop us a message on the [#mentorship-system stream](https://anitab-org.zulipchat.com/#narrow/stream/222534-mentorship-system) to discuss it :)