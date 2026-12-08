# Make the morning brief run itself

The `morning-brief` skill works when you ask for it. This makes it run every weekday morning without you.

## Before you start

The brief reads your Google Calendar and Gmail through Claude's connectors. In the desktop app's Code tab, click + next
to the prompt box, then Connectors, and switch on both. Run `/morning-brief` once by hand and check the file it writes in
`notes/output/briefs/` before you schedule it.

## Option 1: the Claude desktop app (recommended)

Runs on your computer, in this folder, so it reads your context files, your memory and your notes.

1. In a Code tab session in this folder, type: `Run my morning brief every weekday at 7am.`
2. Click Scheduled in the sidebar and open the task it made. Check the folder and the time.
3. Click Run now once. When it asks for permission, choose always allow for each one, so the 7am run never stalls
   waiting for you.
4. Settings, then Desktop app (or This computer, System), turn on Keep computer awake.

If plain English does not make the task, click Scheduled, New task, and fill it in: prompt `Run the morning-brief
skill.`, Advanced settings, Only on this computer, this folder, Weekdays at 7:00.

The limits: it only runs while the app is open and the computer is awake, and closing the lid puts it to sleep. If the
computer slept through 7:00, it runs once when it wakes, and the brief says it is a catch-up.

## Option 2: in the cloud

Runs with the laptop shut. It works from a fresh copy of a GitHub repository each time, so push this folder to a
private GitHub repo first.

1. Click Scheduled, New task, and choose cloud, or ask for it in a cloud session.
2. Point it at the repo, prompt `Run the morning-brief skill`, weekdays at 7:00, and turn on the Gmail and Google
   Calendar connectors for the task.

The brief lands on a branch in that repo, not on your laptop, and anything the folder learned since your last push is
not in it.
