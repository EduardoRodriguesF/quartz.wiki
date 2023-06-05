## Initializing a quartz project

quartz uses your file system to generate and manage endpoint configurations. To initialize its essentials file, run the following command:

```bash
quartz init .
```

This creates a new `.quartz` directory in your current directory. If you have Git on the specified path, quartz will also update your `.gitignore` with the following lines:

```
# Quartz
quartz/user
```

It ensures that no unnecessary files are added to your Git project.

## Endpoints

In quartz, *everything* is an endpoint. And endpoints can have child endpoints as well! The layout possibilities are infinite. Let's see how we can make use of some of the basic commands.

### Creating a new endpoint

To create a new endpoint, we can use the `create` command and pass an **specification** as argument. We'll talk more about specifications later. To make things easier, quartz provides all essential configuration flags to create an endpoint right away.

```bash
quartz create /get --method GET --url http://httpbin.org/get --header 'Accept: application/json'
```

### Using endpoints

Most quartz commands will require us to **use** an endpoint to operate on it. This is basically the same idea as `git checkout` to another branch to get work done. Now that we have created our endpoint, we can use it with the `quartz use <endpoint>` command:

```bash
quartz use /get
# Switched to /get endpoint
```

### Sending an endpoint request

Now that we are using our endpoint, we can make a request with it:

```bash
quartz send
```

Once the request is done, you should receive the status code and the response body in your standard output:

```
Status: 200 OK
{
  "args": {},
  "headers": {
    "Accept": "application/json",
    "Host": "httpbin.org",
    "X-Amzn-Trace-Id": "Root=1-647d5fba-4e31a71660e5139538622a1e"
  },
  "origin": "187.56.16.156",
  "url": "http://httpbin.org/get"
}
```


