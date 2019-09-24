Welcome to the adserver wiki!


# Setup Required.
## 1. PostGres
This application needs postgres installed and configured.
To Install, download the correct executable from https://www.enterprisedb.com/downloads/postgres-postgresql-downloads.

Run the execute and fill out the details.

**OR**

If you are using Mac. 
1. if you dont have homebrew, execute below from command line

/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

2. brew install postgresql

3. pg_ctl -D /usr/local/var/postgres start && brew services start postgresql

Create a database "adserver"
Update the application.properties with url, username and password.

Ex
spring.datasource.url=jdbc:postgresql://localhost:5432/adserver
spring.datasource.username=rishaagarwal
spring.datasource.password=112233


## 2. Maven

1. Download and install from https://maven.apache.org/download.cgi


# Build
mvn clean install

# Run
java -jar target/adserver-0.0.1-SNAPSHOT.jar com.ad.server.AdServerApplication

# Examples
## Create Ad example 

curl -X POST \
  http://localhost:8080/createnewad \
  -H 'content-type: application/json' \
  -d '{
    "custName": "AD 7",
    "sTime": 3000,
    "catId": 0,
    "email": "test@rish.com"
}'

## Get BestMatch Ad
curl -X GET http://localhost:8080/getbestmatchad


## Register an Impression
curl -X POST \
  http://localhost:8080/registerimpression \
  -H 'content-type: application/json' \
  -d '{
"adCat": 0 ,
"adId": 6,
"rLogId":123213
}'

## Register a Click
curl -X POST \
  http://localhost:8080/registerclick \
  -H 'content-type: application/json' \
  -d '{
"impressionid":"120",
"adCat": 0 ,
"adId": 6,
"rLogId":123213
}'
