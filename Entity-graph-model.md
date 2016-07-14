Current idea: instead of making a formal, i.e. corporate graph, let's make a messy one that has all the attributes we can derive from our internal data structure. Then let's use it as a recommendation engine, rather than an academic research object :)


## Model ideas

* Actor (actorName, actorFingerprint, actorLegalEntity, actorCompany, actorPerson)
  * UNDER_JURISDICTION Country
  * PART_OF Collection
  * LOCATED_AT Address
  * REACHABLE_AT PhoneNumber
  * REACHABLE_AT EMail
  * AUTHORED Document
  * BORN_AT Date
  * DIED_AT Date
  * FOUNDED_AT Date
  * DISSOLVED_AT Date
* Country (countryName, countryCode)
* Collection (collectionId, collectionName)
* Document (documentTitle, documentId, documentType)
  * MENTIONS Actor
  * MENTIONS PhoneNumber
  * MENTIONS EMail
  * PART_OF Collection
  * MENTIONS Date
* PhoneNumber (phoneNumber)
  * LOCATED_IN Country
* Address (addressText)
  * LOCATED_IN Country
* EMail (emailAddress)
  * LOCATED_IN Country
* Date (yearMonthDay)