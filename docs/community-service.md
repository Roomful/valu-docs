# Community Service API

The **Community Service** (`Community`) lets your application work with the communities of Valu Social as the signed-in user:

- **Channels** — find the community and the channel you need
- **Posts** — read a channel back to its oldest post, read one post, publish a new one
- **Comments** — show the comments of a post, and add to them

You call it through `@arkeytyp/valu-api`, version 2.19 or later:

```javascript
import { createValuApp } from "@arkeytyp/valu-api";

const valu = await createValuApp();

// valu.data.Community.* resolves the result and throws ValuServiceError on a refusal;
// valu.Community.* resolves the envelope {data} | {error} and never throws.
const { messages } = await valu.data.Community.getPosts({ channelId: '<channelId>' });
```

Reading needs the scope `community:read`. Publishing posts and comments needs `community:write`. List the ones you use in your app's `valu-permissions.json`. At the app's own address they are consent scopes, so the user approves each of them once (a call made from a click opens the approval itself).

> The Valu site your app runs in needs valu-api 2.19 too. An older site refuses the newer calls, and the message says so.

This page shows how the calls work together. Every parameter is listed in [Valu API Functions](/valu-api-functions#community), and you can run the calls in the [Explorer](/explorer/functions).

## Find the Channel

A community has channels, and a channel can have sub-channels:

```javascript
const { communities } = await valu.data.Community.searchMyCommunities({ filter: 'all' });
const { communityId } = communities[0];

const { channels } = await valu.data.Community.getChannels({ communityId });
const { rootChannelId } = channels[0];

const { subChannels } = await valu.data.Community.getSubChannels({ channelId: rootChannelId });
```

In all the calls below, `channelId` is the **root channel**, also for a sub-channel. To address a sub-channel, add its `subChannelId`:

```javascript
await valu.data.Community.getPosts({ channelId: rootChannelId, subChannelId: subChannels[0].subChannelId });
```

For a post in a root channel, the ids are also in the address of its page:

```
/community/<communityId>/channel/<channelId>/post/<postId>
```

## Posts

### Read a Channel (`get-posts`)

Posts come newest first, 10 per call unless you pass `limit` (100 at most). While `hasMore` is true, there are older posts. Get them by passing the `messageId` of the last post you have as `beforeMessageId`:

```javascript
async function loadAllPosts(channelId) {
  const posts = [];
  let page;
  do {
    page = await valu.data.Community.getPosts({
      channelId,
      limit: 100,
      ...(posts.length ? { beforeMessageId: posts.at(-1).messageId } : {})
    });
    posts.push(...page.messages);
  } while (page.hasMore);
  return posts;
}
```

`afterMessageId` goes the other way: it returns only posts that are **newer** than the given one, for example to look for new posts.

The fields you will use most:

| Field | Description |
|-------|-------------|
| `messageId` | The id of the post. The other calls take it as `postId`. |
| `messageTitle` | The title. |
| `messageBody` | The text, in Markdown. |
| `authorId` | Who wrote it. `valu.data.Users.get({ userId })` returns the user. |
| `created` | When it was published. |
| `attachments` | The attached files, if there are any: `resourceId`, `fileName`, `contentType`, `fileSize`. |
| `commentCount` | How many comments the post has. |
| `isBlocked` | `true` when a moderator has blocked the post. It then has no title, text or files. |

`getPosts` answers for community channels only. For chats, use `valu.TextChat.getChannelHistory`.

### Read One Post (`get-post`)

For a page that opens from a link:

```javascript
const { post } = await valu.data.Community.getPost({ channelId, postId });
```

### Publish a Post (`create-post`)

The post appears at once, with the signed-in user as its author:

```javascript
const { messageId } = await valu.data.Community.createPost({
  communityId,
  channelId,
  title: 'Issue 12',
  body: 'The text, in **Markdown**.'
});
```

The user must have joined the community and be allowed to post in the channel.

**With files:** upload them to the same channel first, then pass their ids, up to 16. For a post in a sub-channel, upload them with the id of the sub-channel as `channelId`.

```javascript
const { resolved, failed } = await valu.data.CMS.resourceUpload({ communityId, channelId, files: fileList });
if (failed.length) throw new Error(`${failed[0].fileName}: ${failed[0].error}`);

await valu.data.Community.createPost({
  communityId,
  channelId,
  title: 'Issue 12',
  resourceIds: resolved.map((file) => file.id)
});
```

A file that could not be uploaded comes back in `failed`. Check it before you publish, or the post goes out without the file. The upload needs the scope `cms:write`. More about files: [CMS Service API](/cms-service).

Use each file in one post only. When a post is deleted, its files go to the community's trash, also when another post uses them.

> Files that a user picks in a browser need valu-api 2.19.1, in your app and on the Valu site. With an older version they come back in `failed` as "is empty".

> Each call publishes a new post, and valu-api never repeats it for you. If a call times out, look for the post with `getPosts` before you call again.

To let the user write the post in Valu Social's own editor, call `valu.Social.createPost` instead. To open a post in Valu Social, call `valu.Social.showPost({ communityId, rootChannelId, messageId })`.

## Comments

### Show the Comments (`get-comments`)

Comments come oldest first, 20 per call unless you pass `limit` (100 at most). It works for every post, also when nobody has commented yet:

```javascript
const { comments, commentCount, hasMore } = await valu.data.Community.getComments({ channelId, postId });

if (hasMore) {
  const next = await valu.data.Community.getComments({
    channelId,
    postId,
    afterCommentId: comments.at(-1).commentId
  });
}
```

Each comment has `commentId`, `authorId`, `created`, `messageBody` (Markdown) and, when it answers another comment, `replyMessage` with that comment. A blocked comment has `isBlocked` and no text.

> valu-api keeps an answer for 30 seconds. A comment your app adds shows at once; other people's comments show when that time is over. To ask again sooner, use `valu.invoke('Community.getComments', { channelId, postId }, { bypassCache: true })`.

### Add a Comment (`create-comment`)

```javascript
const { commentId } = await valu.data.Community.createComment({
  communityId,
  channelId,
  postId,
  body: 'Well written!'
});
```

To answer another comment, add `replyToCommentId`.

The user must have joined the community. Members can comment in every channel, also where only admins or moderators post. A blocked post takes no comments.

## Errors

`valu.data.Community.*` throws a `ValuServiceError` with one of these codes:

| Code | Meaning |
|------|---------|
| `704` | The user may not do this: they have not joined the community, they may not post in this channel, or the post is blocked. |
| `11007` | There is no such post or comment. |
| `400` | A required value is missing or empty, or `channelId` is not a community channel. |
| `801` | A file in `resourceIds` was not uploaded to this channel. |

```javascript
import { ERROR_CODES } from "@arkeytyp/valu-api";

try {
  const { post } = await valu.data.Community.getPost({ channelId, postId });
  showArticle(post);
} catch (error) {
  if (error.code === ERROR_CODES.MESSAGE_NOT_FOUND) showNotFound();
  else throw error;
}
```
