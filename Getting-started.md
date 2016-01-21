# Getting Started Guide
## What is EfuowGrsam?

EFUOW GRSAM is a logical layer which provides access to your database via services using EntityFramework and AutoMapper.

## How do I use EfuowGrsam?

##### 1. Follow this [guide](http://www.asp.net/mvc/overview/getting-started/database-first-development/creating-the-web-application) to create ADO.NET Entity Data Model.
##### 2. Create your own model
```
public class UserModel
{
     public int Id { get; set; }
     public string Name { get; set; }
}
```
##### 3. Create service
```
public class UserService: GenericService<User, UserModel>
{
     public UserService(DbContext context) : base(context) { }

     // You can override your mappings here
     protected override void ConfigureAutoMappings()
     {
          // This is configured by default
          AutoMapper.Mapper.CreateMap<User, UserModel>();
          AutoMapper.Mapper.CreateMap<UserModel, User>();
     }

     // Add your own method
     public UserModel GetByName(string name)
     {
          var item = GetRepo<User>().Get(u => u.Name == name).FirstOrDefault();
          return AutoMapper.Mapper.Map<UserModel>(item);
     }
}
```
##### 4. Instantiate your service and you will be able to use CRUD to operate with your entity.
To be continued...