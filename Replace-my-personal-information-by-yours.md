As state in the repository description, those scripts are intended for my personal computer and thus set variables accordingly to my personal informations. But, fear nothing if you want to use yourself this, here is what you have to replace with your own information:

* [Git information](https://github.com/rafamanzo/pcsetup/blob/master/group_vars/all/git.yml)
* [Notebook flag](https://github.com/rafamanzo/pcsetup/blob/master/burn-e.yml#L5)
  - `ps_ac_string` and `ps_bt_string` overrides the [assault](https://github.com/NuckChorris/assault/tree/master/awesomewm#configuration-options) defaults
* Wifi toggle workaround flag
  - You may need [it](https://github.com/rafamanzo/pcsetup/blob/deprecate_wall_e/wall-e.yml#L6) if your wifi toogle key does not work
  - Deprecated together with WALL-E
* [Printer driver](https://github.com/rafamanzo/pcsetup/blob/master/roles/common/tasks/cups.yml#L14)
  - It should not interfere with other printers setup, but you may wish to save its space
* Encrypted files
  - You should remove and [create](http://docs.ansible.com/ansible/playbooks_vault.html#creating-encrypted-files) new files accordingly to the `.sample` files at the same location structure
    * `pcsetup/roles/common/vars/private_key.yml`
* [`workspace` role](https://github.com/rafamanzo/pcsetup/tree/master/roles/workspace)
  - It contains software relative to what I'm currently working
  - Should change frequently
  - Specially, you may not want to:
    * [clone my git submodules repository called `workspace`](https://github.com/rafamanzo/pcsetup/blob/master/roles/workspace/tasks/main.yml#L2)
    * install my [MSc's development dependencies](https://github.com/rafamanzo/pcsetup/blob/master/roles/workspace/tasks/msc_dependencies.yml)
* [Locales](https://github.com/rafamanzo/pcsetup/blob/master/roles/common/tasks/locale.yml)
  - Here I set the main locale to enGB with ptBR as an alternative
  - The default keyboard layout is `br-abnt2` (the [AwesomeWM role](https://github.com/rafamanzo/pcsetup/blob/master/roles/awesomewm/templates/rc/menu.lua.j2#L13) enables to change it to `us` at runtime)
* Redshift's manual [location](https://github.com/rafamanzo/pcsetup/blob/master/roles/common/files/redshift.conf#L46)
  - I live and work in São Paulo, but you might not or want something more complex like geoclue2
* [SSH config](https://github.com/rafamanzo/pcsetup/blob/master/roles/ssh/files/config)
  - It is set according to my preferences. Review it and modify!
  