
# Notebook Contents that Need Update

## Day2-M2-L3-PythonPostgreSQLSolution-Cell2,6,7
### Issue:  
host url for database should be updated to the current one:

`connection = psycopg2.connect(database = 'dsa_ro', 
                              user = 'dsa_ro_user', 
                              host = 'dbase',
                              password = 'readonly')`

### Solution :  

`connection = psycopg2.connect(database = 'dsa_ro', 
                              user = 'dsa_ro_user', 
                              host = 'pgsql.dsa.lan',
                              password = 'readonly')`

 



#  DVDrental  not accessible

## Day1 PostgreSQLSolution Cell 1 Day2 JoinsPt1Solution & StatsSolution   Day3_Lab_Solutions 

### Err Msg

The sql extension is already loaded. To reload it, use:
  %reload_ext sql
(psycopg2.OperationalError) FATAL:  no pg_hba.conf entry for host "172.17.5.9", user "dsa_ro_user", database "dvdrental", SSL off

(Background on this error at: http://sqlalche.me/e/e3q8)
Connection info needed in SQLAlchemy format, example:
               postgresql://username:password@hostname/dbname
               or an existing connection: dict_keys([])

### A little diagnostic information

Not sure if it is helpful for admin

%%sql

`SELECT datacl FROM pg_database WHERE datname='dvdrental' OR datname='dsa_ro';` 


datname	datacl
dvdrental	{scottgs=CTc/scottgs,=Tc/scottgs,dsa_ro_user=c/scottgs}
dsa_ro	{postgres=CTc/postgres,=Tc/postgres,dsa_rw_user=CTc/postgres,dsa_ro_user=c/postgres}


# Query Syntax
## Day1-L1-M3-Cell3&4 (if direct copy paste from curate)
### Err Msg
dsa_ro-> \\\\d util_us_states
Invalid command \. Try \? for help.
### Solution
dsa_ro-> \d util_us_states

                       Table "public.util_us_states"
      Column       |         Type          | Collation | Nullable | Default
-------------------+-----------------------+-----------+----------+---------
 state_alpha_code  | character(2)          |           | not null |
 state_number_code | smallint              |           |          |
 state_name        | character varying(50) |           |          |
Indexes:
    "util_us_states_pkey" PRIMARY KEY, btree (state_alpha_code)
    "util_us_states_state_number_code" btree (state_number_code)
