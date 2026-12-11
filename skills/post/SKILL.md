---
name: post
description: Draft a social post and send it to the Automate It review queue. Use when the user asks to post, share, announce or schedule something on their social accounts, or to turn the current conversation, a document or a link into a post.
---

# Post to the review queue

Write the post yourself and submit it as an Automate It task that waits for the user's review. Read the `guide` skill first if you have not used Automate It in this conversation.

## Steps

1. **Find the source.** The source is whatever the user pointed at: their own words, a document, a link, or this conversation ("post about what we just built"). Read all of it before writing. If there is no source and no topic, ask what the post is about.

2. **Pick the workspace and platforms.** Call `list_workspaces`, then `list_integrations` for the workspace. Use the platforms the user named. If they named none, list the connected platforms and ask which to post to. Do not post to every connected platform by default.

3. **Read the house style.** Apply the workspace `memory` entries from `list_workspaces`. Call `list_skills`, then `get_skill` for each default skill and each skill that matches the topic. Where a workspace skill and your own habits disagree, the skill wins.

4. **Write one item per platform.** Each platform gets its own version, written for that platform, in place of one text pasted everywhere.
   - Check the length with `get_platform_limit` before submitting.
   - A thread on X is several items with `sortOrder` 0, 1, 2.
   - Threads has no hashtags. Set one `topicTag` on the first post and keep `#tags` out of the body.
   - YouTube needs a title and one video. TikTok needs one video.
   - Keep every fact, number, name and link exactly as the source gives it. If the source does not say something, leave it out.

5. **Attach media if the user supplied any.** Follow the upload steps in the `guide` skill. Do not add media the user did not provide or ask for.

6. **Submit.** Call `create_task` with a short `title`, the `platforms`, the `skillIds` you wrote against, and the finished posts in `content`. The task lands in review. Set `publishMode` or `publishAt` only if the user asked for specific timing.

   If the user asked to see a draft before anything is submitted, show the draft and wait for their answer.

7. **Report.** Show the user each post as submitted and give the task's `url`, which opens it in the review queue. Say that the task is waiting for review. Stop there: approving and publishing are separate requests.

## If the user asks for changes

Edit the content in place with `update_content_item` and tell the user what changed. Do not create a second task for the same post.
