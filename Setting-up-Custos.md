Using the Python SDK, we will set up the Custos for users. 

# Install Custos python SDK <br>
``` pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple custos-sdk==1.0.18 ``` <br>
It should successfully the below libraries. (Printed at the end) <br>
``` Successfully installed configparser-5.2.0 cryptography-37.0.1 custos-sdk-1.0.18 google-3.0.0 pyopenssl-22.0.0 urllib3-1.25.11 ```

# Setup Custos clients
This is the most crucial step where we will be authenticating the SDK with Custos. You need a Client key, Secret key, admin username, and admin password. The admin credentials are the credentials you log into the Custos account; where the Custos tenant request is approved. To apply for the Custos tenant, please refer to the <Section> section at the end. <br>
Change the four variables discussed above, in the code snippet below.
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
                 custos_client_id='CUSTOS_CLIENT_KEY',
                  custos_client_sec='CUSTOS_SECRET_KEY')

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

  admin_user_name = "ADMIN_USER_NAME"
  admin_password = "ADMIN_USER_PASSWORD"
   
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
``` <br>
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

