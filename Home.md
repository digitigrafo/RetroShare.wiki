## New orange skin. 

It is not redesign the UI, but is a point where start.

### To use it::

Modify the file:  libresapi/src/webui-src/make-src/build.sh and write at the line 44:

`- cat $src/app/green-black.scss >> $publicdest/app.css`

`+       cat $src/app/orange.scss >> $publicdest/app.css`

Build again libresapi/src/webui-src/make-src/build.sh and run RS.

If you can't see the new skin in this way, mean that RS is looking in a wrong local directory.

Go to the file: libresapi/src/api/ApiServerMHD.cpp  at 76 line:

`-    return RsAccounts::DataDirectory(false) + "/webui";`

`+	return "YOUR_PATH/libresapi/src/webui";`

Run RS.

### Screenshot

![home](http://www.digitigrafo.it/rs/home800.png)
![peers](http://www.digitigrafo.it/rs/peers800.png)
![search](http://www.digitigrafo.it/rs/search800.png)
![settings](http://www.digitigrafo.it/rs/settings800.png)



