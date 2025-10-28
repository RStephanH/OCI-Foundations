When you open an OCI account you get a **tenancy** and also give you **root compartment**.
**Tenancy** is just another fancy to design an account.

>[!tip] Key concepts
>- Avoid to use Tenancy Admin account for day to day operation
>- Create dedicated compartments to isolate resources.
>- Create Admin group for day to day operation like OCI Admin-group for example.
>- Write policies for this king of group that will let them operate on specific compartment.
>- Enforce to use MFA on Tenancy Admin account.

![[Tenancy Setup.png]]

## Policies for OCI Admin group

![[Policies - OCI Admin.png]]