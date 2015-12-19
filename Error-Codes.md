## Auth Controller

`00001`: Error creating user account
```js
console.log("There was an error creating the user account on the database.");
console.log("Error = " + err);
console.log("Error Code: 00001");
res.serverError();
```

`00002`: Error logging in user after account creation
```js
console.log("There was an error when trying to login the user after the account was just created.");
console.log("Error = " + err);
console.log("Error Code: 00002");
res.serverError();
```

`00003`: Error logging in the user
```js
console.log("user = " + user);
console.log("err = " + err);
console.log("info = ");
console.log(info);
console.log("Error Code: 00003");
res.serverError();
res.send({
    success: false,
    user: undefined,
    error: true,
    errorMessage: "This user does not exist or there was some sort of error.",
    info: info,
    status: 500
});
```

`00004`: Error logging in the user after `00003`
```js
console.log("There was an error logging in the user.");
console.log("Error = " + err);
console.log("Error Code 00004");
console.log(user);
res.serverError();
```

## Enumerate Controller
### `new: function(req, res)`
`00005`: Error creating the enumerate type.
```js
console.log("There was an error creating the enumerate.");
console.log("Error = " + err);
console.log("Error Code: 00005");
```

## Story Controller
`00006`: Error finding the user on the database
```js
console.log("There was an error finding the user.");
console.log("Error = " + err);
console.log("Error Code: 00006");
res.serverError();
```

`00007`: Error creating the story
```js
console.log("There was an error creating the story.");
console.log("Error = " + err);
console.log("Error Code: 00007");
res.serverError();
```

`00008`: Error saving the user after updating the stories authored list
```js
console.log("There was an error saving the user after adding the new story.");
console.log("Error = " + err);
console.log("Error Code: 00008");
res.serverError();
```

### `edit: function(req, res)`
`00009`: Error looking up the story
```js
console.log("There was an error looking up the story.");
console.log("Error = " + err);
console.log("Error Code: 00009");
res.serverError();
```

`00010`: Error saving story after edits
```js
console.log("There was an error saving the story after edits.");
console.log("Error = " + err);
console.log("Error Code: 00010");
res.serverError();
```
### `delete: function(req, res)`

`00011`: Error deleting the story
```js
console.log("There was an error deleting the story.");
console.log("Error = " + err);
console.log("Error Code: 00011");
res.serverError();
```

`00012`: Error finding enumerate
```js
console.log("There was an error finding enumerate.");
console.log("Error = " + err);
console.log("Error Code: 00012");
res.serverError();
```

`00013`: Error saving enumerate after story list updates
```js
console.log("There was an error saving enumerate after updating the story list.");
console.log("Error = " + err);
console.log("Error Code: 00013");
res.serverError();
```
`00014`: Error saving the user after storiesAuthored list updates
```js
console.log("There was an error saving the user after updating the stories authored list.");
console.log("Error = " + err);
console.log("Error Code: 00014");
res.serverError();
```
## User Controller
### `addFollower: function(req, res)`
`00006`: Error finding the user on the database
```js
console.log("There was an error finding the user.");
console.log("Error = " + err);
console.log("Error Code: 00006");
res.serverError();
```

`00015`: Error updating user follower information
```js
console.log("There was an error updating the user after adding a follower.");
console.log("Error = " + err);
console.log("Error Code: 00015");
res.serverError();
```

### `updateProfileStyling: function(req, res)`
`00006`: Error finding the user on the database
```js
console.log("There was an error finding the user.");
console.log("Error = " + err);
console.log("Error Code: 00006");
res.serverError();
```

`00016`: Error updating user profile stying information
```js
console.log("There was an error updating the user profile styling.");
console.log("Error = " + err);
console.log("Error Code: 00016");
res.serverError();
```

### `newsFeed: function(req, res)`
`00012`: Error finding enumerate
```js
console.log("There was an error finding enumerate.");
console.log("Error = " + err);
console.log("Error Code: 00012");
res.serverError();
```

## Comment Controller
### `new: function(req, res)`
`00013`: Error creating new comment
```js
console.log("There was an error creating the new comment for the story.");
console.log("Error = " + err);
console.log("Error Code: 00013");
```
`00014`: Error finding the story
```js
console.log("There was an error finding the story.");
console.log("Error = " + err);
console.log("Error Code: 00014");
res.serverError();
```

`00015`: Error saving story after new comment added
```js
console.log("There was an error saving the story after adding comments.");
console.log("Error = " + err);
console.log("Error Code: 00015");
res.serverError();
```

`00017`: Error saving the user after new commentId was added
```js
console.log("There was an error updating the user after adding a comment.");
console.log("Error = " + err);
console.log("Error Code: 00017");
res.serverError();
```
### `edit: function(req, res)`

`00016`: Error finding the comment
```js
console.log("There was an error finding the comment.");
console.log("Error = " + err);
console.log("Error Code: 00016");
res.serverError();
```
### `delete: function(req, res)`
`00018`: Error destroying the comment
```js
console.log("There was an error deleting the comment.");
console.log("Error = " + err);
console.log("Error Code: 00018");
res.serverError();
```

`00019`: Error updaing user information after splicing comment
```js
console.log("There was an error saving the user after splicing the comment.");
console.log("Error = " + err);
console.log("Error Code: 00019");
res.serverError();
```

`00020`: Error finding the story associated with the comment
```js
console.log("There was an error getting the current story from story association.");
console.log("Error = " + err);
console.log("Error Code: 00020");
res.serverError();
```

`00021`: Error saving the story after splicing the comment.
```js
console.log("There was an error saving the story after splcing a comment.");
console.log("Error = " + err);
console.log("Error Code: 00021");
res.serverError();
```