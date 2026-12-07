# Information architecture

Navigation pattern: **List that drills down**, because users move from the home screen to their shared book, chapters, thoughts and discussion.

| # | Screen | Content and actions on it |
|---|---|---|
| 01 | Loading / Splash Screen | SPOILER logo; brief loading state while the app opens. |
| 02 | Welcome / Sign In | App introduction; sign in or create an account. |
| 03 | Home Page | Active shared book, both readers' progress and reading status; create or open a reading space. |
| 04 | Create Reading Space | Create a space for two readers and select the book. |
| 05 | Invite Partner | Send an invitation and show whether the second reader has joined. |
| 06 | Book Overview | Book details, chapter list and both readers' progress. |
| 07 | Chapter & My Thoughts | Selected chapter, personal notes and quotes; view reveal status. |
| 08 | Add / Edit Thought | Write, edit or save a private thought, quote or theory for the chapter. |
| 09 | Mutual Reveal | Show both readiness statuses; keep thoughts hidden until both readers confirm, then reveal them together. |
| 10 | Discussion | View and discuss both readers' revealed thoughts for the selected chapter. |

## User Flow

![SPOILER User Flow](img/user-flow.png)

States designed: loading (Loading / Splash Screen) · empty (Home Page, Chapter & My Thoughts) · error (Sign In, Invite Partner, Add / Edit Thought) · success (Create Reading Space, Invite Partner, Add / Edit Thought, Mutual Reveal).

Wireframes (Figma page 03 Wireframes): img/wireframes.png
