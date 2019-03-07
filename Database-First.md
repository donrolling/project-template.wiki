Database First

In order to take advantage of the code generator that is included in this project template, you'll need to start with a table in a database. The code generator is capable of generating code from configuration files, however this feature is not supported in the context of the project template. If you have interest in this feature, please contact me about this functionality.

Here is an example table:

`CREATE TABLE [Membership].[Client](
    [Id] [bigint] IDENTITY(1,1) NOT NULL,
    [Name] [nvarchar](50) NOT NULL,
    [Code] [uniqueidentifier] NOT NULL,
    [Secret] [nvarchar](250) NOT NULL,
    [IsActive] [bit] NULL,
    [CreatedById] [bigint] NULL,
    [CreatedDate] [datetime] NULL,
    [UpdatedById] [bigint] NULL,
    [UpdatedDate] [datetime] NULL,
    CONSTRAINT [PK_Client] PRIMARY KEY CLUSTERED
    ([Id] ASC) WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON,   ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]) ON [PRIMARY]

GO

ALTER TABLE [Membership].[Client] ADD CONSTRAINT [DF_Client_IsActive] DEFAULT ((1)) FOR [IsActive]`

There are a few extremely important rules to using the code generation templates that have been provided.

# Primary Key

The standard setup requires a primary key with Identity set to true. There is support for non-integer keys, dual-keys, associative tables, and associative-attributive tables. If Identity is not set to true because of the primary key data-type, this can be gotten around by tweaking the template or overloading the base service functionality or some other measure.
Audit Columns

The following 'audit columns' are required, even on associative tables.

    IsActive
    bit - default to 1
    Functionality exists to allow reading inactive records, but by default any "read-all" action, regardless of the paging or filtering settings, will only include active records.
    CreatedById
    usually a bigint, should match the system's user id data type, will be provided automatically by the application's Membership Provider.
    CreatedDate
    UTC system datetime value from the application server when the record was created. Only updated once upon record creation.
    UpdatedById
    usually a bigint, should match the system's user id data type, will be provided automatically by the application's Membership Provider
    value is set upon record creation, but updated every time a record is updated.
    UpdatedDate
    UTC system datetime value from the application server when the record was created or updated. Updated every time a record is updated.

