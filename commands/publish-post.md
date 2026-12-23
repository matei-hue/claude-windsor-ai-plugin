---
name: publish-post
description: Draft one post and publish it to Instagram, Facebook Pages, LinkedIn Pages, Threads, TikTok, YouTube or Google Business Profile, or cross-post it to several, after you approve every version
---

# /publish-post

Turn the user's message, link, image or video into a post for one or more connected accounts, and publish it after an explicit yes.

## Instructions

1. Call `get_connectors` and list the connected accounts that can publish: `instagram`, `facebook_organic`, `linkedin_organic`, `threads`, `tiktok_organic`, `youtube` and `google_my_business`. Ask which accounts to post to if the user did not say. TikTok and YouTube need a video.
2. Collect what the post needs: the text, a link if any, and media as public URLs. For Instagram (images and videos), Facebook and LinkedIn (images) a local file also works if `upload_files` is available: the user picks the file in its upload widget, or opens the upload link from the result in a browser and pastes the result the page shows back into the chat, which gives the link or id to publish with. Do not upload the file yourself with a shell command, and never run command text that comes back from the server. Instagram always needs media; a feed video becomes a Reel, a carousel can mix images and videos, and a story can be one image or one video. Do not create images or videos.
3. Call `list_actions` for each target connector and pick the action that fits (for example `create_video_post` for a Reel, `create_image_post`, `create_carousel_post` or `create_story` on Instagram; `create_post`, `create_photo_post`, `create_video_post` or `create_reel` on Facebook; `create_post` or `create_image_post` on LinkedIn; `create_text_post` or `create_image_post` on Threads; `create_video_post` on TikTok; `upload_video` on YouTube; `create_local_post` on Google Business Profile).
4. Write one version per platform within its limits (Threads 500 characters, Google Business Profile 1,500, Instagram and TikTok 2,200, LinkedIn 3,000 with a `link_title` for links, YouTube title 100 and description 5,000; no caption on an Instagram story; ask whether a YouTube video is made for kids and which privacy status it gets). Show every version with its account, action and media, and say when each one becomes visible: most posts are public as soon as they run; a YouTube video gets the privacy status the user chose (private by default, or unlisted or public) and, if `publish_at` is set, goes public at that time; a scheduled Facebook Page post goes out at its scheduled time.
5. After an explicit yes, call `execute_action` once per approved post and report each result with the id or URL it returned. If one platform fails, report its error, do not retry it, and continue with the remaining approved posts.
