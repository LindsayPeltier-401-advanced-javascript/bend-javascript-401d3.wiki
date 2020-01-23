More complex programs need more complex solutions. Enter RBAC, or role based access control. 

RBAC is the idea of assigning system access to users based on their role within an organization. It is necessary to understand the organizational needs of potential software users so that we can incorporate intuitive role-based access control. Examples would be an administrator with maximum access and a general user with minimal access, maybe even read-only...and a gradient of users in between. 

Although it may be possible to handle access on a case by case...or rather on a user-to-user basis, with smaller programs. As it scales, it becomes almost impossible to reflect all of the edge-cases of users that need special permissions. At that stage it becomes necessary to draw more distinct lines within the code.  

**There are [alternatives](https://www.csoonline.com/article/3060780/5-steps-to-simple-role-based-access-control.html) to RBAC:** 
Access control lists (ACL) — An ACL is a means of defining access rights by a given user or user group, to a specific object, such as a document.  As a simple example, an ACL could be used to allow users from one department to make changes to a document, while only allowing users from other departments to read the document.

Attribute-based access control (ABAC) — ABAC, sometimes known as policy-based access control, can use a variety of attributes, including user department, time of day, location of access, type of access required, etc. to determine whether a user’s access request should be granted.

Here's a great resource for creating role based access control in Node.js from [NodeSwat](https://blog.nodeswat.com/set-up-a-secure-node-js-web-application-9256b8790f11). 