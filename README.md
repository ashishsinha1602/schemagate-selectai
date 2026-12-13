# schemagate for Oracle Select AI

Select AI keeps writing the SQL. For each question, schemagate gives it the tables, joins and stored values that question needs.
schemagate runs as an **OCI Function** in your own tenancy. Select AI calls that function for every question, through the profile's semantic_source.
One OCI Resource Manager form installs the function and plugs it into your profile. Destroy removes it and puts your Select AI profile back as it was.


**Download:** [schemagate_oci_stack.zip](https://github.com/ashishsinha1602/schemagate-selectai/releases/latest/download/schemagate_oci_stack.zip) (latest release)

## What you need
- An Autonomous Database, 23ai or 26ai, and the password of its ADMIN user
- A Select AI profile, for example SALES_AI. None yet? The form makes one for you (step 3)
- An OCI user who may create functions, networks, buckets and policies in the compartment


## Install (about 5 minutes)
1. OCI console:  Developer Services > Resource Manager > Stacks > Create stack
2. Choose "My configuration", then ".zip file", and upload schemagate_oci_stack.zip
3. Next. Fill in four fields: the compartment, the database, the ADMIN password, and the Select AI profile:
   - **Have a profile:** type its name, for example SALES_AI.
   - **No profile yet:** type a new name, and under "Only if you have no Select AI profile yet" the schemas it may read
     (for example SH, HR) and, if not ADMIN, the database user who will ask the questions. The profile is made for you
     with OCI Generative AI and the database's own OCI identity: no API key.
4. Next, tick "Run apply", Create
5. When the job says SUCCEEDED, ask questions as the user who owns the profile:

```sql
EXEC DBMS_CLOUD_AI.SET_PROFILE('SALES_AI');
SELECT AI how many orders were shipped late last month;
SELECT AI showsql how many orders were shipped late last month;
```

   Or, in any tool, and always when you ask the same question again (see below):

```sql
SELECT DBMS_CLOUD_AI.GENERATE(prompt       => 'how many orders were shipped late last month',
                              profile_name => 'SALES_AI',
                              action       => 'showsql') FROM dual;
```

Follow-up questions work with Select AI's own conversations (DBMS_CLOUD_AI.CREATE_CONVERSATION, SET_CONVERSATION_ID).


## Compare with Select AI alone
Your profile as it was is kept as <profile>_ORIGINAL, for example SALES_AI_ORIGINAL.
Ask the same question with both profile names and compare the SQL.
Important: the database reuses the SQL of a SELECT AI statement it has seen before, also after SET_PROFILE, in a new session
and in a new conversation. Nothing is asked then, and a follow-up is answered with the old conversation's SQL. To repeat a
question, change its words, or use DBMS_CLOUD_AI.GENERATE as above, which asks every time.


## What is installed
- In OCI:  one function and its image in your own registry, a private network, a private bucket, one policy
- In the database:  a read-only user SCHEMAGATE_READER, and for your Select AI user two functions, one semantic source
  and one job that keeps the function ready
- The software comes from public PyPI as compiled packages:  schemagate, schemagate-select


## What it reads, and where that goes
- It reads tables, columns, comments, keys and the short lists of values in code columns (for example a status). No rows are kept.
- What it read stays in your tenancy: in the function's memory and in the private bucket.
- It can only read. Select AI and the AI model are the ones you use now. Follow-up questions are first written out in full
  with OCI Generative AI.


## Remove
On the stack's page: Destroy. Your profile gets its own settings back (a profile the form made is deleted); the function,
network, bucket, policy and database user are deleted. Then delete the stack.


## If something does not work
- The job stops with a plain sentence that says what is missing. Correct it and run Apply again: it continues.
- Slow answers, or ORA-20429: OCI Generative AI limits the calls per minute of a tenancy. Wait a minute, or ask Oracle for a
  higher limit.
- New or changed tables are picked up by themselves within a day.

## Licence

Copyright (c) 2026 Ashish Sinha, schemagate (Xdott, Inc.). All rights reserved. Proprietary: see [LICENSE](LICENSE). You may install and run it unmodified in your own Oracle Cloud tenancy; you may not copy, modify, redistribute or reverse engineer it. The packages it installs are compiled and are not open source.

Patent pending: US application 64/183,987.
