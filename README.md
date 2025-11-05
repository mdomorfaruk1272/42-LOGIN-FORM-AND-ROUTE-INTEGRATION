# 42-5 create new user and handle error message

## firebase -> auth() -> createUserWithEmailAndPassword() method is used to create new user with email and password. 1st param is email and second param is password. And this method return an promise.

### ==> firebase.auth().createUserWithEmailAndPassword(email, password).then(res => {console.log(res)}).catch(error => console.log(error));