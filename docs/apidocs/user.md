<br>

<a name="user-api"></a>

## User API

| Endpoint | Method | Description |
|-----|-----|-----|
| [/api/v0/rpc/user.info](#info) | jsonRpc | Info |
| [/api/v0/rpc/user.pluginPermissions](#plugin-permissions) | jsonRpc | Plugin permissions |
| [/api/v0/rpc/user.setSocketRoute](#set-socket-route) | jsonRpc | Set socket route |
| [user:editProfile](#edit-user-profile) | websocket | Edit user profile |
| ~~[user:changeEmail](#change-user-email)~~ | websocket | Change user email |
| [user:sendEmailCode](#send-user-email-code) | websocket | Send user email code |
| [user:setEmail](#set-user-email) | websocket | Set user email |
| [user:confirmAccount](#confirm-account) | websocket | Confirm account |
| [user:changePhone](#change-user-phone) | websocket | Change user phone |
| [user:changePassword](#change-user-password) | websocket | Change user password |
| [user:changeAvatar](#change-user-avatar) | websocket | Change user avatar |
| [user:changeAvatar3D](#change-user-avatar-3-d) | websocket | Change user avatar 3 d |
| [user:getRPMAvatarToken](#get-rpm-avatar-token) | websocket | Get RPM avatar token |
| [user:changeCompanyInfo](#change-user-company-info) | websocket | Change user company info |
| [user:deviceSettings](#device-settings) | websocket | Device settings |
| [user:getTimezone](#get-user-timezone) | websocket | Get user timezone |
| [user:setNetworkState](#set-user-network-state) | websocket | Set user network state |
| [user:setEmailSettings](#set-user-email-settings) | websocket | Set user email settings |
| [user:setNavigationSettings](#set-user-navigation-settings) | websocket | Set user navigation settings |
| [user:setCollisionSettings](#set-user-collision-settings) | websocket | Set user collision settings |
| [user:mergeByEmail](#merge-users-by-email) | websocket | Merge users by email |
| [user:mergeByFacebook](#merge-users-by-facebook) | websocket | Merge users by facebook |
| [user:setUserIsNotNew](#set-user-is-not-new) | websocket | Set user is not new |
| [user:sendUserEmailVerificationToken](#send-user-email-verification-token) | websocket | Send user email verification token |
| [user:getUserParams](#get-user-params) | websocket | Get user params |
| [user:setUserParams](#set-user-params) | websocket | Set user params |
| [user:getLinkedSocialAccounts](#get-social-accounts-linked-to-user) | websocket | Get social accounts linked to user |
| ~~[user:getSocialAccounts](#get-social-accounts-linked-to-user-deprecated)~~ | websocket | Get social accounts linked to user: deprecated |
| [user:unlinkSocialAccount](#unlink-social-account-from-user) | websocket | Unlink social account from user |
| [user:listLinkedPersonaAccounts](#list-linked-persona-accounts) | websocket | List linked persona accounts |
| [user:disable](#disable-user) | websocket | Disable user |
| [user:getDataForSocketSwitch](#get-data-for-socket-switch) | websocket | Get data for socket switch |
| [user:initPubSubChannel](#init-user-pub-sub-channel) | websocket | Init user pub sub channel |
| [user:subscribeToPubSubChannel](#subscribe-to-user-pub-sub-channel) | websocket | Subscribe to user pub sub channel |
| [user:sendToPubSubChannel](#send-to-user-pub-sub-channel) | websocket | Send to user pub sub channel |
| [user:setZAddress](#set-user-z-address) | websocket | Set user z address |
| [user:listZAddresses](#list-user-z-addresses) | websocket | List user z addresses |
| [user:cleanupIdentityCustodyByAdmin](#cleanup-user-identity-custody-by-admin) | websocket | Cleanup user identity custody by admin |
| [user:createBadge](#create-badge) | websocket | Create badge |
| [user:deleteBadge](#delete-badge) | websocket | Delete badge |
| [user:updateBadge](#update-badge) | websocket | Update badge |
| [user:listBadges](#list-badges) | websocket | List badges |
| [user:listBadgesAssignedToUser](#list-badges-assigned-to-user) | websocket | List badges assigned to user |
| [user:update](#user-updated-event) | websocketEvent | User updated event |
| [user:settingsUpdated](#user-settings-updated-event) | websocketEvent | User settings updated event |
| [user:avatarUpdated](#user-avatar-updated-event) | websocketEvent | User avatar updated event |
| [user:linkedToSocialAccount](#on-user-linked-to-social-account) | websocketEvent | On user linked to social account |
| [user:unlinkedFromSocialAccount](#on-user-unlinked-from-social-account) | websocketEvent | On user unlinked from social account |
| [user:publicRoomCountUpdated](#user-public-room-count-updated-event) | websocketEvent | User public room count updated event |
| [user:contactCountUpdated](#user-contact-count-updated-event) | websocketEvent | User contact count updated event |
| [user:newInvitationsCountUpdated](#user-new-invitations-count-updated-event) | websocketEvent | User new invitations count updated event |
| [user:pendingRequestCountUpdated](#user-pending-request-count-updated-event) | websocketEvent | User pending request count updated event |
| [user:newNotificationsCountUpdated](#user-new-notifications-count-updated-event) | websocketEvent | User new notifications count updated event |
| [user:idealMatchCountUpdated](#user-ideal-match-count-updated-event) | websocketEvent | User ideal match count updated event |
| [user:communityCountUpdated](#user-community-count-updated-event) | websocketEvent | User community count updated event |
| [user:followersCountUpdated](#user-followers-count-updated-event) | websocketEvent | User followers count updated event |
| [user:avatar3DChanged](#user-avatar-3-d-changed-event) | websocketEvent | User avatar 3 d changed event |
| [user:socketSwitchEvent](#socket-switch-event) | websocketEvent | Socket switch event |
| [user:onPubSubChannelEvent](#on-user-pub-sub-channel-event) | websocketEvent | On user pub sub channel event |
| [user:setSocketRoute](#set-route-for-user-socket) | websocketEvent | Set route for user socket |

<br>

<a name="info"></a>

### Info

**Method:** jsonRpc

**HTTP Method:** POST

**Path:** /api/v0/rpc/user.info

**Headers:** 

X-Session-Id: sessionToken

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "user": {
            "id": string
            "created": timestamp
            "updated": timestamp
            "companyName": string <span color="#1b1ef7"> // name of company that user represents</span>
            "companyTitle": string <span color="#1b1ef7"> // user title in the company</span>
            "firstName": string
            "lastName": string
            "birthday": string
            "hometown": string
            "education": string
            "zipCode": string
            "description": string
            "linkUrl": string
            "privacyMode": int <span color="#1b1ef7"> // 0 - Default, 1 - Incognito</span>
            "avatar": string <span color="#1b1ef7"> // url or resource id</span>
            "avatar3D": { <span color="#1b1ef7"> // asset of user 3D avatar</span>
                "assetId": string
                "assetSkins": map[string]string <span color="#1b1ef7"> // map of selected skins per variants</span>
                "avatarResourceId": string <span color="#1b1ef7"> // resource id (in case of avatar uploaded to user3DAvatar belonging)</span>
                "avatarUrl": string <span color="#1b1ef7"> // url to gbl file (Ready Player Me)</span>
                "avatarUserId": string <span color="#1b1ef7"> // user id for session recovery (Ready Player Me)</span>
            }
            "params": map[string]{ custom structure } <span color="#1b1ef7"> // custom user parameters, for example link to Zoom conference</span>
            "identityType": int <span color="#1b1ef7"> // 0 - Not Assigned, 1 - SSID, 2 - VSSID</span>
            "identityName": string <span color="#1b1ef7"> // Verus identity name</span>
            "identityCustody": int <span color="#1b1ef7"> // 0 - Not Set, 1 - Self Sovereign (wallet-owned VerusID), 2 - Shared Custody (ValuLight dual-owned identity)</span>
            "zAddress": string <span color="#1b1ef7"> // z-address of user, generated by client application using Verus scoped root key</span>
            "email": string
            "phoneNumber": string
            "permissions": {
                "admin": bool
                "developer": bool
            }
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="plugin-permissions"></a>

### Plugin permissions

**Method:** jsonRpc

**HTTP Method:** POST

**Path:** /api/v0/rpc/user.pluginPermissions

**Description:** Endpoint returns user permissions that are used by plugin page.

**Headers:** 

X-Session-Id: sessionToken

X-Network-Id: networkId

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "permissions": [ string ]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-socket-route"></a>

### Set socket route

**Method:** jsonRpc

**HTTP Method:** POST

**Path:** /api/v0/rpc/user.setSocketRoute

**Headers:** 

X-Session-Id: sessionToken

X-Network-Id: networkId

**Request:** 

<pre>
{
    "socketId": string
    "route": string
}
</pre>

**Response:** 

<pre>
{ empty }
</pre>

<br>

<a name="edit-user-profile"></a>

### Edit user profile

**Method:** websocket

**Endpoint:** user:editProfile

**Request:** 

<pre>
{
    "data": {
        "firstName": string
        "lastName": string
        "birthday": string
        "hometown": string
        "education": string
        "description": string
        "linkUrl": string
        "privacyMode": int
        "onlyInCurrentNetwork": bool <span color="#1b1ef7"> // if true - user will be updated in current network only, otherwise it will be updated globally (in all networks)</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="change-user-email"></a>

### Change user email

**Method:** websocket

**Endpoint:** user:changeEmail

**<span color="red">DEPRECATED</span>** 

**Description:** Deprecated: email is set without confirmation of its ownership, use user:sendEmailCode and user:setEmail. Changes email of the user, new email is not verified (verification link is sent to it). If server requires email verification, user without email (i.e. authorized by Verus) gets error 1056: such user should set verified email by user:sendEmailCode and user:setEmail.

**Request:** 

<pre>
{
    "data": {
        "email": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="send-user-email-code"></a>

### Send user email code

**Method:** websocket

**Endpoint:** user:sendEmailCode

**Description:** Sends verification code to the email, that user wants to set to his account (see user:setEmail). Email must not belong to another user (even if it is not verified). Code lasts for 20 minutes, it could be requested again not earlier than in 20 seconds.

**Request:** 

<pre>
{
    "data": {
        "email": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-user-email"></a>

### Set user email

**Method:** websocket

**Endpoint:** user:setEmail

**Description:** Sets verified email of user account: adds email (i.e. for user authorized by Verus, who has no email yet), replaces current email, or verifies current unverified email. Ownership of email is confirmed by verification code (see user:sendEmailCode) or verification token. If user info has ```confirmMethods```, account must be confirmed first by user:confirmAccount (protection from account takeover by somebody with temporary access to user session): error 1057 is returned if confirmation token is not provided, error 1058 if it is invalid or expired. Confirmation token is consumed on success: failed request (i.e. invalid code) could be repeated with the same token. Email must not belong to another user (even if it is not verified). Pending invitations sent to the email are transferred to the user.

**Request:** 

<pre>
{
    "data": {
        "email": string
        "verificationCode": string <span color="#1b1ef7"> // Code sent to the email by user:sendEmailCode</span>
        "verificationToken": string <span color="#1b1ef7"> // Email verification token (i.e. from email invitation), alternative to verificationCode</span>
        "confirmationToken": string <span color="#1b1ef7"> // Account confirmation token (see user:confirmAccount), required if user info has confirmMethods</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="confirm-account"></a>

### Confirm account

**Method:** websocket

**Endpoint:** user:confirmAccount

**Description:** Confirms that user session is used by account owner (re-authentication) before sensitive account changes (i.e. user:setEmail). Available methods are listed in ```confirmMethods``` of user info: if the list is empty, confirmation is not required. Returns single-use token, bound to current session, that lasts for 5 minutes. Error 1006 is returned if password is invalid (5 attempts are allowed within 2 minutes). Social methods (```verus```, ```google```, ```apple```) require authorization with social account linked to the user, so they are confirmed by separate requests, which return the same token: socket ```auth:verusConfirmAccount```, ```/api/v1/auth/confirm/openid-connect/{providerId}``` and ```/api/v1/auth/confirm/apple``` (native Apple authorization on iOS).

**Request:** 

<pre>
{
    "data": {
        "method": string <span color="#1b1ef7"> // Confirmation method: password (social methods are confirmed by web requests, see description)</span>
        "password": string <span color="#1b1ef7"> // Current password of user (for password method)</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "confirmationToken": string <span color="#1b1ef7"> // Single-use token, required for sensitive account changes</span>
        "expiresIn": int <span color="#1b1ef7"> // Token lifetime in seconds</span>
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="change-user-phone"></a>

### Change user phone

**Method:** websocket

**Endpoint:** user:changePhone

**Request:** 

<pre>
{
    "data": {
        "phoneNumber": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="change-user-password"></a>

### Change user password

**Method:** websocket

**Endpoint:** user:changePassword

**Description:** Changes user password: current password must be provided. User without password (i.e. authorized by Verus or social network) sets the first password: if user info has ```confirmMethods```, account must be confirmed first by user:confirmAccount (error 1057 is returned if confirmation token is not provided, error 1058 if it is invalid or expired).

**Request:** 

<pre>
{
    "data": {
        "password": string <span color="#1b1ef7"> // Current password, empty if user has no password yet</span>
        "newPassword": string
        "confirmationToken": string <span color="#1b1ef7"> // Account confirmation token (see user:confirmAccount), required to set the first password of user without password, if user info has confirmMethods</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="change-user-avatar"></a>

### Change user avatar

**Method:** websocket

**Endpoint:** user:changeAvatar

**Request:** 

<pre>
{
    "data": {
        "avatar": string <span color="#1b1ef7"> // resourceId of new avatar</span>
        "onlyInCurrentNetwork": bool <span color="#1b1ef7"> // if true - user will be updated in current network only, otherwise avatar will be updated globally (in all networks)</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="change-user-avatar-3-d"></a>

### Change user avatar 3 d

**Method:** websocket

**Endpoint:** user:changeAvatar3D

**Request:** 

<pre>
{
    "data": {
        "avatar3D": {
            "assetId": string
            "assetSkins": map[string]string <span color="#1b1ef7"> // map of selected skins per variants</span>
            "avatarResourceId": string <span color="#1b1ef7"> // resource id (in case of avatar uploaded to user3DAvatar belonging)</span>
            "avatarUrl": string <span color="#1b1ef7"> // url to gbl file (Ready Player Me)</span>
            "avatarUserId": string <span color="#1b1ef7"> // user id for session recovery (Ready Player Me)</span>
        }
        "onlyInCurrentNetwork": bool <span color="#1b1ef7"> // if true - user will be updated in current network only, otherwise it will be updated globally (in all networks)</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-rpm-avatar-token"></a>

### Get RPM avatar token

**Method:** websocket

**Endpoint:** user:getRPMAvatarToken

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "rpmToken": string <span color="#1b1ef7"> // token to recover avatar session (Ready Player Me)</span>
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="change-user-company-info"></a>

### Change user company info

**Method:** websocket

**Endpoint:** user:changeCompanyInfo

**Request:** 

<pre>
{
    "data": {
        "companyName": string
        "companyTitle": string
        "onlyInCurrentNetwork": bool <span color="#1b1ef7"> // if true - user will be updated in current network only, otherwise it will be updated globally (in all networks)</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="device-settings"></a>

### Device settings

**Method:** websocket

**Endpoint:** user:deviceSettings

**Request:** 

<pre>
{
    "data": {
        "settings": {
            "device_timezone": int
            "device_timezone_name": string <span color="#1b1ef7"> // IANA timezone name, e.g. 'America/New_York'; preferred over device_timezone when present</span>
            "device_language": string
            "device_os": int
            "device_push_token": string <span color="#1b1ef7"> // Firebase (FCM) registration token for push notifications sent via Firebase</span>
            "device_voip_token": string <span color="#1b1ef7"> // PushKit VoIP token for CallKit wake-up pushes (iOS only), separate from device_push_token</span>
            "device_apns_token": string <span color="#1b1ef7"> // Raw APNs device token (iOS only) for silent background pushes sent directly through APNs, separate from device_push_token (which is an FCM token, not valid for direct APNs delivery)</span>
            "device_application": string <span color="#1b1ef7"> // roomful/texhibition/valuverse/valusocial</span>
            "device_environment": string <span color="#1b1ef7"> // production/development, defaults to production when empty</span>
        }
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-user-timezone"></a>

### Get user timezone

**Method:** websocket

**Endpoint:** user:getTimezone

**Request:** 

<pre>
{
    "data": {
        "userId": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "timezone": int <span color="#1b1ef7"> // timezone offset in seconds from UTC</span>
        "timezoneName": string <span color="#1b1ef7"> // IANA timezone name, e.g. 'America/New_York'; empty if no device has reported one</span>
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-user-network-state"></a>

### Set user network state

**Method:** websocket

**Endpoint:** user:setNetworkState

**Request:** 

<pre>
{
    "data": {
        "networkState": {
            "defaultSubNetworkId": string
            "data": map[string]{ custom structure }
        }
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-user-email-settings"></a>

### Set user email settings

**Method:** websocket

**Endpoint:** user:setEmailSettings

**Description:** Api sets user email preferences.

If ignoreNewTextchatMessage set to true, user will not receive emails about new textchat messages.

**Request:** 

<pre>
{
    "data": {
        "settings": {
            "ignoreNewTextchatMessage": bool
        }
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-user-navigation-settings"></a>

### Set user navigation settings

**Method:** websocket

**Endpoint:** user:setNavigationSettings

**Description:** Api sets user navigation settings.

<i>navigationMode</i> could be one of the following:

* 0 - classic
* 1 - advanced
* 2 - pro

<i>joystickSettings</i> could be one of the following:

* 0 - left
* 1 - right
* 2 - two joysticks

<i>helperButtonAppearance</i> could be one of the following:

* 0 - default (show buttons by now, may be use network settings in future)
* 1 - show
* 2 - hide



**Request:** 

<pre>
{
    "data": {
        "settings": {
            "navigationMode": int
            "verticalSensitivity": float
            "horizontalSensitivity": float
            "joystickSettings": int
            "helperButtonAppearance": int
        }
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-user-collision-settings"></a>

### Set user collision settings

**Method:** websocket

**Endpoint:** user:setCollisionSettings

**Request:** 

<pre>
{
    "data": {
        "objectCollision": int
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="merge-users-by-email"></a>

### Merge users by email

**Method:** websocket

**Endpoint:** user:mergeByEmail

**Request:** 

<pre>
{
    "data": {
        "targetUser": string
        "email": string
        "password": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="merge-users-by-facebook"></a>

### Merge users by facebook

**Method:** websocket

**Endpoint:** user:mergeByFacebook

**Request:** 

<pre>
{
    "data": {
        "targetUser": string
        "facebookToken": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-user-is-not-new"></a>

### Set user is not new

**Method:** websocket

**Endpoint:** user:setUserIsNotNew

**Description:** Client should call this endpoint once user entered application for the first time.

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="send-user-email-verification-token"></a>

### Send user email verification token

**Method:** websocket

**Endpoint:** user:sendUserEmailVerificationToken

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-user-params"></a>

### Get user params

**Method:** websocket

**Endpoint:** user:getUserParams

**Request:** 

<pre>
{
    "data": {
        "targetUser": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "params": map[string]{ custom structure }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-user-params"></a>

### Set user params

**Method:** websocket

**Endpoint:** user:setUserParams

**Request:** 

<pre>
{
    "data": {
        "userParams": map[string]{ custom structure }
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-social-accounts-linked-to-user"></a>

### Get social accounts linked to user

**Method:** websocket

**Endpoint:** user:getLinkedSocialAccounts

**Description:** Api returns list of social accounts linked to user.

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "socialAccounts": [{
            "kind": string <span color="#1b1ef7"> // roomful/google/apple/facebook/epam/verus/merkos302</span>
            "socialId": string <span color="#1b1ef7"> // social account unique identifier</span>
            "identityName": string <span color="#1b1ef7"> // Verus identity name</span>
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-social-accounts-linked-to-user-deprecated"></a>

### Get social accounts linked to user: deprecated

**Method:** websocket

**Endpoint:** user:getSocialAccounts

**<span color="red">DEPRECATED</span>** 

**Description:** Api returns list of social accounts connected to user.

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "socialAccounts": [{
            "kind": string <span color="#1b1ef7"> // roomful/google/apple/facebook/epam/verus/merkos302</span>
            "socialId": string <span color="#1b1ef7"> // social account unique identifier</span>
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="unlink-social-account-from-user"></a>

### Unlink social account from user

**Method:** websocket

**Endpoint:** user:unlinkSocialAccount

**Description:** Api unlinks social account.

**Request:** 

<pre>
{
    "data": {
        "socialKind": string <span color="#1b1ef7"> // google/facebook/apple/verus/merkos302</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="list-linked-persona-accounts"></a>

### List linked persona accounts

**Method:** websocket

**Endpoint:** user:listLinkedPersonaAccounts

**Description:** Api returns list of social accounts linked to user.

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "linkedAccounts": [{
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
            "identityType": int <span color="#1b1ef7"> // 0 - Not Assigned, 1 - SSID, 2 - VSSID</span>
            "identityName": string <span color="#1b1ef7"> // Verus identity name</span>
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="disable-user"></a>

### Disable user

**Method:** websocket

**Endpoint:** user:disable

**Description:** Api changes user status to non-active. Disabled users cannot log in to the system, and they are ignored during the search.

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="get-data-for-socket-switch"></a>

### Get data for socket switch

**Method:** websocket

**Endpoint:** user:getDataForSocketSwitch

**Description:** API returns the data that is required for a socket switch. It is recommended to create a new socket connection when switching a network or an account (instead of ```network:switch```).

If user wants to change a network, api checks if user is allowed in the network.

If user wants to switch a persona account, api creates a new sessionId for the account.

If user wants to switch to a network with a new session, the ```requestNewSessionId``` parameter should be provided.

**Request:** 

<pre>
{
    "data": {
        "accountId": string
        "networkId": string
        "requestNewSessionId": bool
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "accountId": string
        "networkId": string
        "newSessionId": string <span color="#1b1ef7"> // session token (credential)</span>
        "newSessionRef": string <span color="#1b1ef7"> // session reference (not a credential)</span>
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="init-user-pub-sub-channel"></a>

### Init user pub sub channel

**Method:** websocket

**Endpoint:** user:initPubSubChannel

**Description:** Api creates channel that could be used by different user sockets to communicate with each other, and subscribes current socket to it.

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "channelId": string
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="subscribe-to-user-pub-sub-channel"></a>

### Subscribe to user pub sub channel

**Method:** websocket

**Endpoint:** user:subscribeToPubSubChannel

**Description:** Api subscribes socket to channel that could be used by different user sockets to communicate with each other.

**Request:** 

<pre>
{
    "data": {
        "channelId": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="send-to-user-pub-sub-channel"></a>

### Send to user pub sub channel

**Method:** websocket

**Endpoint:** user:sendToPubSubChannel

**Description:** Api sends data to pub-sub channel. Other user sockets, that are subscribed to the channel, will receive this data.

**Request:** 

<pre>
{
    "data": {
        "channelId": string
        "channelData": { custom structure }
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-user-z-address"></a>

### Set user z address

**Method:** websocket

**Endpoint:** user:setZAddress

**Request:** 

<pre>
{
    "data": {
        "zAddress": string <span color="#1b1ef7"> // zAddress for E2EE messaging</span>
        "title": string <span color="#1b1ef7"> // client title for provided zAddress</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="list-user-z-addresses"></a>

### List user z addresses

**Method:** websocket

**Endpoint:** user:listZAddresses

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "zAddresses": [{
            "userId": string
            "zAddress": string
            "title": string
            "created": timestamp
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="cleanup-user-identity-custody-by-admin"></a>

### Cleanup user identity custody by admin

**Method:** websocket

**Endpoint:** user:cleanupIdentityCustodyByAdmin

**Description:** Resets a user's identity custody state (Verus identity ownership) back to NotSet. Api is available only for system admins, for testing purposes (e.g. re-running Verus login/provisioning flows against the same test account).

**Request:** 

<pre>
{
    "data": {
        "userId": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="create-badge"></a>

### Create badge

**Method:** websocket

**Endpoint:** user:createBadge

**Request:** 

<pre>
{
    "data": {
        "networkId": string <span color="#1b1ef7"> // network to which badge belongs; use 'all' for global badges</span>
        "badgeName": string
        "badgeDescription": string
        "thumbnailId": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "badge": {
            "networkId": string <span color="#1b1ef7"> // specific network id or 'all' for all networks</span>
            "badgeId": string
            "badgeName": string
            "badgeDescription": string
            "thumbnailId": string
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="delete-badge"></a>

### Delete badge

**Method:** websocket

**Endpoint:** user:deleteBadge

**Request:** 

<pre>
{
    "data": {
        "badgeId": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="update-badge"></a>

### Update badge

**Method:** websocket

**Endpoint:** user:updateBadge

**Request:** 

<pre>
{
    "data": {
        "badgeId": string
        "badgeName": string
        "badgeDescription": string
        "thumbnailId": string
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "badge": {
            "networkId": string <span color="#1b1ef7"> // specific network id or 'all' for all networks</span>
            "badgeId": string
            "badgeName": string
            "badgeDescription": string
            "thumbnailId": string
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="list-badges"></a>

### List badges

**Method:** websocket

**Endpoint:** user:listBadges

**Request:** 

<pre>
{ empty }
</pre>

**Response:** 

<pre>
{
    "data": {
        "badges": [{
            "networkId": string <span color="#1b1ef7"> // specific network id or 'all' for all networks</span>
            "badgeId": string
            "badgeName": string
            "badgeDescription": string
            "thumbnailId": string
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="list-badges-assigned-to-user"></a>

### List badges assigned to user

**Method:** websocket

**Endpoint:** user:listBadgesAssignedToUser

**Request:** 

<pre>
{
    "data": {
        "targetUser": string
        "networkId": string <span color="#1b1ef7"> // network to which badge belongs; use 'all' to fetch all badges</span>
    }
    "event": { "id": string, "date": timestamp }
}
</pre>

**Response:** 

<pre>
{
    "data": {
        "badges": [{
            "userId": string
            "added": timestamp
            "networkId": string <span color="#1b1ef7"> // specific network id or 'all' for all networks</span>
            "badgeId": string
            "badgeName": string
            "badgeDescription": string
            "thumbnailId": string
        }]
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-updated-event"></a>

### User updated event

**Event:** user:update

**Data:** 

<pre>
{
    "data": {
        "user": {
            "id": string
            "created": timestamp
            "updated": timestamp
            "companyName": string <span color="#1b1ef7"> // name of company that user represents</span>
            "companyTitle": string <span color="#1b1ef7"> // user title in the company</span>
            "firstName": string
            "lastName": string
            "birthday": string
            "hometown": string
            "education": string
            "zipCode": string
            "description": string
            "linkUrl": string
            "privacyMode": int <span color="#1b1ef7"> // 0 - Default, 1 - Incognito</span>
            "avatar": string <span color="#1b1ef7"> // url or resource id</span>
            "avatar3D": { <span color="#1b1ef7"> // asset of user 3D avatar</span>
                "assetId": string
                "assetSkins": map[string]string <span color="#1b1ef7"> // map of selected skins per variants</span>
                "avatarResourceId": string <span color="#1b1ef7"> // resource id (in case of avatar uploaded to user3DAvatar belonging)</span>
                "avatarUrl": string <span color="#1b1ef7"> // url to gbl file (Ready Player Me)</span>
                "avatarUserId": string <span color="#1b1ef7"> // user id for session recovery (Ready Player Me)</span>
            }
            "params": map[string]{ custom structure } <span color="#1b1ef7"> // custom user parameters, for example link to Zoom conference</span>
            "identityType": int <span color="#1b1ef7"> // 0 - Not Assigned, 1 - SSID, 2 - VSSID</span>
            "identityName": string <span color="#1b1ef7"> // Verus identity name</span>
            "identityCustody": int <span color="#1b1ef7"> // 0 - Not Set, 1 - Self Sovereign (wallet-owned VerusID), 2 - Shared Custody (ValuLight dual-owned identity)</span>
            "zAddress": string <span color="#1b1ef7"> // z-address of user, generated by client application using Verus scoped root key</span>
            "publicRoomCount": int
            "contactCount": int
            "pendingContactCount": int
            "newInvitationsCount": int
            "pendingRequestCount": int
            "newNotificationsCount": int
            "idealMatchCount": int
            "communityCount": int <span color="#1b1ef7"> // number of communities the user participates in, within the current network</span>
            "followersCount": int
            "isDisabled": bool
            "isNew": bool
            "email": string
            "emailVerified": bool
            "phoneNumber": string
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-settings-updated-event"></a>

### User settings updated event

**Event:** user:settingsUpdated

**Data:** 

<pre>
{
    "data": {
        "email": {
            "ignoreNewTextchatMessage": bool
        }
        "navigation": {
            "navigationMode": int
            "verticalSensitivity": float
            "horizontalSensitivity": float
            "joystickSettings": int
            "helperButtonAppearance": int
        }
        "objectCollision": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-avatar-updated-event"></a>

### User avatar updated event

**Event:** user:avatarUpdated

**Data:** 

<pre>
{
    "data": {
        "avatar": string
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="on-user-linked-to-social-account"></a>

### On user linked to social account

**Event:** user:linkedToSocialAccount

**Data:** 

<pre>
{
    "data": {
        "kind": string <span color="#1b1ef7"> // roomful/google/apple/facebook/epam/verus/merkos302</span>
        "socialId": string <span color="#1b1ef7"> // social account unique identifier</span>
        "identityName": string <span color="#1b1ef7"> // Verus identity name</span>
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="on-user-unlinked-from-social-account"></a>

### On user unlinked from social account

**Event:** user:unlinkedFromSocialAccount

**Data:** 

<pre>
{
    "data": {
        "kind": string <span color="#1b1ef7"> // roomful/google/apple/facebook/epam/verus/merkos302</span>
        "socialId": string <span color="#1b1ef7"> // social account unique identifier</span>
        "identityName": string <span color="#1b1ef7"> // Verus identity name</span>
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-public-room-count-updated-event"></a>

### User public room count updated event

**Event:** user:publicRoomCountUpdated

**Data:** 

<pre>
{
    "data": {
        "publicRoomCount": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-contact-count-updated-event"></a>

### User contact count updated event

**Event:** user:contactCountUpdated

**Data:** 

<pre>
{
    "data": {
        "contactCount": int
        "pendingContactCount": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-new-invitations-count-updated-event"></a>

### User new invitations count updated event

**Event:** user:newInvitationsCountUpdated

**Data:** 

<pre>
{
    "data": {
        "newInvitationsCount": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-pending-request-count-updated-event"></a>

### User pending request count updated event

**Event:** user:pendingRequestCountUpdated

**Data:** 

<pre>
{
    "data": {
        "pendingRequestCount": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-new-notifications-count-updated-event"></a>

### User new notifications count updated event

**Event:** user:newNotificationsCountUpdated

**Data:** 

<pre>
{
    "data": {
        "newNotificationsCount": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-ideal-match-count-updated-event"></a>

### User ideal match count updated event

**Event:** user:idealMatchCountUpdated

**Data:** 

<pre>
{
    "data": {
        "idealMatchCount": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-community-count-updated-event"></a>

### User community count updated event

**Event:** user:communityCountUpdated

**Data:** 

<pre>
{
    "data": {
        "communityCount": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-followers-count-updated-event"></a>

### User followers count updated event

**Event:** user:followersCountUpdated

**Data:** 

<pre>
{
    "data": {
        "followersCount": int
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="user-avatar-3-d-changed-event"></a>

### User avatar 3 d changed event

**Event:** user:avatar3DChanged

**Data:** 

<pre>
{
    "data": {
        "userId": string
        "avatar3D": {
            "assetId": string
            "assetSkins": map[string]string <span color="#1b1ef7"> // map of selected skins per variants</span>
            "avatarResourceId": string <span color="#1b1ef7"> // resource id (in case of avatar uploaded to user3DAvatar belonging)</span>
            "avatarUrl": string <span color="#1b1ef7"> // url to gbl file (Ready Player Me)</span>
            "avatarUserId": string <span color="#1b1ef7"> // user id for session recovery (Ready Player Me)</span>
        }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="socket-switch-event"></a>

### Socket switch event

**Event:** user:socketSwitchEvent

**Description:** Api sends event to user sockets with the same sessionId as current socket. Event is being sent when one of users' session sockets decides switch socket in order to change account or network (and receive new sessionId).

**Data:** 

<pre>
{
    "data": {
        "accountId": string
        "networkId": string
        "newSessionId": string <span color="#1b1ef7"> // session token (credential)</span>
        "newSessionRef": string <span color="#1b1ef7"> // session reference (not a credential)</span>
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="on-user-pub-sub-channel-event"></a>

### On user pub sub channel event

**Event:** user:onPubSubChannelEvent

**Description:** Api sends event to user sockets subscribed to channel (except initiator socket).

**Data:** 

<pre>
{
    "data": {
        "channelId": string
        "channelData": { custom structure }
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

<br>

<a name="set-route-for-user-socket"></a>

### Set route for user socket

**Event:** user:setSocketRoute

**Description:** Event contains route, that should be used by client to switch context.

**Data:** 

<pre>
{
    "data": {
        "route": string
    }
    "error": { "status": bool, "code": int, "message": string }
}
</pre>

