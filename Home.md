# Vault Cookbook Wiki

## Known Errors
> Error executing action \`create\` on resource 'vault_config[/home/vault/.vault.json]'

This error is caused by the recipe expecting TLS to be enabled. You can fix this in your Vagrantfile by making the following Ruby hash available to your Chef provisioner:

    chef.json = {
      'vault' => {
        'config' => {
          'tls_disable' => 'true',
        }
      }
    }
