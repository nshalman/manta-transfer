# manta-transfer

Transfer files between machines via Manta using only `curl` and `bash` on the remote ends.

## Prerequisites

On your machine (the coordinator):
- `msign` - Manta URL signing tool
- `mmkdir` - Manta directory creation tool
- `uuidgen` - UUID generation (standard on macOS/Linux)

On source/destination machines:
- `curl`
- `bash`

## Usage

### Create a new transfer

```bash
manta-transfer create
```

This will:
1. Generate a unique UUID for the transfer
2. Sign a PUT URL for uploading
3. Output a `curl` command to copy and run on the source machine

### Get download instructions

After the file has been uploaded, run:

```bash
manta-transfer <UUID>
```

This outputs a `curl` command to copy and run on the destination machine.

## Example Workflow

On your machine:
```bash
$ manta-transfer create
Transfer created: 3769442F-CE21-4668-A5F1-C8A15705917B

On the source computer, set the file path and run:

FILE=/path/to/file/to/upload
curl -T "${FILE?}" 'https://us-central.manta.mnx.io/.../3769442F-CE21-4668-A5F1-C8A15705917B?sig=...'

Then run 'manta-transfer 3769442F-CE21-4668-A5F1-C8A15705917B' to get download instructions.
```

On the source machine:
```bash
$ FILE=/path/to/myfile.tar.gz
$ curl -T "${FILE?}" 'https://us-central.manta.mnx.io/.../3769442F-CE21-4668-A5F1-C8A15705917B?sig=...'
```

Back on your machine:
```bash
$ manta-transfer 3769442F-CE21-4668-A5F1-C8A15705917B
On the destination computer, run:

curl 'https://us-central.manta.mnx.io/.../3769442F-CE21-4668-A5F1-C8A15705917B?sig=...' > downloaded_file
```

On the destination machine:
```bash
$ curl 'https://us-central.manta.mnx.io/.../3769442F-CE21-4668-A5F1-C8A15705917B?sig=...' > downloaded_file
```

## Reference

Based on: https://blog.shalman.org/manta-blind-drop/
