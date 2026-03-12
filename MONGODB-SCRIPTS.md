ANALYSE DE LOG :   

cd /srv/ftp/tmp/betsys

perl mongod.log_user_friendly_v05_WithoutChangeStream.pl betsys-db02-rpp01.betsys-db-rpp.ops.dc1-int.fdj.fr -listlog -exec

perl mongod.log_user_friendly_v05_WithoutChangeStream.pl betsys-db02-rpp01.betsys-db-rpp.ops.dc1-int.fdj.fr mongod.log -exec

perl mongod.log_user_friendly_v05_WithoutChangeStream.pl betsys-db02-rpp01.betsys-db-rpp.ops.dc1-int.fdj.fr mongod.log -noscp -exec -timestamp=2026-03-12T16
