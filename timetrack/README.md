<div align="center">

# ⏱️ TimeTrack

### Know where the team's hours go

![In use](https://img.shields.io/badge/status-in%20real%20use-16a34a?style=for-the-badge)
![Source](https://img.shields.io/badge/source-private-64748b?style=for-the-badge)

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-F38020?style=flat-square&logo=cloudflare&logoColor=white)

<img src="screenshots/time-tracker.png" alt="Time tracker screen" width="90%">

</div>

---

## 💡 Why it exists
A team needs to know **who is working on what** and **how many hours each project takes**. TimeTrack records that with a simple timer and turns it into reports. Real people use it.

## ⚙️ How it works

```mermaid
flowchart LR
    A[Pick a project] --> B[Describe the task] --> C[Start the timer] --> D[Stop] --> E[Dashboard and reports]
```

## ✨ Highlights

| | |
|---|---|
| ⏯️ **Simple timer** | Start, pause, resume and stop, with a task description required |
| 🟢 **Live team status** | See who is online and who is working, paused or not working |
| 🛟 **Recovery** | If a tab closes, the timer can be resumed or stopped on the next visit |
| 🌙 **Auto-stop** | A forgotten timer stops after 8 hours |
| 📊 **Reports** | Charts, search and date filters |
| 📤 **Export** | Excel, CSV and print, matching the filters on screen |
| 🔔 **Notifications** | Admins can send messages inside the app |

## 👥 Four roles

- 👑 **Super Admin:** the one owner account. It can do everything, including promoting and demoting admins.
- 🛡️ **Admin:** manages projects and users, and sees team reports.
- 🙋 **Employee:** tracks their own time and sees their own reports.
- 👁️ **Viewer (visitor):** sees team dashboards and reports, read-only.

| | Viewer | Employee | Admin | Super Admin |
|---|:---:|:---:|:---:|:---:|
| Track own time | ❌ | ✅ | ✅ | ✅ |
| See team-wide reports | ✅ | ❌ | ✅ | ✅ |
| Export reports | ✅ | ✅ own | ✅ | ✅ |
| Manage projects and users | ❌ | ❌ | ✅ | ✅ |
| Promote or demote admins | ❌ | ❌ | ❌ | ✅ |

## 📸 Screenshots

### Viewer dashboard
<img src="screenshots/viewer-dashboard.png" alt="Viewer dashboard" width="90%">

### Report filters
<img src="screenshots/reports-filters.png" alt="Report filters" width="90%">

### Login
<img src="screenshots/login.png" alt="Login screen" width="90%">

---

## 🔎 Questions you might have

**Who is it for?**
A team or company that wants to record hours per project.

**Can I use it on a phone?**
Yes, the layout works on phones and larger screens.

**Can anyone sign up?**
No. An administrator creates every account.

**Can people see each other's data?**
Employees see their own. Viewers and admins can see team reports.

**What if someone forgets to stop the timer?**
It stops automatically after 8 hours.

**Can one installation serve several companies?**
Not yet. It's one company per installation.

---

## 🎬 A day with TimeTrack
*An example*

> ☀️ **Morning:** you pick a project, write your task and press **Start**.
>
> ☕ **Break:** press **Pause**. Your status shows as paused.
>
> 💻 **Back to work:** press **Resume**.
>
> 🌙 **Done:** press **Stop**. The session is saved and ready for reports.
>
> 😴 **Forgot to stop?** TimeTrack closes the timer after 8 hours.

---

<div align="center">

## ⏳ Every hour has a story

**Want to know more about TimeTrack?**

[![Email me](https://img.shields.io/badge/Email_me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:zafarikomail@gmail.com)

[⬅️ Back to all projects](../README.md)

</div>
