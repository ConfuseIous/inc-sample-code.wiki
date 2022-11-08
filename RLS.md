# RLS
RLS is a feature for us to define security on a row level. 

## The fundamental idea
Fundamentally, they are just **rules** that restrict which __row__ from a table a user can access. 

First, we need to opt in to RLS for the table we want to use RLS on.
```sql
alter table users
  enable row level security
```

Then, for each action, we can specify the condition for the user to query or mutate the row.

### Example 1 - Querying the row
```sql
create policy "Users can select their own account"
    on users for select
    to authenticated
    using ( uid() = id )
;
```
This policy is applied to the action, `select`.

In this policy, we are __ONLY EXPOSING__ records from the `users` table that satisfies the condition, `uid() = id` (Note here, `uid()` is a postgres function provided by supabase and `id` is a column in the `users` table). Essentially, we are saying a user can have access to records where the user id matches with the id of the record.
Keep in mind, since we specified `to authenticated`, we are further restricting this policy to only allow this condition to pass if the user is authenticated.

Think of the keyword, `using` as what **existing rows is exposed to the user**.

### Example 2 - Mutations
```sql
create policy "Users can modify their own account"
    on users for update
    to authenticated
    using ( uid() = id )
    with check ( uid() = id AND username = 'clown' )
;
```
This policy is applied to the action, `update`.

In this policy, authenticated users can update rows that satisfy the condition, `uid() = id`, with the new record that satisfies the condition, `uid() = id AND username = 'clown'`. So we are saying, users can only update their own record, with the username `clown`.

Recall, the `using` keyword is used to EXPOSE what the user can access for the given action (in this case, `update`), while `with check` keyword is used to CONTROL what can be created/updated with.

(You can create policies using the dashboard UI which will probably be easier :))

Find out more about writing RLS for supabase here: https://supabase.com/docs/guides/auth/row-level-security

## Decoupling logic into a function
Postgres let's us create functions that we can reuse in queries and in RLS policies. You can treat these functions like JS functions put for PostgreSQL. 

An example of a postgres function is one that is provided to us by Supabase, `auth.uid()` which extracts the id of the user from a jwt.

If the RLS logic will be reused in multiple policies, you should create a function to handle it.

### Example 1
Throughout our app, there will be some RLS policies that conditionally restrict rows to admin users.

We can create a function to use in our policies like so:
```sql
CREATE OR REPLACE FUNCTION is_sysadmin(userid uuid)
RETURNS BOOLEAN
LANGUAGE SQL
AS $$
    SELECT (
        SELECT permissions FROM ums.users WHERE id = is_sysadmin.userid LIMIT 1
    ) = 1
$$;
```
Here, we are passing down a `userId` of type `uuid` as an argument. The function will check if the user is an admin (The implementation is not important). The function returns true if the passed in `userId` is a an admin.

Notice, `is_sysadmin.userid`, here, we are referencing the parameter `userid` from the function, `is_sysadmin`.

So in the policy, we can do something like:
```sql
create policy "Admin users can create companies"
    on users for insert
    to authenticated
    with check ( is_sysadmin(uid()) )
;
```

### Example 2
As an example, we can create 2 policies to let users to __update__ and __delete__ the same post, that is posted by a user of the same company.
```sql
create or replace function can_edit_post(employee_id uuid, post_id int8) 
returns boolean
language sql
as $$
    SELECT (
            SELECT e.company_id 
            FROM posts p
            INNER JOIN employees e 
            ON p.employee_id = e.id
            WHERE p.id = can_edit_post.post_id
            LIMIT 1
      ) = (
            SELECT e2.company_id
            FROM employees e2
            WHERE e2.id = can_edit_post.employee_id
            LIMIT 1
      )
$$
```

So we can use this function to create an RLS for updating and deleting posts like so:
```sql
create policy "Users from the same company as poster can update post"
    on posts for update
    to authenticated
    using ( is_sysadmin(uid(), id) )
    with check ( is_sysadmin(uid(), id) )
;
```

```sql
create policy "Users from the same company as poster can update post"
    on posts for delete
    to authenticated
    using ( is_sysadmin(uid(), id) )
;
```

## Provided Functions and Implementation
This section, we will provide a list of functions that is being used in the SIWMA project.

### is_sysadmin(userId uuid)
Checks if the user of `userId` is a sys admin.

```sql
CREATE OR REPLACE FUNCTION is_sysadmin(userid uuid)
RETURNS BOOLEAN
LANGUAGE SQL
AS $$
    SELECT (
        SELECT permissions FROM ums.users WHERE id = is_sysadmin.userid LIMIT 1
    ) = 1
$$;
```