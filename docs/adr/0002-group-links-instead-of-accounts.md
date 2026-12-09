# Group links instead of accounts

Potluck has no sign-in. Each group has a secret group link, and anyone who has it can see and change that group: its members, expenses and payments. We chose this over accounts so a friend can join a group without signing up, and so the stack needs no auth provider. The cost is that the link alone guards the money, so a leaked link lets a stranger edit the group, and adding accounts later means working out who owns the groups that already exist.
