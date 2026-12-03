---
name: review
description: Go through the Automate It review queue with the user. Shows each task waiting for review, then approves, rejects with feedback, schedules or skips it on the user's decision. Use when the user asks what is waiting for review, or asks to review, approve, reject or schedule posts.
---

# Work the review queue

The user is the reviewer. You show them what is waiting and carry out their decisions. Read the `guide` skill first if you have not used Automate It in this conversation.

## Steps

1. **Size the queue.** Call `list_tasks` with `status: "review"` for the workspace. Tell the user how many tasks are waiting and list their titles and platforms. If the queue is empty, say so and stop.

2. **Show one task at a time.** Call `get_task` and show:
   - every content item in full, labeled with its platform and, for a thread, its order
   - the media attached to each item
   - the publish timing (`publishMode` and `publishAt`)
   - reviewer comments already on the task
   - the task's `reviewUrl`, where the user can see the post and its media rendered

   Show the text exactly as written. Do not summarize or tidy a post the user is about to approve.

3. **Point out problems you can see.** Examples: a body over the platform's limit (`get_platform_limit` measures a draft), a `#tag` in a Threads post, a link that does not match the task's instructions, a claim the task's instructions do not support. Say what you found and leave the decision to the user.

4. **Ask for the decision** on that task: approve, reject with a note, schedule, or skip.

5. **Carry it out.**
   - **Approve:** `approve_task`.
   - **Reject:** `reject_task` with the user's feedback as the `comment`, in their words. The task returns to `todo` for whoever wrote it.
   - **Schedule:** `schedule_task` with `publishAt` as an ISO 8601 time, or `"auto"` for the next open slot in the workspace's posting schedule. Scheduling a task that is in review does not approve it. If the user wants the task to go out at that time, approve it as well and say that you did both.
   - **Publish now:** `publish_task`, only for an approved task and only when the user asks to publish it now.
   - **Skip:** leave the task untouched and move to the next one.

6. **Finish with a tally.** List what was approved, rejected, scheduled (with times) and skipped.

## Rules

- Act on a task only after the user has decided about that task. Your own view of a post is not an approval.
- A blanket instruction such as "approve all the X posts" is allowed. First list the titles it covers and confirm.
- To schedule many tasks, make one `schedule_task` call with `tasks`. The reply has one row per task. Report any row with `ok: false` and its error.
- **TikTok:** a task that publishes to TikTok will not approve without the Post to TikTok settings. Ask the user for the visibility level and each interaction setting, then pass their answers in `tiktok`. Never choose a visibility level yourself.
- **Undoing an approval:** `unapprove_task` returns an approved task to review with its content unchanged. It works only until the task publishes. If you approved something the user did not mean to approve, undo it right away and tell them.
- `reject_task` sends the work back to be redone. `unapprove_task` keeps the draft as written and asks for the decision again. Use the one the user means.
