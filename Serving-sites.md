Once Valet+ is installed, you're ready to start serving sites. Valet+ provides a command to help you serve your sites: `valet park`. Which will register the current working directory as projects root. Generally this directory is `~/sites`.

1. Create a `sites` directory: `mkdir ~/sites`
2. `cd ~/sites`
3. `valet park`

That's all there is to it. Now, any project you create within your "parked" directory will automatically be served using the http://folder-name.test convention.

For example:

1. `mkdir ~/sites/example`
2. `cd ~/sites/example`
3. `echo "<?php echo 'Valet+ at your service';" > index.php`
4. Go to `http://example.test`, you should see `Valet+ at your service`

## Domain Alias / Symlinks

Display all of the registered symbolic links based on the current folder.:

```
valet links
```

Add new alias:
```
valet link <domain>
```

For example:

```
valet link yourproject2
```

Will create a symbolic link to the current folder `yourproject2.test`.

Remove alias:
```
valet unlink <domain>
```

For example:

```
valet unlink yourproject2
```

## Subdomains

You can manage subdomains for the current working directory using:

```
valet subdomain list
```

```
valet subdomain add <subdomain>
```

For example:

```
valet subdomain add welcome
```

Will create `welcome.yourproject.test`.

