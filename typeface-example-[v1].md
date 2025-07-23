interface User {
  id: number;
  name: string;
}

// This function's "contract" is clear: it needs a User object.
function welcomeUser(user: User) {
  console.log(`Welcome, ${user.name}!`);
}

// TypeScript will throw an error here because 'username' is not 'name'.
welcomeUser({ id: 1, username: 'Alex' });