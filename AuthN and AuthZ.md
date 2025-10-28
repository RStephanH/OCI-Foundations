So like we seen before AuthN is about authentication who is users are and AuthZ is which permissions they have.

## Principals

> [!faq] What is principals ?
> A principals is an IAM entities that are allowed to interact with OCI resources 
>> [!example] such as 
>> - IAM Users
>> - Resources
>> - Groups
>>> [!info]
>>> IAM Users interact with resources.
>>> Resources itself can become a principals for example an instance that will make an API call.
>>> Group is just a collection of users with the same type of access to resources 
## AuthN (IAM authentication)

In our daily work we have to deal with some authentication stuff the obvious example is in application that ask user to provide username and password.
In OCI they two main ways to authenticate 
> [!example] Ways to authenticate
>  - API signing Key 
>  - Auth tokens 
>>> [!info]
>>> - API signing Key is public - private key pair, typically use in SDK or CLI (in case OCI RSA key pair / PEM).
>>> - Auth tokens is an Oracle-generated token strings that can authenticate third party APIs 

## AuthZ (What permissions do you have?)
### Policies
- **Policies** is human readable statements to define granular permissions.
![[AuthZ.png]]