first of all we will add a class ApplicationUser in our Models this class inherits from IdentityUser and change ou ApplicationDbContext like that   public class ApplicationDbContext : IdentityDbContext<ApplicationUser>
then w'll change the ConfigureServiceMethode of Startup.cs class to addidentity(look code)

* run update-database from Condole Nuget
* w'll add to function to init role and user look InitRoles ,InitUsers methode;


