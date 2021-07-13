# Routes
Lists of all routes exists in the server side with descriptions\
Here is the format used to describe each routes:

_Route:_\
_Input Body:_\
_Public/Protected:_\
_Description:_\
_Output Body:_

Currently Routes are divided into these sections below:
<ul>
<li>

[User Routes](#User-Routes)
<li>

[Content Routes](#Contents-Routes)
<li>

[NOTIF Routes](#NOTIF-Routes)

<li>

[MISC Routes](#MISC-Routes)
</ul>

## User Routes
***
_Route:_ /user/postUser\
_Input Body:_ {\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"email": email,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"fName": fName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"lName": lName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uName": uName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"bio": "",\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"bioLink": "",\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"avatar": "",\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"numViews":numViews,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"numKredits": numKredits,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"following": [],\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"followers": [],\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"subscribing": [],\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"subscribers": []\
}\
_Public/Protected:_ Protected\
_Description:_ Adds a new user in the MongoDB. Adds a Welcome notification on the user notification database.\
_Output Body:_ Returns 200 on success, otherwise returns error
***
_Route:_ /user/getUser\
_Query Params:_ { "uid": uid,}\
_Public/Protected:_ Public\
_Description:_ Gets the user data from MongoDB\
_Output Body:_ {\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"email": email,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"fName": fName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"lName": lName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uName": uName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"bio": "",\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"bioLink": "",\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"avatar": "",\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"numViews":numViews,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"numKredits": numKredits,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"following": [],\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"followers": [],\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"subscribing": [],\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"subscribers": []\
}
***
_Route:_ /user/doesUserExists\
_Input Body:_ { "email": email}\
_Public/Protected:_ Public\
_Description:_ Checks if user with specified email exists\
_Output Body:_ { “status”: “UserExists or UserDoesNotExists”}\
***
_Route:_ /user/listUsers\
_Input Body:_\
_Public/Protected:_ Public\
_Description:_ Lists all Users\
_Output Body:_ Sends a JSON file with all users and their info
***
_Route:_ /user/UploadAvatar\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"path": path,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"file": ImageFile,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"record": null,
}
_Public/Protected:_ Protected\
_Description:_ Uploads the given imagefile to AWS and updates the avatar link on MongoDB for the user\
_Output Body:_ Sends status 200 if successfull otherwise status 300 with error.
***

_Route:_ /user/doesUsernameExist\
_Input Body:_ {"uName": uName}\
_Public/Protected:_ Public\
_Description:_ Checks if any user with specified username exists\
_Output Body:_ Sends "status": "UsernameDoesNotExist" or "status": "UsernameExists" or Error
***

_Route:_ /user/updateUsername\
_Input Body:_ {"uid": uid, "uName": uName}\
_Public/Protected:_ Protected\
_Description:_ Updates the username with given username for the specified user on MongoDB\
_Output Body:_ Sends status 200 on success otherwise sends errors.
***

_Route:_ /user/userFollowsUser\
_Input Body:_ {"uid1": uid1, "uid2":uid2}\
_Public/Protected:_ Protected\
_Description:_ User with Uid1 following lists appended with Uid2 and Uid2 Followers lists is appended with Uid1.\
_Output Body:_ { "status": "FollowSuccessful" } or error
***
_Route:_ /user/userUnFollowsUser\
_Input Body:_ {"uid1": uid1, "uid2":uid2}\
_Public/Protected:_ Protected\
_Description:_ User with Uid2 is removed from UID1's following lists  and Uid1 is removed from UID2's Followers lists \
_Output Body:_ { "status": "UnFollowSuccessful" } or error
***
_Route:_ /user/updateOne\
_Input Body:_ {"uid": uid, "Changing Parameter":Changed Value}\
_Public/Protected:_ Protected\
_Description:_ The changed parameter is changed with the changed Value for user with specified uid on MongoDB \
_Output Body:_ { "status": "200" } or error
***
## Contents Routes
***

_Route:_ content/uploadImage\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"path": path,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"avatar": avatarLink,
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uName": UName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"title": title,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"file": ImageFile,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"record": null,
}\
_Public/Protected:_ Protected\
_Description:_ Uploads the Image on AWS. Creates a new Image Content on MongoDB with specified uid,pid and  generated AWS link of the picture.\
_Output Body:_ { "status": "200" } or error
***
_Route:_ content/uploadKlip\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"path": path,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"avatar": avatarLink,
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uName": UName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"title": title,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"file": ImageFile,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"record": null,
}\
_Public/Protected:_ Protected\
_Description:_ Uploads the video on AWS. Creates a new Image Content on MongoDB with specified uid,pid and generated AWS link of the video.\
_Output Body:_ { "status": "200" } or error
***
_Route:_ content/listContentMongo\
_Input Body:_{\
_Public/Protected:_ Protected\
_Description:_ sends a list of all contents stored on MongoDB
_Output Body:_ JSON file with lists of Contents

***
_Route:_ content/addTextContent\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"avatar": avatarLink,
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uName": UName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"title": title,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"body": body,\

}\
_Public/Protected:_ Protected\
_Description:_ Creates a new Text Content for the user with specified body and title\
_Output Body:_ { "status": "200" } or error
***
_Route:_ content/addPollContent\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"avatar": avatarLink,
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uName": UName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"title": title,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"options": body,\

}\
_Public/Protected:_ Protected\
_Description:_ Creates a new Poll Content for the user with specified options and title\
_Output Body:_ sends the result
***
_Route:_ content/voteOnPoll\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"valVoted": value,\

}\
_Public/Protected:_ Protected\
_Description:_ Increments the option of the Poll post with specified pid\
_Output Body:_ sends the result

***
_Route:_ content/addComment\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid":uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uName": currentUser.uName,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"avatarLink": currentUser.avatarLink,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"comm": comm,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"time": time,

}\
_Public/Protected:_ Protected\
_Description:_ Appends the comment for the specified PID on MongoDB\
_Output Body:_ { "status": "CommentAddedSuccessfully" } or Error
***
_Route:_ content/likeContent\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
}\
_Public/Protected:_ Protected\
_Description:_ Increments the like value of the content\
_Output Body:_ { "status": "LikeSuccessful" } or Error
***
_Route:_ content/unLikeContent\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
}\
_Public/Protected:_ Protected\
_Description:_ Decrements the like value of the content\
_Output Body:_ { "status": "UnLikeSuccessful" } or Error
***
_Route:_ content/getUserContent\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
}\
_Public/Protected:_ Public\
_Description:_ Returns all contents from the UID\
_Output Body:_ Returns JSON file of all contents by the user
***
_Route:_ content/deleteContent\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"thumb": thumb,\
}\
_Public/Protected:_ Protected\
_Description:_ Deletes the conent from AWS and mongodb\
_Output Body:_ { "status": "DeleteSuccessful" } or error
***
_Route:_ content/PostViewed\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": uid,\
}\
_Public/Protected:_ Public\
_Description:_ Increments the number of views on MongoDB\
_Output Body:_ { "status": "ViewAdded" } or error
***
_Route:_ content/uploadThumbnail\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"path": path,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pid": pid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"file": ImageFile,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"record": null,
}\
_Public/Protected:_ Protected\
_Description:_ Uploads the thumbnail image to AWS and link is stored on MongoDB\
_Output Body:_ { "status": "200" } or error
***
## NOTIF Routes

***
_Route:_ notif/addNotification\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"newText": text,\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"sentVal": sentVal,

}\
_Public/Protected:_ Protected\
_Description:_ Adds a new notification with the specified params\
_Output Body:_ { "status": "200" } or error

***
_Route:_ notif/getNotification\
_Input Body:_{\
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"uid": uid,\
}\
_Public/Protected:_ Protected\
_Description:_ Sends all notification stored for the user with specified uid\
_Output Body:_ { "status": "200" } with all notifications or error
***
## MISC Routes

