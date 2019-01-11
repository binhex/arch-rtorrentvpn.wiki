If your nginx powered arch-rtorrentvpn is behind *another* nginx reverse proxy and you're trying to use PHP, you might find that the front most nginx is trying to process php files on the arch-rtorrentvpn. The solution seems to be a simple `^~` in your `location /rutorrent` block, like...

```
location ^~ /rutorrent/ {
  proxy_pass http://192.168.1.2:9080/;
}
```