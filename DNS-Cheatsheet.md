### dig Commands

#### List all DNS records

```cmd
dig +nocmd EXAMPLE.COM any +multiline +noall +answer
```

> Note: this will not list `CNAME` records, [see here](http://serverfault.com/a/294370)