# Database Content 

## Day3_Lab_Solutions Cell 5:

### Issue: table doesn't exist

`%%sql
SELECT COUNT(*)
FROM (
    SELECT actor_id, COUNT(*)
    FROM film_actor
    GROUP BY actor_id
    HAVING COUNT(*) > 35
    ) as rent_counts;
`

* postgres://dsa_ro_user:***@pgsql.dsa.lan/dsa_ro
(psycopg2.errors.UndefinedTable) relation "film_actor" does not exist
LINE 4:     FROM film_actor
                 ^

[SQL: SELECT COUNT(*)
FROM (
    SELECT actor_id, COUNT(*)
    FROM film_actor
    GROUP BY actor_id
    HAVING COUNT(*) > 35
    ) as rent_counts;]
(Background on this error at: http://sqlalche.me/e/f405)

 ## Day3_Lab_Solutions Cell 6 :

### Issue: 

table 'rental ' doesn't exisit 




`
SELECT * FROM rental;

SELECT COUNT(*)
FROM rental
INNER JOIN (
        SELECT
            SUM(return_date - rental_date) as rental_time,
            MAX(return_date-rental_date), customer_id
        , COUNT(*) as cnt
        FROM rental 
        GROUP BY customer_id 
        HAVING SUM(return_date - rental_date) > '170 days'::interval
    ) as top_renters
USING (customer_id)
;

`


* postgres://dsa_ro_user:***@pgsql.dsa.lan/dsa_ro
(psycopg2.errors.UndefinedTable) relation "rental" does not exist
LINE 1: SELECT * FROM rental;
                      ^

[SQL: SELECT * FROM rental;]
(Background on this error at: http://sqlalche.me/e/f405)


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

 



# psql & python interface
## connection:
### issue:
1. This one liner worked eariler but not now

sc724@jupyter-sc724:~/jupyter$ psql -U dsa_ro_user -h pgsql.dsa.lan

psql: FATAL:  no pg_hba.conf entry for host "172.17.5.9", user "dsa_ro_user", database "dsa_ro_user", SSLoff


2.  Day2 JoinsPt1Solution & StatsSolution

%load_ext sql
%sql postgres://dsa_ro_user:readonly@pgsql.dsa.lan/dvdrental
%load_ext sql
%sql postgres://dsa_ro_user:readonly@pgsql.dsa.lan/dvdrental
(psycopg2.OperationalError) FATAL:  no pg_hba.conf entry for host "172.17.5.9", user "dsa_ro_user", database "dvdrental", SSL off

(Background on this error at: http://sqlalche.me/e/e3q8)
Connection info needed in SQLAlchemy format, example:
               postgresql://username:password@hostname/dbname
               or an existing connection: dict_keys([])

3. Day1 PostgreSQLSolution Cell 1

Connection :  

The sql extension is already loaded. To reload it, use:
  %reload_ext sql
(psycopg2.OperationalError) FATAL:  no pg_hba.conf entry for host "172.17.5.9", user "dsa_ro_user", database "dvdrental", SSL off

(Background on this error at: http://sqlalche.me/e/e3q8)
Connection info needed in SQLAlchemy format, example:
               postgresql://username:password@hostname/dbname
               or an existing connection: dict_keys([])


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
