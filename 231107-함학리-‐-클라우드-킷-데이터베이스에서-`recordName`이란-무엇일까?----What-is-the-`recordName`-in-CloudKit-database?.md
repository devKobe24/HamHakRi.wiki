# CloudKit 데이터베이스의 recordName이란🤔?

클라우드 킷은 애플의 클라우드 스토리지 서비스로, iOS, macOS, tvOS 및 watchOS 앱 개발자들이 데이터를 서버에 저장하고 관리할 수 있게 해주는 프레임워크입니다.

클라우드 킷 데이터베이스 스키마 내의 각 레코드는 고유한 `recordName`을 가지고 있는데, 이는 레코드의 고유 식별자 역할을 합니다.

`recordName`은 다음과 같은 몇 가지 중요한 역할을 합니다.

## 1. 식별성.

각 레코드는 고유한 `recordName`을 가지므로, 이를 통해 특정 레코드를 식별하고 검색할 수 있습니다.

다시 말해, `recordName`은 데이터베이스 내의 특정 레코드를 참조하는 데 사용됩니다.

## 2. 무결성.

클라우드 킷 에서는 `recordName`을 사용하여 레코드의 무결성을 보장합니다.

동일한 `recordName`을 가진 레코드는 데이터베이스에 단 하나만 존재할 수 있어 중복을 방지할 수 있습니다.

## 3. 링크.

다른 레코드와의 관계를 설정할 때 `recordName`을 사용하여 레코드 간의 관계를 정의하고 링크를 만들 수 있습니다.

예를 들어, 하나의 레코드가 다른 레코드를 참조할 때 해당 레코드의 `recordName`을 사용하여 참조를 생성합니다.

## 4. 쿼리.

클라우드 킷에서 쿼리를 수행할 때 `recordName`을 기준으로 특정 레코드를 검색할 수 있습니다.

이를 통해 개발자는 필요한 데이터를 빠르고 효율적으로 조회할 수 있습니다.

### 마무리

기본적으로, 클라우드 킷은 레코드를 생성할 때 고유한 `recordName`을 자동으로 할당하지만, 개발자는 생성 시에 고유한 식별자를 지정할 수도 있습니다.

이를 통해 개발자는 앱의 요구 사항에 맞게 데이터를 더욱 세밀하게 관리할 수 있습니다.

`recordName`을 사용할 때는 고유성을 보장해야 하기 때문에, 일반적으로 UUID(Universally Unique Identifier) 또는 다른 고유한 값을 사용하는 것이 일반적입니다.

이렇게 하면 어떤 사용자나 어떤 장치에서 생성하더라도 각 레코드의 식별자가 전체 클라우드 킷 환경에서 유일하다는 것을 보장할 수 있습니다.

---

# What is the recordName in CloudKit database?🤔

CloudKit is Apple's cloud storage service that allows iOS, macOS, tvOS, and watchOS app developers to store and manage data on servers.

Within the CloudKit database schema, each record has a unique `recordName`, which serves as the record's unique identifier.

`recordName` plays several important roles as follows.

## 1. Identifiability.

Since each record has a unique `recordName`, it can be used to identify and retrieve specific records.

In other words, `recordName` is used to reference a specific record within the database.

## 2. Integrity.

In CloudKit, `recordName` is used to ensure the integrity of records.

A record with the same `recordName` can only exist once in the database, thus preventing duplication.

## 3. Linking.

`recordName` is used to define and create links between records when setting up relationships between different records.

For example, when one record refers to another, the `recordName` of that record is used to create the reference.

## 4. Querying.

When performing a query in CloudKit, specific records can be searched based on `recordName`.

This allows developers to quickly and efficiently retrieve the data they need.

### Conclusion

By default, CloudKit automatically assigns a unique `recordName` when creating a record, but developers can also specify a unique identifier at the time of creation.

This allows developers to manage their data more finely according to the needs of their app.

When using `recordName`, it is important to ensure its uniqueness, and it is common to use a UUID (Universally Unique Identifier) or other unique value.

This ensures that each record's identifier is unique across the entire CloudKit environment, regardless of which user or device created it.