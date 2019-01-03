We store all our images in a distributed object storage. To get access, just do the following:

* *_**__First__** get the image id from the Trademark document in the "ImageId" field, then with a simple GET request like so:_*

```shell
shell> curl --dump - https://vpn.inventa.com:10001/5,027a3d0bcc02",

HTTP request sent, awaiting response... 200 OK
Length: 17028 (17K) [image/png]
Saving to: ‘5,02a04169c2f0’
```

*_If you want to get a scaled version of an image, you can add some params:_*
```
//note: replace the comma in the image id with "/" to access this feature

https://vpn.inventa.com:10001/5/027a3d0bcc02.jpg?height=200&width=200
https://vpn.inventa.com:10001/5/027a3d0bcc02.jpg?height=200&width=200&mode=fit
https://vpn.inventa.com:10001/5/027a3d0bcc02.jpg?height=200&width=200&mode=fill
```

That's it :thumbsup: