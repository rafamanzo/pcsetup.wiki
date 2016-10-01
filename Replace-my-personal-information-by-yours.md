As state in the repository description, those scripts are intended for my personal computer and thus set variables accordingly to my personal informations. But, fear nothing if you want to use yourself this, here is what you have to replace with your own information:

* [Git information](https://github.com/rafamanzo/pcsetup/blob/master/roles/common/vars/main.yml)
* [Notebook flag](https://github.com/rafamanzo/pcsetup/blob/master/wall-e.yml#L5)
* Wifi toggle workaround flag
* [Printer driver](https://github.com/rafamanzo/pcsetup/blob/master/roles/common/tasks/cups.yml#L14)
  - It should not interfere with other printers setup, but you may wish to save its space
* Encrypted files
  - You should remove and [create](http://docs.ansible.com/ansible/playbooks_vault.html#creating-encrypted-files) new files accordingly to the `.sample` files at the same location structure
    * `pcsetup/roles/common/vars/private_key.yml`
* [`workspace` role](https://github.com/rafamanzo/pcsetup/tree/master/roles/workspace)
  - It contains software relative to what I'm currently working
  - Should change frequently