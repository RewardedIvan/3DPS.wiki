## Experimental warning
I would recommend you do this, but as of right now it's super unstable and may not even work. I will remove this warning after I get it working.
1. [On the client](#client)
2. On the server
   1. [Using docker](#docker)
   2. [The "normal" way](#normalway)

## On the client <a name="client"></a>
1. Enter the "3DPS Client" directory and rename the executable from "3Dash PS" to "3Dash PS TLS"
2. That's it :D

## On the server using docker <a name="docker"></a>
If you have built the image already do `docker stop (container)`, `docker rm (container)` if there is one and `docker image rm (the image)`

#### Anyway
1. Go to the private_server directory
2. Open setup.sh with your favorite text editor
3. Remove the `#` before `#openssl` and save & exit
4. Open 3dps.go and scroll down to `//# Listen And Serve`
5. Remove the // before `error := http.ListenAndServeTLS` and put `//` before `error := http.ListenAndServe`, also save & exit
6. Rebuild the docker image......
7. All should be fine :D

## The normal way <a name="normalway">
1. Go to the private_server directory
2. Open 3dps.go with your favorite text editor and scroll down to `//# Listen And Serve`
3. Remove the `//` before `error := http.ListenAndServeTLS` and put `//` before `error := http.ListenAndServe`, also save & exit
4. `openssl req -x509 -nodes -newkey rsa:2048 -keyout TLS.key -out TLS.crt -days 69420 -subj "/C=EA/ST=Planet/L=Earth/O=Global Security/OU=IT Department/CN=3DPS"` openssl should be install by default on every platform
5. `go run 3dps.go`
6. All should be fine :D

As always make a help issue if something goes wrong, please look at the FAQ first, unless you know what your doing and absolutely sure it's a bug, then report it as a **bug**