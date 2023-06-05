In the Getting started section, we learned about the `create` command to generate a new endpoint. However, you'll often need to tweak its settings to fill your needs. quartz got you covered!

## Modular endpoint management

To use this commands, you'll have to be using an endpoint with the `quartz use` command, as demonstrated in the Getting started.

### URL

Under the `url` subcommands, you can print out the defined URL:

```bash
quartz url --get
# http://httpbin.org/get
```

To change its value, use the `--set` command:

```bash
quartz url --set https://api.example.com/hey
```

### Method

Changing the request method goes the same way.

```bash
quartz method --get
# GET

quartz method --set PATCH
```

### Headers

You can easily add and remove headers with the `--add` and `--remove` flags. They can be passed multiple times in a single quartz invocation.

```bash
quartz headers --add 'X-API-KEY: mysupersecretkey' --add 'X-API-TOKEN: secrettoken' --remove Accept
```

In this example, we added both `X-API-KEY` and `X-API-TOKEN` headers. They must be used in `key: value` format to work properly. We also removed the `Accept` header by passing its key to the remove flag. Pretty handy!

You can also list the currently configured headers:

```bash
quartz headers --list
```

## Edit as a file

Most of the endpoint's configurations reside in a single file and can be edited in a text-editor of your choice (see `config`). The command below will launch the configured editor with the file.

```bash
quartz edit
```

Now you should be inside the file, and all you need to do is modify and close it. If you want to specify an editor for this time only, you can do so with the `--editor` flag:

```bash
quartz edit --editor emacs
```

### Body

Sometimes we'll have our body ready-to-go in another file. For that case, the body command comes with an stdin flag to expect this kind of situation.

```bash
cat /path/to/file.json | quartz body --stdin
```

This command will overwrite any existing body content. Be careful!

We can see our body by using the print flag:

```bash
quartz body --print
```

```json
{
  "example": "hello"
}
```

#### Manually editing

The previously demonstrated `edit` command does not contain any body reference for us to edit. That is because the body will reside in a separate file. Don't worry, the body command is also ready for that with the edit flag:

```bash
quartz body --edit
```

This works the same as the edit command by opening your preferred editor with the body file.