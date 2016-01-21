# Getting Started Guide
## What is EfuowGrsam?

EFUOW GRSAM is a logical layer which provides access to your database via services using EntityFramework and AutoMapper.

## How do I use EfuowGrsam?

1. Follow this [guide](http://www.asp.net/mvc/overview/getting-started/database-first-development/creating-the-web-application) to create ADO.NET Entity Data Model.
2. Create your own model.

`public class UserModel{
     public int Id { get; set; }
     public string Name { get; set; }
}`