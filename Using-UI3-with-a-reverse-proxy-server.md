UI3 is compatible with reverse-proxy servers, however setting one up is not always trivial.

## Example nginx configuration
[Nginx](https://www.nginx.com/) is commonly used as a reverse proxy server due to its high performance and popularity. 
 Ipcamtalk forum member `midblue` has provided a basic example configuration which I have personally verified to work.

https://ipcamtalk.com/threads/blue-iris-ui3.23528/page-37#post-271159

``` nginx
server {
  listen                    443 ssl;
  server_name               hostname.com;
  #auth_basic                "Username and Password Required";
  #auth_basic_user_file      /etc/nginx/.htpasswd;
  proxy_set_header          X-Forwarded-For $remote_addr;

  ssl                       on;
  ssl_certificate           /etc/ssl/nginx/cert.pem;
  ssl_certificate_key       /etc/ssl/nginx/cert.key;
  ssl_protocols             TLSv1.2 TLSv1.1 TLSv1;

  location / {
    proxy_pass              http://x.x.x.x:8888/;
  }
}
```

## X-Forwarded-For Header
One complication of reverse proxy servers is that all the incoming traffic looks like it is coming from the proxy server.  This can have unwanted side-effects on connection monitoring, logging, LAN authentication, etc.

The example above configures nginx to inject an `X-Forwarded-For` header into web requests to Blue Iris.  Blue Iris has a corresponding option `Use X-Forwarded-For headers` in **Blue Iris Options** > **Web server** tab, **Advanced**.  If you enable this option, Blue Iris will read each client's true IP address from the `X-Forwarded-For` header.  Do not enable this option until you have locked down access to Blue Iris's web server so that only the proxy server (or other trusted LAN hosts) can access it.  A malicious attacker with direct access to Blue Iris's web server could fabricate `X-Forwarded-For` headers to fool Blue Iris into believing the traffic was coming from a trusted IP address, thereby bypassing authentication in some cases.

## HTTP Basic Authentication
The example above has two lines commented out.  If un-commented, these lines tell nginx to require HTTP basic authentication (user name and password).  This is something you might want if, for example, you do not trust the security of Blue Iris's web server and desire an additional layer of protection.  If you wish to use basic authentication, you will need to set up the .htpasswd file referenced in the configuration.  See this for more information: [NGINX Docs | Restricting Access with HTTP Basic Authentication](https://docs.nginx.com/nginx/admin-guide/security-controls/configuring-http-basic-authentication/)

## Hosting under a virtual directory

Use the latest version of Blue Iris 5 for full support of virtual directories.  Limited support is available in earlier versions, primarily causing issues when logging in or out.

You may configure your proxy server to host Blue Iris under a virtual directory by changing the `location /` line of the nginx configuration to something like `location /blueiris/`.  *Be careful to include a `/` before and after your virtual directory name.*

Then, you would access Blue Iris by including a virtual directory in the URL:
`https://example.com/blueiris`
or
`https://example.com/blueiris/`

If you do this, you must also tell Blue Iris about the virtual directory so that its automatic redirect logic can point you at the right place.  In **Blue Iris Options** > **Web server** tab, find the `Virtual` setting.  By default, this has a value of `/` which means there is no virtual directory.  To match the example above, you should enter `/blueiris/` or `blueiris`.  *Again, be careful with usage of `/`.*

Virtual directories are only intended to be used with reverse-proxy servers.  The proxy server is supposed to strip out the virtual directory path before forwarding a request to Blue Iris, such that Blue Iris never sees the virtual directory path in an incoming request.

## Store-and-forward vs video streaming
UI3 streams H.264 video through a long-running HTTP request (using the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) to stream the response).  This streaming method will fail if the proxy server attempts to store-and-forward the response, because this response was designed to be smoothly streamed in realtime.  Fortunately, it is rare for a proxy server to do this by default.

## Content-Security-Policy Header
UI3 loads video and images with a number of different methods, and some of them can be broken if you configure your proxy server to add a **Content-Security-Policy** header to responses without appropriate directives for UI3.  If you get playback errors or missing thumbnails and such, your browser's developer console will probably tell you what is wrong.  It is easiest to just not inject a **Content-Security-Policy** header.  That said, I've been told this works:
```
Content-Security-Policy: default-src 'self' 'unsafe-inline' 'unsafe-eval' blob:; img-src 'self' data:;
```
Although it is untested, this may be a better form:
```
Content-Security-Policy: default-src 'self'; media-src 'self' blob:; img-src 'self' data:;
```
