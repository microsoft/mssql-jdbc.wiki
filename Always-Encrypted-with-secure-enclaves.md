[Always Encrypted with secure enclaves](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-enclaves?view=sql-server-ver15) is a SQL Server 2019 (15.x) feature that extends the existing Always Encrypted feature to enable richer functionality on sensitive data while keeping the data confidential. As of the [8.1.0 release](https://github.com/microsoft/mssql-jdbc/releases/tag/v8.1.0), the Microsoft JDBC Driver for SQL Server adds support for Always Encrypted with secure enclaves.

To use Always Encrypted with secure enclaves, specify the connection string properties:
* enclaveAttestationUrl - the URL for attesting the server-side enclave
* enclaveAttestionProtocol - the enclave attestation protocol (currently only "HGS" is supported)

Note the SQL Server instance must support and be configured to enable Always Encrypted with secure enclaves, otherwise an error will be thrown with the error message:

"The SQL Server instance does not support enclave based computations."

Please see [Configure Always Encrypted with secure enclaves](https://docs.microsoft.com/en-us/sql/relational-databases/security/encryption/configure-always-encrypted-enclaves?view=sql-server-ver15) for description on how to configure Always Encrypted with secure enclaves. 

In addition, please see [Tutorial: Getting started with Always Encrypted with secure enclaves using SSMS](https://docs.microsoft.com/en-us/sql/relational-databases/security/tutorial-getting-started-with-always-encrypted-enclaves?view=sql-server-ver15) for a tutorial to get started with secure enclaves using SSMS.