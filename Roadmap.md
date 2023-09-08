The development of the service is split into smaller units which are then groupped into milestones.

### Milestone I – basic functionality

* ~~shows static public paste from the database by ID~~ ([b1a58ad](https://github.com/PyryL/toothpaste/commit/b1a58ade13ab4ccb751c7b4b399a83cbe944e843))
* ~~new pastes can be created by anonymous users (and cannot be further edited)~~ ([c889d0e](https://github.com/PyryL/toothpaste/commit/c889d0eabb7cc12916c208db3fe1853945ad98ef))

### Milestone II – editing

* users can sign up and log in
* paste created by a logged-in user can be edited later
* paste has publicity value (listed on the front page / accessable with token / only visible to owner)

### Milestone III – collaboration

* paste created by an anonymous user can be edited and removed later with owner-level token
* editors can create edit-level tokens
* viewers can write and see chat messages
* logged-in users can vote

### Milestone IV – final touches

* paste can be encrypted
* loggen-in user can optionally start using two-factor authentication
* improved user interface
