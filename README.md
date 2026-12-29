# toposoid-contents-admin-web
This is a WEB API that works as a microservice within the Toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice is responsible for managing content. Specifically, this includes image management. outputs the result in JSON.

[![Test And Build](https://github.com/toposoid/toposoid-contents-admin-web/actions/workflows/action-main.yml/badge.svg)](https://github.com/toposoid/toposoid-contents-admin-web/actions/workflows/action-main.yml)

## Dependency in toposoid Project

## Requirements
* Docker version 29.4.x, or later
* docker-compose version 5.1.x

## Recommended Environment For Standalone
* Required: at least 4.39G of HDD(Docker Image Size)

## Setup For Standalone
```bssh
docker compose up
```
The first startup takes a long time until docker pull finishes.
## Usage
- Execute the following on the Docker host.
- In Toposoid, it is a prerequisite that all content be registered in advance using a dedicated file uploader (toposoid-file-upload-facade-web).
```bash
#Rgister Image(The same applies to the convertImage API.)
TOKEN=$(docker exec -i $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-contents-admin-web/ {print $1}') bash -c "cd /app/toposoid-contents-admin-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
    "id": "d64f48da-0efb-4bf8-b1d4-75a5fa7cec72",
    "imageReference":{
    "reference": {
        "url": "'$URL'",
        "surface": "猫が",
        "surfaceIndex": "0",
        "isWholeSentence": false,
        "originalUrlOrReference": "http://images.cocodataset.org/val2017/000000039769.jpg",
	"metaInformations": []
    },
    "x": 27,
    "y": 41,
    "width": 287,
    "height": 435}
}' http://localhost:9012/registerImage

#Rgister Table(The same applies to the convertTable API.)
TOKEN=$(docker exec -i $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-contents-admin-web/ {print $1}') bash -c "cd /app/toposoid-contents-admin-web && ./get_test_token.sh") && TABLE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=2"   -F "url=https://www.e-stat.go.jp/stat-search/file-download?statInfId=000001086170&fileKind=0") && URL=$(echo "$TABLE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
    "id": "d64f48da-0efb-4bf8-b1d4-75a5fa7cec72",
    "tableReference": {
        "reference": {
            "url": "'$URL'",
            "surface": "データが",
            "surfaceIndex": "0",
            "isWholeSentence": false,
            "originalUrlOrReference": "https://www.e-stat.go.jp/stat-search/file-download?statInfId=000001086170&fileKind=0",
            "metaInformations": []
        },
        "skipHeaderRows": 5,
        "skipRowList": [],
        "multiHeaderRows": 4,
        "sheetNameForExcel": "se0101"
    }
}' http://localhost:9012/registerTable

#Rgister Document
#The example below shows the registration of a file named `JAPANESE_DOCUMENT_FOR_TEST.pdf`, located in the root directory of the `toposoid-contents-admin-web` repository.
TOKEN=$(docker exec -i $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-contents-admin-web/ {print $1}') bash -c "cd /app/toposoid-contents-admin-web && ./get_test_token.sh") && DOC_JSON=$(curl -X POST -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -F "uploadfile=@./JAPANESE_DOCUMENT_FOR_TEST.pdf" -F "featureType=5"   -F "url="  http://localhost:9024/upload) && URL=$(echo "$DOC_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
  "documentId": "",
  "filename": "",
  "url": "'$URL'",
  "size": 0
}' http://localhost:9012/registerDocument
```
## Output
- Register Image
```json
{
  "knowledgeForImage": {
    "id": "d64f48da-0efb-4bf8-b1d4-75a5fa7cec72",
    "imageReference": {
      "reference": {
        "url": "http://toposoid-contents-admin-web:9012/contents/images/d64f48da-0efb-4bf8-b1d4-75a5fa7cec72.jpg",
        "surface": "猫が",
        "surfaceIndex": 0,
        "isWholeSentence": false,
        "originalUrlOrReference": "http://images.cocodataset.org/val2017/000000039769.jpg",
        "metaInformations": []
      },
      "x": 27,
      "y": 41,
      "width": 287,
      "height": 435
    }
  },
  "statusInfo": {
    "status": "OK",
    "message": ""
  }
}
```
- Register Table
```json
{
  "knowledgeForTable": {
    "id": "d64f48da-0efb-4bf8-b1d4-75a5fa7cec72",
    "tableReference": {
      "reference": {
        "url": "http://toposoid-contents-admin-web:9012/contents/tables/d64f48da-0efb-4bf8-b1d4-75a5fa7cec72.tsv",
        "surface": "データが",
        "surfaceIndex": 0,
        "isWholeSentence": false,
        "originalUrlOrReference": "https://www.e-stat.go.jp/stat-search/file-download?statInfId=000001086170&fileKind=0",
        "metaInformations": []
      },
      "skipHeaderRows": 5,
      "skipRowList": [],
      "multiHeaderRows": 4,
      "sheetNameForExcel": "se0101"
    }
  },
  "statusInfo": {
    "status": "OK",
    "message": ""
  }
}
```
- Rgister Document
```json
{
  "document": {
    "documentId": "01a29b81-72ff-7daf-8b68-545266392759",
    "filename": "JAPANESE_DOCUMENT_FOR_TEST.pdf",
    "url": "http://toposoid-contents-admin-web:9012/contents/documents/01a29b81-72ff-7daf-8b68-545266392759.pdf",
    "size": 944120
  },
  "statusInfo": {
    "status": "OK",
    "message": ""
  }
}
```

## Note
- This microservice uses 9012 as the default port.
- In Toposoid, it is a prerequisite that all content be registered in advance using a dedicated file uploader (toposoid-file-upload-facade-web).

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  
For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!

