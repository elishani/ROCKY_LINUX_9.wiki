Query to kill idle connections, which are not active.

SELECT pg_terminate_backend(pid)<br> 
FROM pg_stat_activity <br> 
where datname in (<put dbname over here>') <br> 
  and state = 'idle';<br> 