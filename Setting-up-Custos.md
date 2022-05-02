Using the Python SDK, we will set up the Custos and try creating users, groups, entity resources, assigning group, entity, and users, permissions, and keys

# Install Custos python SDK <br>
``` pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple custos-sdk==1.0.18 ``` <br>
It should successfully the below libraries. (Printed at the end) <br>
``` Successfully installed configparser-5.2.0 cryptography-37.0.1 custos-sdk-1.0.18 google-3.0.0 pyopenssl-22.0.0 urllib3-1.25.11 ```

# Setup Custos clients
This is the most crucial step where we will be authenticating the SDK with Custos. You need a Client key, Secret key, admin username, and admin password. The admin credentials are the credentials you log into the Custos account; where the Custos tenant request is approved. To apply for the Custos tenant, please refer to the Apply Custos section at the end. <br>
Change the four variables discussed above, in the code snippet below. <br>
```custos_client_id``` : Your client id <br>
```custos_client_sec``` : Custos secret. You can view it after the tenant request is approved. <br>
```admin_user_name``` : The username of Custos account which you used for login; and also for the account where the tenant request is approved. <br>
```admin_password``` : The password of Custos account which you used for login; and also for the account where the tenant request is approved.
```
import os
import json
import random, string

from custos.clients.user_management_client import UserManagementClient
from custos.clients.group_management_client import GroupManagementClient
from custos.clients.resource_secret_management_client import ResourceSecretManagementClient
from custos.clients.sharing_management_client import SharingManagementClient
from custos.clients.identity_management_client import IdentityManagementClient


from custos.transport.settings import CustosServerClientSettings
import custos.clients.utils.utilities as utl

from google.protobuf.json_format import MessageToJson
try :
# read settings
  custos_settings = CustosServerClientSettings(custos_host='custos.scigap.org',
                 custos_port='31499', 
                 custos_client_id='CUSTOS_CLIENT_ID_MAN',
                  custos_client_sec='CUSTOS_SECRET_KEY_MAN')

# create custos user management client
  user_management_client = UserManagementClient(custos_settings)

# create custos group management client
  group_management_client = GroupManagementClient(custos_settings)

# create custos resource secret client
  resource_secret_client = ResourceSecretManagementClient(custos_settings)

# create sharing management client
  sharing_management_client = SharingManagementClient(custos_settings)

# create identity management client
  identity_management_client = IdentityManagementClient(custos_settings)


# obtain base 64 encoded token for tenant
  b64_encoded_custos_token = utl.get_token(custos_settings=custos_settings)
  print(b64_encoded_custos_token)

  created_groups = {}

  admin_user_name = "I_WONT_SHARE_MY_USER_NAME"
  admin_password = "GUESS_IT_IF_YOU_CAN"
   
  resource_ids = []
  print("Successfully configured all custos clients")
except Exception as e:
  raise e
  print("Custos Id and Secret may wrong "+ str(e))

def verifiy_user(login_user_id,login_user_password):
    print("Login user "+ login_user_id)
    login_reponse = identity_management_client.token(token=b64_encoded_custos_token, username=login_user_id, password=login_user_password, grant_type='password')
    login_reponse = MessageToJson(login_reponse)
    print("Login response: ", login_reponse)
    response = user_management_client.get_user(token=b64_encoded_custos_token, username=login_user_id)
    print(" Updating user profile...  ")
    user_management_client.update_user_profile(
        token=b64_encoded_custos_token,
        username=response.username,
        email=response.email,
        first_name=response.first_name,
        last_name=response.last_name)
    print(" User  "+ login_user_id + " successfully logged in and updated profile")

print("verifiy_user method is defined")

try:
  verifiy_user(admin_user_name,admin_password)
  print("Successfully verified user")
except Exception as e:
  print("verifiy_user is not defined or user may not be created  in the teanant"+ str(e))
```
Will output as: (Last Few Lines)
```
 Updating user profile...  
 User  ADMIN_USER_NAME successfully logged in and updated profile
Successfully verified user
```
Refer the Known Issues section below if you encounter any issues.
# Register new users <be>
If the above steps go well, we are 99% done. <be>
Using the code snippet below, we will register users in our system.
```
def register_users(users):
    for user in users:
        print("Registering user: " + user['username'])
        try:
          user_management_client.register_user(token=b64_encoded_custos_token,
                                             username=user['username'],
                                             first_name=user['first_name'],
                                             last_name=user['last_name'],
                                             password=user['password'],
                                             email=user['email'],
                                             is_temp_password=False)
          user_management_client.enable_user(token=b64_encoded_custos_token, username=user['username'])
        except Exception:
          print("User may be already exist")
print("register_users method is defined")
```
Will Output as: <br>
```
register_users method is defined
```
Now we will define users, and call the function above.
```
users = [
    {
        'username': 'alice',
        'first_name': 'Alice',
        'last_name': 'Aron',
        'password': '12345678',
        'email': 'alice@gmail.com'
    },
    {
        'username': 'audrey',
        'first_name': 'Audrey',
        'last_name': 'Aron',
        'password': '12345678',
        'email': 'audrey@gmail.com'
    },
    {
        'username': 'sophia',
        'first_name': 'Sophia',
        'last_name': 'Aron',
        'password': '12345678',
        'email': 'sophia@gmail.com'
    },
    {
        'username': 'abelota',
        'first_name': 'Abelota',
        'last_name': 'Aron',
        'password': '12345678',
        'email': 'abelota@gmail.com'
    },
    {
        'username': 'abigaill',
        'first_name': 'Abigaill',
        'last_name': 'Aron',
        'password': '12345678',
        'email': 'abigaill@gmail.com'
    },
    {
        'username': 'adalee',
        'first_name': 'Adalee',
        'last_name': 'Aron',
        'password': '12345678',
        'email': 'adalee@gmail.com'
    }
]

try:  
 register_users(users)
except Exception:
 print("please defined method register_users")
```
Will Output as: <br>
```
Registering user: alice
Registering user: audrey
Registering user: sophia
Registering user: abelota
Registering user: abigaill
Registering user: adalee
```
# Creating Groups
Now we will create groups. Namely, Admin, read only, and Gateway. <be>
```
def create_groups(groups):
    for group in groups:
      try:
        print("Creating group: " + group['name'])
        grResponse = group_management_client.create_group(token=b64_encoded_custos_token,
                                                           name=group['name'],
                                                           description=group['description'],
                                                           owner_id=group['owner_id'])
        resp = MessageToJson(grResponse)
        print(resp)
        respData = json.loads(resp)
        print("Created group id of "+ group['name'] + ": " +respData['id'] )
        created_groups[respData['name']] = respData['id']
      except Exception as e:
        print(e)
        print("Group may be already created")
print("create_groups method is defined")
``` 
Will Output as:
```
create_groups method is defined
```
Now we will call this method and define groups.
```
groups = [
    {
        'name': 'Admin',
        'description': 'Group for gateway read only admins',
        'owner_id': admin_user_name
    },
    {
        'name': 'Read Only Admin',
        'description': 'Group for gateway admins',
        'owner_id': admin_user_name
    },
    {
        'name': 'Gateway User',
        'description': 'Group  for gateway users',
        'owner_id': admin_user_name
    }
]
try :
  create_groups(groups)
except Exception as e:
  print(e)
  print("please defined method create_groups")
```
Should Output as: <br>
```
...
Created group id of Admin: admin_d81cc205-9713-449d-bbb2-80d2773b4a50
...
Created group id of Read Only Admin: read_only_admin_75e567cf-5064-48c2-8047-ab9a55ce395d
...
Created group id of Gateway User: gateway_user_6d3b78cc-b49e-4b52-a8ae-509f70ef75f4
```
# Alocate users to groups
Now we will allocate the users defined above to the groups defined above too with following clusters: <be>
Admin : alice, audery
Read only admin : sophia,abelota
Gateway User : abgaill, adalee 
```
def allocate_users_to_groups(user_group_mapping):
    for usr_map in user_group_mapping:
      try:
        group_id = created_groups[usr_map['group_name']]
        print("Assigning user " + usr_map['username'] + " to group " + usr_map['group_name'])
        val =group_management_client.add_user_to_group(token=b64_encoded_custos_token,
                                                  username=usr_map['username'],
                                                  group_id=group_id,
                                                  membership_type='Member'
                                                  )
        resp = MessageToJson(val)
        print(resp)
      except Exception as e:
        print(e)
        print("User allocation error")
print("allocate_users_to_groups method is defined")
```
Will output as:
```
allocate_users_to_groups method is defined
```
Now we will call the above function and assign users to groups.
```
user_group_mapping = [
    {
        'group_name': 'Admin',
        'username': 'alice'
    },
    {
        'group_name': 'Admin',
        'username': 'audrey'
    },
    {
        'group_name': 'Read Only Admin',
        'username': 'sophia'
    },
    {
        'group_name': 'Read Only Admin',
        'username': 'abelota'
    },
    {
        'group_name': 'Gateway User',
        'username': 'abigaill'
    },
    {
        'group_name': 'Gateway User',
        'username': 'adalee'
    }
]

try:
  allocate_users_to_groups(user_group_mapping)
except Exception:
  print("please defined method allocate_users_to_groups")
```
Will Output as:
```
Assigning user abigaill to group Gateway User
{
  "status": true
}
Assigning user adalee to group Gateway User
{
  "status": true
}
```
# Now we will create a group hierarchy. 
Plan : Assign Admin group as a child of Read Only Admin group
```
def allocate_child_group_to_parent_group(gr_gr_mapping):
    for gr_map in gr_gr_mapping:
      try:
        child_id = created_groups[gr_map['child_name']]
        parent_id = created_groups[gr_map['parent_name']]
        print("Assigning child group " + gr_map['child_name'] + " to parent group " + gr_map['parent_name'])
        group_management_client.add_child_group(token=b64_encoded_custos_token,
                                                parent_group_id=parent_id,
                                                child_group_id=child_id)
      except Exception:
        print("Child group allocation error")
print("allocate_child_group_to_parent_group method is defined")
```
Will Output as:
```
allocate_child_group_to_parent_group method is defined
```
Now we will call the method and assign the hierarchy.
```
child_gr_parent_gr_mapping = [
    {
        "child_name": 'Admin',
        "parent_name": 'Read Only Admin'
    }
]

try:
  allocate_child_group_to_parent_group(child_gr_parent_gr_mapping)
except Exception:
  print("please defined method allocate_child_group_to_parent_group")
```
Will Output as:
```
Assigning child group Admin to parent group Read Only Admin
```
# Create permissions. 
We will create permissions namely, read and write.
```
def create_permissions(permissions):
    for perm in permissions:
        print("Creating permission " + perm['id'])
        try:
         sharing_management_client.create_permission_type(token=b64_encoded_custos_token,
                                                         client_id=custos_settings.CUSTOS_CLIENT_ID,
                                                         id=perm['id'],
                                                         name=perm['name'],
                                                         description=perm['description'])
        except Exception:
           print("Permission may be already created")
print("create_permissions method is defined")
```
Will Output as:
```
create_permissions method is defined
```
Now we will try to add the permissions.
```
permissions = [
    {
        'id': 'READ',
        'name': 'READ',
        'description': 'Read permission'
    },
    {
        'id': 'WRITE',
        'name': 'WRITE',
        'description': 'WRITE permission'
    }
]
try :
  create_permissions(permissions)
except Exception:
  print("please defined method create_permissions")
```
Will output as:
```
Creating permission READ
Creating permission WRITE
```
# Create Entity Type
Now we will create entity types.
```
def create_entity_types(entity_types):
    for type in entity_types:
        print("Creating entity types " + type['id'])
        try:
          sharing_management_client.create_entity_type(token=b64_encoded_custos_token,
                                                     client_id=custos_settings.CUSTOS_CLIENT_ID,
                                                     id=type['id'],
                                                     name=type['name'],
                                                     description=type['description'])
        except Exception:
          print("Entity type may be already created")
print("create_entity_types method is defined")
```
Will output as:
```
create_entity_types method is defined
```
Now we will create the entities:
```
entity_types = [
    {
        'id': 'PROJECT',
        'name': 'PROJECT',
        'description': 'PROJECT entity type'
    },
    {
        'id': 'EXPERIMENT',
        'name': 'EXPERIMENT',
        'description': 'EXPERIMENT entity type'
    }
]
try :
  create_entity_types(entity_types)
except Exception:
  print("please defined method create_entity_types")
```
Will output as:
```
Creating entity types PROJECT
Creating entity types EXPERIMENT
```
# Register Entity
Now we will register the entity
```
def register_resources(resources):
    for resource in resources:
        id =  resource['name'].join(random.choice(string.ascii_letters) for x in range(5))
        resource_ids.append(id)
        resource['id']=id
        print("Register resources " + resource['name'] + " generated ID : "+resource['id'] )
        sharing_management_client.create_entity(token=b64_encoded_custos_token,
                                                client_id=custos_settings.CUSTOS_CLIENT_ID,
                                                id=resource['id'],
                                                name=resource['name'],
                                                description=resource['description'],
                                                owner_id=resource['user_id'],
                                                type=resource['type'],
                                                parent_id='')
print("register_resources method is defined")
```
Will output as:
```
register_resources method is defined
```
Now we will register the experiments
```
resources = [
    {
        'name': 'SEAGRD_EXP',
        'description': 'Register an experiment',
        'user_id': admin_user_name,
        'type': 'EXPERIMENT'
    }
]
try:   
  register_resources(resources)
except Exception as e:
  print("Please defined method register_resources")
```
Will output as:
```
Register resources SEAGRD_EXP generated ID : sSEAGRD_EXPkSEAGRD_EXPrSEAGRD_EXPLSEAGRD_EXPP
```
# Sharing resources
Now we will share the resources with the permission we defined above to the groups we defined above.
```
def share_resource_with_group(gr_sharings):
    for shr in gr_sharings:
      try:
        group_id = created_groups[shr['group_name']]
        print("Sharing entity " + shr['entity_id'] + " with group " + shr['group_name'] + " with permission " + shr[
            'permission_type'])
        sharing_management_client.share_entity_with_groups(token=b64_encoded_custos_token,
                                                           client_id=custos_settings.CUSTOS_CLIENT_ID,
                                                           entity_id=shr['entity_id'],
                                                           permission_type=shr['permission_type'],
                                                           group_id=group_id)
      except Exception as e:
        print("Sharing may be already created: "+ str(e))
print("share_resource_with_group method is defined")
```
Will output as:
```
share_resource_with_group method is defined
```
Now we will share the experiment resource as read only 
```
gr_sharings = [{

    "entity_id": resource_ids[0],
    "permission_type": "READ",
    "type": "EXPERIMENT",
    "group_name": 'Read Only Admin'
}]
try:
  share_resource_with_group(gr_sharings)
except Exception as e:
  print("please defined method share_resource_with_group")
```
Will output as:
```
Sharing entity sSEAGRD_EXPkSEAGRD_EXPrSEAGRD_EXPLSEAGRD_EXPP with group Read Only Admin with permission READ
```
# Share entity with a user
Now we will share the entity defined above with the users.
```
def share_resource_with_user(sharings):
    for shr in sharings:
      try:
        print("Sharing entity " + shr['entity_id'] + " with user " + shr['user_id'] + " with permission " + shr[
            'permission_type'])
        sharing_management_client.share_entity_with_users(token=b64_encoded_custos_token,
                                                          client_id=custos_settings.CUSTOS_CLIENT_ID,
                                                          entity_id=shr['entity_id'],
                                                          permission_type=shr['permission_type'],
                                                          user_id=shr['user_id']
                                                          )
      except Exception as e:
        print("Sharing error :"+str(e))
print("share_resource_with_user method is defined")
```
Will output as:
```
share_resource_with_user method is defined
```
Now we will share the entity resource as permission read to user defined above.
```
sharings = [
    {
        "entity_id": resource_ids[0],
        "permission_type": "READ",
        "type": "EXPERIMENT",
        "user_id": "abigaill"
    }
]
try :  
   share_resource_with_user(sharings)
except Exception as e:
   print("Please defined method share_resource_with_user")
```
Will Output as:
```
Sharing entity sSEAGRD_EXPkSEAGRD_EXPrSEAGRD_EXPLSEAGRD_EXPP with user abigaill with permission READ
```
# Evaluate the permission
Now we will evaluate the permission and verify the setup
```
def check_user_permissions(users):
    for user in users:
      try:
        access = sharing_management_client.user_has_access(token=b64_encoded_custos_token,
                                                           client_id=custos_settings.CUSTOS_CLIENT_ID,
                                                           entity_id=resource_ids[0],
                                                           permission_type="READ",
                                                           user_id=user['username'])
        usr = user['username']
        print("Access for user " + usr + " : " + str(access))
      except Exception as e:
        print("Permission checking error "+ str(e))
print("check_user_permissions is defined")
```
Will output as:
```
check_user_permissions is defined
```
Now we will check the permissions of our users
```
try: 
 check_user_permissions(users)
except Exception as e:
 print(e)
 print("please defined methos check_user_permissions")
```
Will output as:
```
Access for user alice : True
Access for user audrey : True
Access for user sophia : True
Access for user abelota : True
Access for user abigaill : True
Access for user adalee : False
```
# Secret Management
It's secret ;) <be>
Create SSH Key
```
def create_SSH_key(user_id,description):
 response = resource_secret_client.add_ssh_credential(token=b64_encoded_custos_token,client_id=custos_settings.CUSTOS_CLIENT_ID,
                                                      owner_id=user_id,description=description)
 return response.token
```
Fetch SSH Key
```
def get_SSH_key(token):
 return resource_secret_client.get_ssh_credential(token=b64_encoded_custos_token,client_id=custos_settings.CUSTOS_CLIENT_ID,ssh_credential_token=token)
```
Run create SSH Key and Fetch SSH key
```
token = create_SSH_key(admin_user_name,'SSH for gateway')
sharing_management_client.create_entity(token=b64_encoded_custos_token,
                                                client_id=custos_settings.CUSTOS_CLIENT_ID,
                                                id=token,
                                                name='SSH Key',
                                                description='SSH for gateway',
                                                owner_id=admin_user_name,
                                                type='SECRET',
                                                parent_id='')
value = get_SSH_key(token)
print(value)
```
Will Output as:
```
  "passphrase": "ec784294-26c3-408e-9469-37ae161acc07",
  "publicKey": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDBOtVWTABsON3tjf3wK9xR/lBSbWBZP7OFe/+okCNk0Uaxfu+7hTYIFGAXxuB9+QKa+AA7rvf34m1blm8SIje8NIF84yzn2so8VYNl+nj8d+DK4XswpIzLRwilTUQvCDk0rMeqsXPs8yGN+zldE/Ee8eSLQEyAjh9j2CLyye2+PhAqPDzbSLzjhNpUBtgD+IR9dTr2hMJz38+VCyx6OAAd+arzkJli+paLuDOQSXj2tGOKj7A9L72yk9pImc4Mq3Ml4ETSGD7z+0ou7wVczIJGATRahoKCyg9IlwTLwlge5BRs8uXRVB3R3SJWpy3n3J4OkFd8n5/cPS0vlWcc9vbB \n",
  "privateKey": "-----BEGIN RSA PRIVATE KEY-----\n ITS_PRIVATE_!! RSA PRIVATE KEY-----\n"
}
```
# Known Issues:
Some of the issues we faced are the following: <br>
1. ``` Login user test Error occurred in token, probably due to invalid parameters ``` <br>
Resolution: Keep trying. If still does not work, check the secret key, client key, and admin credentials.
2. ``` invalid_grant Invalid user credentials ``` <br>
Resolution: 100 % the admin credentials are wrong.
<br>

# Apply Custos and few resources:
1. Apply Custos here : [Link](https://dev.portal.usecustos.org/)
2. Documentation for reference to apply : [Link](https://cwiki.apache.org/confluence/display/CUSTOS/Tenant+Creation)
3. For SDK Integration : [Link](https://cwiki.apache.org/confluence/display/CUSTOS/PEARC21%3ACustos+SDK+Hands-On+Exercises)
4. You can find the Jupyter Notebook we referred [Link](https://colab.research.google.com/drive/1dZWl-h-z5lswor-nNZkPE9LmWChLftl3?usp=sharing)
<br>
Thanks to Isuru Ranawaka for his help and support.

