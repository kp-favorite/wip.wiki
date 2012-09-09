```
# List public gists
curl -i -X GET https://api.github.com/gists/public

# List my gists
curl -i -X GET https://api.github.com/users/colmsjo/gists

# Get the contents of a public Gist
curl -i -X GET https://api.github.com/gists/3684023

# Get the rate limit, the limit is 5000 per hour. This is keyed off either your login, your OAuth token, or request IP
curl -i -X GET https://api.github.com/rate_limit

```

## Gist comments

API for comments: http://developer.github.com/v3/gists/comments/

```
# Get the comments for a Gist
curl -i -X GET https://api.github.com/gists/3684138/comments
```



