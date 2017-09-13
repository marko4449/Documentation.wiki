# Group policy

## disabling cmd

1. Server manager next access group policy management
2. Select the desired domain and right click -> create GPO -> $policyname
3. Edit $policyname ->  User configuration -> Policies -> Administrative -> click on System -> Prevent access to CMD -> enable (dont disable it sten fucked up man...)
4. Add users to the group policy
5. cmd gpupdate /force

