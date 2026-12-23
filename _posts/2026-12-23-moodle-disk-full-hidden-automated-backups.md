---
layout: post
title: "Moodle disk full? Check for hidden automated backups"
description: "Moodle can hide old automated backups while they keep using disk space. How to find them, delete them and stop it happening again."
date: 2026-12-23
categories: moodle
tags: [moodle, backups, disk-space, sql, cpanel]
---

A Moodle server ran out of disk space. The database said there were gigabytes of course backups, but when I opened the **Restore** page in Moodle, no files were listed.

The backups were real. Moodle was hiding them.

This was on an older Moodle 3.x site running on cPanel. Menu names may differ slightly in other versions.

## The short answer

Moodle hides the **Automated backups** section on the Restore page when automated backups are turned off. The old backup files stay on the server and keep using space.

To see them again:

1. Go to **Site administration > Courses > Backups > Automated backup setup**.
2. Set **Active** to **Manual** and save.
3. Open the course's **Restore** page. The **Automated backups** section is now there.
4. Click **Manage backup files**, delete what you don't need and save.

Setting it to **Manual** shows the section without starting scheduled backups.

## How to find the backups

These queries only read data. Change `mdl_` if your table prefix is different.

### How much space do automated backups use?

```sql
SELECT COUNT(*) AS backups,
       ROUND(SUM(filesize)/1024/1024, 2) AS total_mb
FROM mdl_files
WHERE component = 'backup'
  AND filearea = 'automated'
  AND filesize > 0;
```

### Which courses have backups, and where can I delete them?

Replace `https://moodle.example.com` with your own site address.

```sql
SELECT
  c.fullname AS course_name,
  f.filename AS backup_file,
  f.filearea AS backup_type,
  ROUND(f.filesize/1024/1024, 2) AS size_mb,
  CONCAT('https://moodle.example.com/backup/restorefile.php?contextid=', cx.id) AS restore_page
FROM mdl_files f
JOIN mdl_context cx ON cx.id = f.contextid AND cx.contextlevel = 50
JOIN mdl_course c ON c.id = cx.instanceid
WHERE f.component = 'backup'
  AND f.filesize > 0
ORDER BY f.filesize DESC;
```

If `backup_type` is `automated` and the page shows no files, you have the same problem I had. In my case, the largest single backup was over 1.5 GB.

## Deleting a backup doesn't free the space straight away

Moodle moves deleted files to a folder called `trashdir` inside `moodledata`. Cron empties it later. If you need the space now, you can empty it yourself.

Go to the folder and check where you are:

```bash
cd /path/to/moodledata/trashdir && pwd
```

Continue only if the output ends in `/trashdir`:

```bash
find . -mindepth 1 -delete
```

Then check the result:

```bash
df -h ~
```

This is permanent. Never delete files by hand from `moodledata/filedir`, because that is where Moodle keeps the real course files.

## When the disk is too full to delete anything

cPanel File Manager gave me a "No space left on device" error when I tried to delete files. It moves files to its own trash first, and that needs some free space.

There are two ways around it:

- Delete from the terminal, which skips the trash.
- In File Manager, tick **Skip the trash and permanently delete the files**.

## Before you delete

- Check that the automated backups aren't the only copy of a course you need.
- Keep at least one recent backup somewhere other than the same server.

## Stop it happening again

- If you don't need scheduled backups, leave **Active** on **Manual**. That's what I did. Cron won't create new backups, and the **Automated backups** section stays visible, so old files can't hide again.
- If you do need scheduled backups, set a low **Maximum number of backups kept**.
- Make sure Moodle's cron is running, because it empties `trashdir`.

## What I learned

Turning off a feature doesn't remove the files it created. When Moodle's pages and the disk usage don't agree, check the `mdl_files` table.
