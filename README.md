# 42-7 Update user name and other information to firebase

## firebase -> auth() -> currentUser object is used to get the current logged in user.

### currentUser -> updateProfile() method is used to update the current user profile. this method has one param is an object that object has all the update information of user. this method return a promise without any information about user or anything.

### ==> const user = firebase.auth().currentUser;
### ==> user.updateProfile({displayName: name}).than(() => {// code will be run if the profile is update}).catch((error) => { // run it if any error held})