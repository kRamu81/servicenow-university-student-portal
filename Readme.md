# University Student Portal & Academic Services Dashboard

A ServiceNow Service Portal for a university, built so students see their requests, deadlines and services in one place instead of a pile of forms.

<img width="1366" height="605" alt="page 1" src="https://github.com/user-attachments/assets/ca29191b-95ba-4902-9d54-ec253f1dc490" />


## Features

- **Student dashboard:** welcome header with a service search bar, open tickets, completed requests and frequently used services.
- **Plain-language request tracking:** REQ and RITM records are shown as Submitted, In progress, Waiting and Completed, with "updated 2 hours ago" timestamps. Each row is fully clickable.
- **My Requests page:** summary cards (Total, Open / In Progress, Completed) and a searchable request history table.
- **Announcements & Deadlines:** a custom table drives a widget that shows upcoming deadlines first. Items turn amber when they are due within 3 days, and expired items disappear automatically.
- **Academic service catalog:** catalog items for academic documents, course registration and campus services.
- **Knowledge Base and Help & Support** pages.
- **Responsive sidebar navigation** with Home, Raise a Request, My Requests, Knowledge Base, Help & Support, My Profile and Log out.
- **Accessibility:** darker text colours for contrast, visible keyboard focus and labelled form controls.

## Screenshots

| Home dashboard | My Requests |
|---|---|
| <img width="1366" height="605" alt="page 1" src="https://github.com/user-attachments/assets/96b2fab9-ca21-4d3b-902b-60b9985d07df" />
 | <img width="1366" height="609" alt="page 2" src="https://github.com/user-attachments/assets/c2848e41-638f-4ddd-9e9a-72d5d00ece64" />
 |

| Service catalog | Student profile |
|---|---|
| ![Catalog](screenshots/catalog.png) | ![Profile](screenshots/profile.png) |

## What's included

| Widget | Purpose |
|---|---|
| `student-sidebar` | Shared sidebar navigation and logout |
| `welcome-search` | Welcome header with a service search bar |
| `my-open-tickets` | The student's latest open requested items (RITM) |
| `completed-requests` | The student's latest closed requested items |
| `announcements-deadlines` | Deadlines and campus notices from `u_student_announcement` |
| `my-requests-page` | Full request history with summary cards and search |

**Custom table:** `u_student_announcement` (title, message, type, deadline date, link, publish start and end, active).

## Installation

1. Download `update-set/university-student-portal.xml`.
2. In your ServiceNow instance, go to **System Update Sets → Retrieved Update Sets**.
3. Click **Import Update Set from XML** and upload the file.
4. Open the update set, click **Preview Update Set**, resolve any conflicts, then **Commit Update Set**.
5. Open the portal at `/campus?id=university_home` (or your portal's URL suffix).

## Configuration

- **Search page:** the search bar sends students to `?id=search&q=<text>`. Change the page ID in the `welcome-search` client script if your portal uses a different search page.
- **State values:** the widgets map `sc_req_item` states as follows. Check them on your instance (right-click State, then **Show Choice List**).

  | Value | Label |
  |---|---|
  | -5 | Waiting |
  | 1 | Submitted |
  | 2 | In progress |
  | 3 | Completed |
  | 4 | Not completed |
  | 7 | Cancelled / skipped |

- **Request state:** My Requests reads `request_state` on `sc_request` (`closed_complete`, `closed_incomplete`, `closed_cancelled`).
- **Announcements:** add records to the `u_student_announcement` table. Set **Deadline date** for deadlines, **Link** to make a row clickable, and **Publish end** to hide an item automatically.
- **Logout:** the sidebar links to `/logout.do`. If you use SSO, the redirect is controlled by your SSO settings.

## Known limitations

- Each request currently shows only its first requested item.
- Descriptions come from catalog item data. If a short description has a typo or a stray "Catalog Service Catalog", fix it on the catalog item itself.
- Widgets refresh on page load, not live.

## Roadmap

- [ ] Frequently used services: whole-card links and unique icons
- [ ] Support for multiple items per request
- [ ] Shared `timeAgo` helper as a Script Include or Angular provider

## Built with

ServiceNow Service Portal, AngularJS, Glide server scripts, HTML and CSS.

## Compatibility

Built and tested on a ServiceNow Personal Developer Instance. Test the update set on a sub-production instance before importing it anywhere else.

## Also on OnlyFlows

This package is also listed on [OnlyFlows](https://onlyflows.tech).

## Author

**Kanam Ramu**, Junior ServiceNow Developer
[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE)

## License

Released under the [MIT License](LICENSE).
