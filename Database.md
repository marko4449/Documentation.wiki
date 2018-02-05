## Create root account

grant all privileges on *.* to 'root'@'localhost' identified by '$password';

Create owncloud(example) account

GRANT ALL ON owncloud.* to 'owncloud'@'localhost' IDENTIFIED BY '$password';

flush privileges;


