<br>

<a name="videochat-groups-api"></a>

## Videochat groups API



Videochat groups let users start a call with several people at once, and let call participants turn a call into a group call when someone else calls them during the call or when they want to add more people to the call. 

#### Concepts 

**Videochat group** is a regular group (`group:*` API, group chat, group list) created by server for exact set of call participants (or people called together), all its participants are admins (see Group flags below). 

Videochat group belongs to all networks, like a direct call: its `networkId` is `all`, it is in the group list of every network, and its call, chat and events work in any network. 

When the same people call each other or merge their calls again (in any network), their existing videochat group is used instead of creating a new one. The same people may have several videochat groups (e.g. after `currentGroup`, see below): then the latest created one is used. Deleted groups are never used. 

**Merge mode** (`mergeMode` request field, merge and invite only) is the user's choice of the group new users join: 
* `newGroup` (default) - videochat group of all call participants + new users. Existing group is used if there is one (UI: "Switch to group"), otherwise a new group is created (UI: "Create group"). The call is moved to that group. Allowed for direct and group calls. 
* `currentGroup` - new users are added to the group of the current call (UI: "Add to this group"). Allowed for group calls when the user is the group admin. In a videochat group new users become admins, and the group becomes a videochat group of the extended participants set (it is used for them unless they have a later created one) and is no longer used for the old set; in a regular group new users become participants and the group stays regular. 

When the call is moved to another group, it keeps the same `videochatId`, media session and participants: nobody needs to reconnect. 

#### Scenarios 

| # | Current call | What happens | User picks | Endpoint, `mergeMode` | Result | 
|---|---|---|---|---|---| 
| 1 | A, B direct call | C calls A | Create group / Switch to group | `mergeToVideochatGroup`, `newGroup` | Call moves to group {A, B, C}, C joins | 
| 2 | A, B, C in videochat group | D calls A | Create group / Switch to group | `mergeToVideochatGroup`, `newGroup` | Call moves to group {A, B, C, D}, group {A, B, C} stays as is | 
| 3 | A, B, C in videochat group | D calls A | Add to this group | `mergeToVideochatGroup`, `currentGroup` | D is added to group {A, B, C} as admin, it becomes a group of A, B, C, D | 
| 4 | A, B, C in regular group | D calls A | Create group / Switch to group | `mergeToVideochatGroup`, `newGroup` | Call moves to videochat group {A, B, C, D}, regular group stays as is | 
| 5 | A, B, C in regular group | D calls A | Add to this group | `mergeToVideochatGroup`, `currentGroup` | D is added to the regular group as participant | 
| 6 | A, B direct call | A adds C, D | Create group / Switch to group | `inviteToVideochatGroup`, `newGroup` | Call moves to group {A, B, C, D}, C and D are invited | 
| 7 | A, B, C in any group | A adds D, E | Add to this group | `inviteToVideochatGroup`, `currentGroup` | D and E are added to current group and invited | 
| 8 | A, B, C in any group | A adds D, E | Create group / Switch to group | `inviteToVideochatGroup`, `newGroup` | Call moves to group {A, B, C, D, E}, D and E are invited | 
| 9 | Call in a room, prop, etc. | Anyone | - | - | Not supported (error 10020): use `videochat:mergeToVideochat` / `videochat:invite` | 
| 10 | No call | A calls B, C, D | Call | `startVideochatGroup` | Group {A, B, C, D} is created, A is in its call, B, C and D are invited | 
| 11 | No call, group {A, B, C, D} exists | A calls B, C, D | Call {group} | `startVideochatGroup` | Existing group's call starts, B, C and D are invited | 
| 12 | B, C already in group {A, B, C, D} call | A calls B, C, D | Join call | `startVideochatGroup` | A joins the running call, only D is invited | 

#### UI flow: you start a call with several people 

1. User selects users to call (max 50). For one user prefer a direct call (`videochat:requestDirectVideochat`). 
2. Optionally call `videochat:getVideochatGroupForStart` to show where the call goes: "Call {group.groupName}" if `group` is returned, otherwise "Call" (a new group will be created). 
3. Call `videochat:startVideochatGroup`. Response contains the group, `videochat` with your videochat token (same as `videochat:getTokenForVideochat` with `groupId`: connect to the call with it right away) and `invitations`. 
4. Invited users receive `videochat:videochatRequested` and join with `videochat:acceptVideochatRequest`, or reject with `videochat:declineVideochatRequest`. You receive `videochat:videochatDeclined` per declined invitation; cancel an invitation with `videochat:declineVideochatRequest` and its `videochatRequestId`. 
5. If the group already has a running call, you join it and only users who are not in the call are invited (`invitations` may be empty). 

Invited users become group members right away: they stay in the group even if they decline the call. 

#### UI flow: somebody calls you while you are in a call 

1. You receive `videochat:videochatRequested`. If its `participants` list is empty, it is a direct call and can be merged; otherwise it is an invitation to another call: offer only accept / decline. 
2. Call `videochat:getVideochatGroupForMerge`. The incoming call keeps ringing (request is not consumed). 
3. Show options: 
    * if `group` is returned - "Switch to {group.groupName}" (`newGroup`), else "Create group" (`newGroup`); 
    * if the call is in a group and you are its admin (`groupRole` is `Admin`) - "Add to {current group name}" (`currentGroup`); 
    * optionally "Add to call without group" - existing `videochat:mergeToVideochat`; 
    * if lookup returned error 10020 (call in a room, prop, etc.) - only `videochat:mergeToVideochat`. 
4. Call `videochat:mergeToVideochatGroup` with chosen `mergeMode`. Response contains the group. 
5. The caller receives `videochat:directVideochatRequestAccepted` with videochat token and joins the call. 

#### UI flow: you add people to a call 

1. User selects one or many users (max 50). 
2. Call `videochat:getVideochatGroupForInvite` with selected users. 
3. Show the same options as above ("Switch to {group}" / "Create group" / "Add to {current group}"). 
4. Call `videochat:inviteToVideochatGroup` with chosen `mergeMode`. Response contains the group and `invitations`: `videochatRequestId` per invited user. 
5. Invited users receive `videochat:videochatRequested` and join the call with `videochat:acceptVideochatRequest`, or reject with `videochat:declineVideochatRequest`. You can cancel an invitation with `videochat:declineVideochatRequest` and its `videochatRequestId`. 

Invited users become group members right away: they stay in the group even if they decline the call. 

#### Group name 

New videochat group is named after first 4 participants, others are counted: "Alice, Bob, Carol, Dave + 2". The user who starts the call, merges or invites goes first, then call participants, then new users. When users are added with `currentGroup`, they are appended and the name is updated. Once somebody renames the group (`group:updateGroup`), the name is never changed by server again (`groupFlags & 2` is cleared). 

#### Group flags 

Videochat group is recognized by server-managed `groupFlags` bitmask field of the group: 
* `groupFlags & 1` - videochat group: created by starting or merging calls; 
* `groupFlags & 2` - name is generated by server and updated when members are added via these endpoints. 

Regular groups have `groupFlags` 0, new videochat groups have 3, renamed videochat groups have 1. 

#### Errors 

| Code | Meaning | What client should do | 
|---|---|---| 
| 10020 | Merge mode is not allowed for this call: call is in a room, prop etc., or `currentGroup` for a direct call | Hide the option; for rooms use `videochat:mergeToVideochat` / `videochat:invite` | 
| 704 | `currentGroup`: user is not the group admin | Hide "Add to this group" | 
| 10012 | Incoming call request not found: it was canceled, answered on another device, or you are not the called user | Dismiss incoming call UI | 
| 10013 | Incoming request is an invitation to another call, it cannot be merged | Offer accept / decline only | 
| 10003 | You are not a participant of the call (`videochatId` / socket) | Refresh call state | 
| 1021 | Some of users not found | Refresh users list | 
| 706 | Invalid parameter: unknown `mergeMode`, no users to add (all are already in the call, or only yourself), more than 50 users | Fix request | 
| 10005 | The target group already has another active call | Show error | 
| 10009 | Start: participant limit of the running group call is reached | Show error | 

Errors listed above (except 10005 and 10009) are returned before anything is changed, so the incoming call keeps ringing and user can pick another option.

| Endpoint | Method | Description |
|-----|-----|-----|
| [videochat:getVideochatGroupForMerge](#get-videochat-group-for-merge) | websocket | Get videochat group for merge |
| [videochat:mergeToVideochatGroup](#merge-to-videochat-group) | websocket | Merge to videochat group |
| [videochat:getVideochatGroupForInvite](#get-videochat-group-for-invite) | websocket | Get videochat group for invite |
| [videochat:inviteToVideochatGroup](#invite-to-videochat-group) | websocket | Invite to videochat group |
| [videochat:getVideochatGroupForStart](#get-videochat-group-for-start) | websocket | Get videochat group for start |
| [videochat:startVideochatGroup](#start-videochat-group) | websocket | Start videochat group |

<br>

<a name="get-videochat-group-for-merge"></a>

### Get videochat group for merge

**Method:** websocket

**Endpoint:** videochat:getVideochatGroupForMerge

**Description:** Use when you are in a call and receive an incoming direct call (`videochat:videochatRequested`), to decide which options to show (see "UI flow: somebody calls you while you are in a call"). 

Returns existing videochat group of all current call participants + the caller, if there is one: 
* `group` returned - show "Switch to {group.groupName}" (`mergeMode: newGroup`); 
* `group` not returned - show "Create group" (`mergeMode: newGroup`). 

Does not change anything: the incoming call keeps ringing. 

Errors: 10020 - call is in a room, prop etc. (offer only `videochat:mergeToVideochat`), 10012 - incoming call is gone, 10013 - incoming request is an invitation to another call.

**Request:** 

<pre>
{
    "data": {
        "videochatId": string
        "videochatRequestId": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "group": { <span color="#1b1ef7"> // existing videochat group of call participants + new users (latest created if several); not returned if there is none</span>
            "groupId": string
            "groupName": string
            "groupType": uint32
            "created": timestamp
            "networkId": string
            "thumbnailId": string
            "membersCount": int
            "cbacPolicies": [{ <span color="#1b1ef7"> // present only when the group has CBAC configured</span>
                "policyId": string
                "badgeIds": [ string ]
                "badgeMatchMode": string
                "grantedPermission": string
            }]
            "groupFlags": uint32 <span color="#1b1ef7"> // server-managed bitmask: 1 - created by merging calls (videochat group), 2 - name is auto-generated by server</span>
            "groupKey": string <span color="#1b1ef7"> // server-managed custom group lookup key (e.g. videochat group participants set), present only when set</span>
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="merge-to-videochat-group"></a>

### Merge to videochat group

**Method:** websocket

**Endpoint:** videochat:mergeToVideochatGroup

**Description:** Answers an incoming direct call (`videochatRequestId`) while you are in a call (`videochatId`): the caller joins your call through a group chosen by `mergeMode` (scenarios 1-5). 

* `newGroup` (default) - direct and group calls: the call moves to the videochat group of all participants + the caller (existing one, or a new one). 
* `currentGroup` - group calls, you must be the group admin: the caller is added to the current group. 

Returns the group (as seen by you). The caller receives `videochat:directVideochatRequestAccepted` and joins the call; call participants receive `videochat:sourceChanged` if the call moved. 

On errors 10020, 704, 706, 10012, 10013, 10003 nothing is changed and the incoming call keeps ringing. On other errors the incoming call is declined.

**Request:** 

<pre>
{
    "data": {
        "videochatId": string
        "videochatRequestId": string
        "mergeMode": string <span color="#1b1ef7"> // newGroup (default) / currentGroup</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "group": {
            "groupId": string
            "groupName": string
            "groupType": uint32
            "created": timestamp
            "networkId": string
            "thumbnailId": string
            "membersCount": int
            "cbacPolicies": [{ <span color="#1b1ef7"> // present only when the group has CBAC configured</span>
                "policyId": string
                "badgeIds": [ string ]
                "badgeMatchMode": string
                "grantedPermission": string
            }]
            "groupFlags": uint32 <span color="#1b1ef7"> // server-managed bitmask: 1 - created by merging calls (videochat group), 2 - name is auto-generated by server</span>
            "groupKey": string <span color="#1b1ef7"> // server-managed custom group lookup key (e.g. videochat group participants set), present only when set</span>
            "userId": string
            "joined": timestamp
            "groupRole": string <span color="#1b1ef7"> // Admin / Moderator / Participant</span>
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-videochat-group-for-invite"></a>

### Get videochat group for invite

**Method:** websocket

**Endpoint:** videochat:getVideochatGroupForInvite

**Description:** Use when you are in a call and selected users to add to it, to decide which options to show (see "UI flow: you add people to a call"). 

Returns existing videochat group of all current call participants + selected users, if there is one: 
* `group` returned - show "Switch to {group.groupName}" (`mergeMode: newGroup`); 
* `group` not returned - show "Create group" (`mergeMode: newGroup`). 

Does not change anything. Users already in the call are ignored. 

Errors: 10020 - call is in a room, prop etc. (use `videochat:invite`), 10003 - you are not in the call, 706 - no users to add or more than 50 users, 1021 - some of users not found.

**Request:** 

<pre>
{
    "data": {
        "videochatId": string
        "userIds": [ string ] <span color="#1b1ef7"> // users to add to the call (max 50); users already in the call are skipped</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "group": { <span color="#1b1ef7"> // existing videochat group of call participants + new users (latest created if several); not returned if there is none</span>
            "groupId": string
            "groupName": string
            "groupType": uint32
            "created": timestamp
            "networkId": string
            "thumbnailId": string
            "membersCount": int
            "cbacPolicies": [{ <span color="#1b1ef7"> // present only when the group has CBAC configured</span>
                "policyId": string
                "badgeIds": [ string ]
                "badgeMatchMode": string
                "grantedPermission": string
            }]
            "groupFlags": uint32 <span color="#1b1ef7"> // server-managed bitmask: 1 - created by merging calls (videochat group), 2 - name is auto-generated by server</span>
            "groupKey": string <span color="#1b1ef7"> // server-managed custom group lookup key (e.g. videochat group participants set), present only when set</span>
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="invite-to-videochat-group"></a>

### Invite to videochat group

**Method:** websocket

**Endpoint:** videochat:inviteToVideochatGroup

**Description:** Adds one or many users (max 50) to your call (`videochatId`) through a group chosen by `mergeMode` (scenarios 6-8): 
* `newGroup` (default) - direct and group calls: the call moves to the videochat group of all participants + invited users (existing one, or a new one). 
* `currentGroup` - group calls, you must be the group admin: invited users are added to the current group. 

Users already in the call are skipped. Invited users become group members right away (even if they decline the call later) and receive `videochat:videochatRequested`: they join with `videochat:acceptVideochatRequest`. 

Response contains the group (as seen by you) and `invitations` with `videochatRequestId` per invited user: use it to cancel an invitation with `videochat:declineVideochatRequest`. 

Errors: 10020 - merge mode not allowed for this call, 704 - `currentGroup` and you are not the group admin, 10003 - you are not in the call, 706 - invalid `mergeMode`, no users to add or more than 50 users, 1021 - some of users not found. On these errors nothing is changed.

**Request:** 

<pre>
{
    "data": {
        "videochatId": string
        "userIds": [ string ] <span color="#1b1ef7"> // users to add to the call (max 50); users already in the call are skipped</span>
        "mergeMode": string <span color="#1b1ef7"> // newGroup (default) / currentGroup</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "group": { <span color="#1b1ef7"> // group the call runs in now (as seen by current user)</span>
            "groupId": string
            "groupName": string
            "groupType": uint32
            "created": timestamp
            "networkId": string
            "thumbnailId": string
            "membersCount": int
            "cbacPolicies": [{ <span color="#1b1ef7"> // present only when the group has CBAC configured</span>
                "policyId": string
                "badgeIds": [ string ]
                "badgeMatchMode": string
                "grantedPermission": string
            }]
            "groupFlags": uint32 <span color="#1b1ef7"> // server-managed bitmask: 1 - created by merging calls (videochat group), 2 - name is auto-generated by server</span>
            "groupKey": string <span color="#1b1ef7"> // server-managed custom group lookup key (e.g. videochat group participants set), present only when set</span>
            "userId": string
            "joined": timestamp
            "groupRole": string <span color="#1b1ef7"> // Admin / Moderator / Participant</span>
        }
        "invitations": [{ <span color="#1b1ef7"> // one per invited user (users already in the call are skipped)</span>
            "userId": string
            "videochatRequestId": string <span color="#1b1ef7"> // use to cancel invitation with videochat:declineVideochatRequest</span>
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-videochat-group-for-start"></a>

### Get videochat group for start

**Method:** websocket

**Endpoint:** videochat:getVideochatGroupForStart

**Description:** Use before starting a call with selected users (see "UI flow: you start a call with several people"). 

Returns existing videochat group of you + selected users, if there is one: 
* `group` returned - show "Call {group.groupName}" (the call starts in it, or you join its running call); 
* `group` not returned - show "Call": a new group is created. 

Does not change anything. 

Errors: 706 - no users (besides yourself) or more than 50 users, 1021 - some of users not found.

**Request:** 

<pre>
{
    "data": {
        "userIds": [ string ] <span color="#1b1ef7"> // users to call (max 50); yourself and duplicates are skipped</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "group": { <span color="#1b1ef7"> // existing videochat group of call participants + new users (latest created if several); not returned if there is none</span>
            "groupId": string
            "groupName": string
            "groupType": uint32
            "created": timestamp
            "networkId": string
            "thumbnailId": string
            "membersCount": int
            "cbacPolicies": [{ <span color="#1b1ef7"> // present only when the group has CBAC configured</span>
                "policyId": string
                "badgeIds": [ string ]
                "badgeMatchMode": string
                "grantedPermission": string
            }]
            "groupFlags": uint32 <span color="#1b1ef7"> // server-managed bitmask: 1 - created by merging calls (videochat group), 2 - name is auto-generated by server</span>
            "groupKey": string <span color="#1b1ef7"> // server-managed custom group lookup key (e.g. videochat group participants set), present only when set</span>
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="start-videochat-group"></a>

### Start videochat group

**Method:** websocket

**Endpoint:** videochat:startVideochatGroup

**Description:** Starts a call with one or many users (max 50) when you are not in a call (scenarios 10-12): 
1. gets the videochat group of you + selected users, or creates it (named after members, everybody is admin); 
2. starts the group call, or joins it if the group already has a running call; 
3. invites selected users who are not in the call. 

Response contains the group (as seen by you), `videochat` with your videochat token (connect to the call with it, same as from `videochat:getTokenForVideochat` with `groupId`) and `invitations` with `videochatRequestId` per invited user: use it to cancel an invitation with `videochat:declineVideochatRequest`. 

Invited users become group members right away (even if they decline the call later) and receive `videochat:videochatRequested`: they join with `videochat:acceptVideochatRequest`. 

To add people to a call you are already in, use `videochat:inviteToVideochatGroup`. 

Errors: 706 - no users (besides yourself) or more than 50 users, 1021 - some of users not found, 10009 - the group already has a running call and its participant limit is reached.

**Request:** 

<pre>
{
    "data": {
        "userIds": [ string ] <span color="#1b1ef7"> // users to call (max 50); yourself and duplicates are skipped</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "group": { <span color="#1b1ef7"> // group the call runs in (as seen by you)</span>
            "groupId": string
            "groupName": string
            "groupType": uint32
            "created": timestamp
            "networkId": string
            "thumbnailId": string
            "membersCount": int
            "cbacPolicies": [{ <span color="#1b1ef7"> // present only when the group has CBAC configured</span>
                "policyId": string
                "badgeIds": [ string ]
                "badgeMatchMode": string
                "grantedPermission": string
            }]
            "groupFlags": uint32 <span color="#1b1ef7"> // server-managed bitmask: 1 - created by merging calls (videochat group), 2 - name is auto-generated by server</span>
            "groupKey": string <span color="#1b1ef7"> // server-managed custom group lookup key (e.g. videochat group participants set), present only when set</span>
            "userId": string
            "joined": timestamp
            "groupRole": string <span color="#1b1ef7"> // Admin / Moderator / Participant</span>
        }
        "videochat": { <span color="#1b1ef7"> // your videochat token: connect to the call with it</span>
            "videochatId": string
            "videochatMode": string <span color="#1b1ef7"> // videochat/conference/networkConference</span>
            "videochatEngine": string <span color="#1b1ef7"> // twilio/agora/livekit</span>
            "videochatAppId": string <span color="#1b1ef7"> // appId for agora</span>
            "videochatUrl": string <span color="#1b1ef7"> // videochat server url for livekit</span>
            "room": string
            "identity": string
            "uid": int <span color="#1b1ef7"> // numeric identity for agora</span>
            "token": string
            "sharedSecret": string <span color="#1b1ef7"> // shared secret for livekit E2E</span>
            "user": { <a href="#user-simple">user simple structure</a> }
            "permissions": {
                "isModerator": bool <span color="#1b1ef7"> // deprecated, use isOwner and isPanelist instead</span>
                "isOwner": bool <span color="#1b1ef7"> // owner and moderator of the videochat, cannot be demoted</span>
                "isPanelist": bool <span color="#1b1ef7"> // temporary moderator of the videochat</span>
                "isPresenter": bool <span color="#1b1ef7"> // have permission to make a presentation, only one active presenter per videochat</span>
                "isCoPresenter": bool <span color="#1b1ef7"> // have permission to participate and speak in the videochat, appears near the presenter on the presentation board</span>
                "isPromoted": bool <span color="#1b1ef7"> // have permission to participate and speak in the videochat</span>
                "isParticipant": bool <span color="#1b1ef7"> // have permission to participate in the videochat, can ask for a promotion</span>
                "isListener": bool <span color="#1b1ef7"> // have permission to listen the videochat stream, doesn't participate in actual conversation</span>
            }
        }
        "invitations": [{ <span color="#1b1ef7"> // one per invited user (users already in the call are skipped)</span>
            "userId": string
            "videochatRequestId": string <span color="#1b1ef7"> // use to cancel invitation with videochat:declineVideochatRequest</span>
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="models"></a>

## Models

<br>

<a name="user-simple"></a>

#### User Simple

<pre>
{
    "id": string
    "firstName": string
    "lastName": string
    "privacyMode": int <span color="#1b1ef7"> // 0 - Default, 1 - Incognito</span>
    "avatar": string
    "avatar3D": { <span color="#1b1ef7"> // field is not returned if empty</span>
        "assetId": string
        "assetSkins": map[string]string <span color="#1b1ef7"> // map of selected skins per variants</span>
        "avatarResourceId": string <span color="#1b1ef7"> // resource id (in case of avatar uploaded to user3DAvatar belonging)</span>
        "avatarUrl": string <span color="#1b1ef7"> // url to gbl file (Ready Player Me)</span>
        "avatarUserId": string <span color="#1b1ef7"> // user id for session recovery (Ready Player Me)</span>
    }
    "companyName": string <span color="#1b1ef7"> // name of company that user represents</span>
    "companyTitle": string <span color="#1b1ef7"> // user title in the company</span>
}
</pre>

