## Users

The `User` class was generated as part of the curation concerns install, and is defined as an `ActiveRecord` persisted object.

## Roles

Users are mapped to roles in `config/role_map.yml`. 

The default `RoleMapper` includes `Hydra::RoleMapperBehavior` which parses the YAML file. We'd define our own `RoleMapper` class that looked up roles in some other fashion (database? `AUTHZD_COLL`? LDAP?)

## Authorization

Permissions are defined in the app's `Ability` class. Curation Concerns installs an example in `app/ability.rb`:

```ruby
class Ability
  include Hydra::Ability
  
  include CurationConcerns::Ability
  self.ability_logic += [:everyone_can_create_curation_concerns]

  # Define any customized permissions here.
  def custom_permissions
    # Limits deleting objects to a the admin user
    #
    # if current_user.admin?
    #   can [:destroy], ActiveFedora::Base
    # end

    # Limits creating new objects to a specific group
    #
    # if user_groups.include? 'special_group'
    #   can [:create], ActiveFedora::Base
    # end
  end
end
```

What this sets up:

- `Hydra::Ability`
  - defines various permission checks
     - create_permissions
     - edit_permissions
     - read_permissions
     - discover_permissions
     - download_permissions
     - custom_permissions
   - defines `permissions_doc` as fetching a resource's permissions *from Solr* (not Fedora)
- `CurationConcerns::Ability`
   - adds `curation_concerns_permissions` to `Hydra::Ability`
   - `curation_concerns_permissions` adds tests for 
     - creating `GenericFile`
     - creating `CurationConcerns::ClassifyConcern`
     - creating collections
     - collecting any content
     - granting all Hydra permissions to `admin` users

## Beyond

From Scholarsphere:

- [User](https://github.com/psu-stewardship/scholarsphere/blob/7782afc5dc6ec73ce5c5c2a79747d51f9028d43b/app/models/user.rb)
- [Ability](https://github.com/psu-stewardship/scholarsphere/blob/7782afc5dc6ec73ce5c5c2a79747d51f9028d43b/app/models/ability.rb)
  - adds permissions for creating TinyMCE Assets
  - adds permissions for creating and updating `ContentBlock`
  - defines a PSU-specific admin users test