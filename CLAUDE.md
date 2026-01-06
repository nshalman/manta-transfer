I long time ago I wrote this very terse blog post:

I generate a signed URL:
```
msign -m PUT ~~/stor/where/you/want/it
```

The other person uploads to that location:
```
curl -X PUT -T some_file $signed_url
```
Reference: https://blog.shalman.org/manta-blind-drop/

The significant feature I want to point out is that while I have to have the special `msign` binary on my machine, the other person only needs curl to be able to upload.
In theory I imagine I could also generate a signed `GET` URL and allow downloading of that file from an otherwise private URL on another machine again only using curl.

I would like us to write some tools that I can run on my machine that generates copy-and-paste compatible commands that can be run on other machines that have only bash and curl as requirements.

In particular we have my computer with msign, a "source" computer with curl and bash
and a "destination" computer also with curl and bash.

We should run a first command which should set up a destination directory using a uuid (I guess some sort of uuid generation binary can be expected on my computer) and signs a URL and then emits a curl command that utilizes a predermined environment variable to be copied and run on the source computer. e.g.

```
$ manta-transfer create
# uuid=3769442F-CE21-4668-A5F1-C8A15705917B
# mmkdir ~~/stor/$uuid
# msign -m PUT ~~/stor/$uuid -> https://some.manta.domain/stor/$uuid?signed_url_stuff_here
TRANSFER_UUID=$uuid
On the source computer do:
FILE=/path/to/file/to/upload
then paste this command:
curl -X PUT -T ${FILE?} 'https://some.manta.domain/stor/$uuid?signed_url_stuff_here'
```

```
manta-transfer ${TRANSFER_UUID?}
#url=msign -m GET ~~/stor/${TRANSFER_UUID?}
On the destination computer please run:
curl '$url' > destination
```

The above is only a rough sketch. For now I think we should just do this in bash.
