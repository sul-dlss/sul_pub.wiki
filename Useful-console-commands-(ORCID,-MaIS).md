## See if services are running

```
Mais.working?
=> true
Orcid.workjing?
=> true
```

## Fetch all users from MaIS who have integrated with SUNET

```
users = Mais.client.fetch_orcid_users;
users.size
=> 11
sunets = users.map {|user| user.sunetid}
# an array of sunets

# determine how many have authorized write vs read; assumes that a connection implies read scope
scopes = {read: users.size, write: 0}
users.each {|user| scopes[:write] += 1 if user.scope.include? "/activities/update"};
scopes
=> {:read=>915, :write=>203}
```


