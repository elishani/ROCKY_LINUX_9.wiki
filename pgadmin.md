Query to kill idle connections, which are not active.

SELECT pg_terminate_backend(pid) 
FROM pg_stat_activity 
where datname in (<put dbname over here>') 
  and state = 'idle';