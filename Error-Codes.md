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
