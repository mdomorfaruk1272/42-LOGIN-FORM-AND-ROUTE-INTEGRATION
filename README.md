# 42-6 toggle sign in and sign up form

## firebase -> auth() -> signInWithEmailAndPassword() method is used to sign in user. 1st param is email and 2nd param is password. this function also return a promise with user information.

### => firebase.auth().signInWithEmailAndPassword(email, password).then(res => console.log(res)).catch(error => console.log(error));