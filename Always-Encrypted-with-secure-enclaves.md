[Always Encrypted with secure enclaves](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-enclaves?view=sql-server-ver15) is a SQL Server 2019 (15.x) feature that extends the existing Always Encrypted feature to enable richer functionality on sensitive data while keeping the data confidential. As of the [8.1.0 release](https://github.com/microsoft/mssql-jdbc/releases/tag/v8.1.0), the Microsoft JDBC Driver for SQL Server adds support for Always Encrypted with secure enclaves.

To use Always Encrypted with secure enclaves, specify the connection string properties:
* enclaveAttestationUrl - the URL for attesting the server-side enclave
* enclaveAttestationProtocol - the enclave attestation protocol (currently only "HGS" is supported)

Note the SQL Server instance must support and be configured to enable Always Encrypted with secure enclaves, otherwise an error will be thrown:

`The SQL Server instance does not support enclave based computations.`

Once a connection to an enclave-enabled SQL Server instance is established, the driver will support executing queries which perform in-place encryption and/or rich computations. 

For example, initial data encryption or rotating a column encryption key which can be performed inside the secure enclave will not require moving the data outside the database since you will be able to issue in-place encryption using the [**ALTER TABLE** (Transact-SQL)](https://docs.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql?view=sql-server-ver15) statements. 

e.g. Adding a new enclave-enabled column which supports rich queries and in-place encryption to an existing table ***Employees*** using the column encryption key **CEK1** can be done using queries such as:
```
ALTER TABLE [dbo].[Employees]
ADD [BirthDate] [Date] ENCRYPTED WITH (
COLUMN_ENCRYPTION_KEY = [CEK1],
ENCRYPTION_TYPE = Randomized,
ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256') NULL;
```

e.g. Encrypting an existing plaintext column ***SSN*** using the column encryption key **CEK1** in-place can be done using rich queries such as:
```
ALTER TABLE [dbo].[Employees]
ALTER COLUMN [SSN] [char] COLLATE Latin1_General_BIN2
ENCRYPTED WITH (COLUMN_ENCRYPTION_KEY = [CEK1], ENCRYPTION_TYPE = Randomized, ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256') NOT NULL
WITH
(ONLINE = ON);
GO
ALTER DATABASE SCOPED CONFIGURATION CLEAR PROCEDURE_CACHE;
GO
```

In addition, operations on encrypted columns, including pattern matching (the **LIKE** predicate) and range comparisons, can be performed as they will be supported inside the secure enclave. 

e.g. A rich query such as the following would not be possible without secure enclaves as it would require server-side decryption of the encrypted columns **SSN** and **Salary**:
```
DECLARE @SSNPattern [char](11) = '%1111%'
DECLARE @MinSalary [money] = 1000
SELECT *
FROM [dbo].[Employees]
WHERE SSN LIKE @SSNPattern
    AND [Salary] >= @MinSalary;
GO;
```

For more description on how to configure Always Encrypted with secure enclaves please see [Configure Always Encrypted with secure enclaves](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/configure-always-encrypted-enclaves?view=sql-server-ver15). 

To get started with secure enclaves using SSMS, please see [Tutorial: Getting started with Always Encrypted with secure enclaves using SSMS](https://docs.microsoft.com/en-us/sql/relational-databases/security/tutorial-getting-started-with-always-encrypted-enclaves?view=sql-server-ver15).