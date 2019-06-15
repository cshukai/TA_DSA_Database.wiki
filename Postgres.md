# Syntax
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
