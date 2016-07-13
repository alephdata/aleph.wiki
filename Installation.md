As ``aleph`` has multiple external dependencies (for data processing and conversion), it is recommended to use ``docker`` containers to run the application in production. This will automatically deploy the required database and search servers (PostgreSQL and ElasticSearch), build tools (bower, uglifyjs, sass) as well as installing the necessary document and data processing tools (such as LibreOffice, Tesseract).

* [[Docker install]]
* [[Development install]]
* [[Running the tests]]
* [[Running on macOS]]