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
Should output as: (Last Few Lines)
```
 Updating user profile...  
 User  ADMIN_USER_NAME successfully logged in and updated profile
Successfully verified user
```
Refer the Known Issues section below if you encounter any issues.

