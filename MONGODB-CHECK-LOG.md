Log mongodb msg erreur replication ?

sudo -su mongod
grep REPL /var/log/mongodb/mongod.log | wc -l
