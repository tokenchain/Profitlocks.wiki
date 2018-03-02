Please create an empty file and rename into `application.properties` and fill in the data listed as below.
## Environment file configurations

requires: the database connector url to hold all your trading data - it is configurated to be a postgres db

`DB_POSTGRES=`

requires: the secret passphrase for the api key connector has to be 32 characters uppercase A-Z and number 0-9

`SCRET_CCX_SALT_KEY=`

optional: the domain name of this bot if it has one

`REMOTE_PRODUCTION_DOMAIN=`

optional: the bot ID name as the ID number between the range of [299 - 999]

`GROUPID=`

optional: the retry times when it fails to make connection to api server and this is a required field. 

`RETRIES=4`

requires: the bot type, type-a | type-t. and this is a required field. 
* type-a : Cross Exchange Arbitrages 
* type-t : Triangular or Exchange Arbitrages 

`TYPE=`

optional: token api for telegram bot token (optional)

`TELEGRAM_BOT_TOKEN =`

optional: token api for telegram bot charID (optional)

`TELEGRAM_CHAT_ID = `


user login email id and this is a required field. 

`ACCOUNT_USER=`
