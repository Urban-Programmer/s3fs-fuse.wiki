
## What is SALT?

Salt is adding random data to your password before it's hashed & stored. Its main purpose to add security to account and defend against pre-hashed attacks.



-> https://www.youtube.com/watch?v=OAJjcVLp5Fs
This video shows how to do it w/o the GitHub repo

## What is a FUSE filesystem?

It's a superspace file system framework, which uses the kernel module (fuse.ko), and library (lib fuse), and mount (fuse mount).
Its purpose is to allow secure, non-privileged mounts. 

## What is RC4?
Is a key-scheduling encryption based method

## How do I mount in debug mode?
s3fs os-proj ~/OperatingSystems/Github-Fuse/mount -o dbglevel=info -f -o curldbg

## What files do I need edit to upload it encrypted?
Modify the s3fs_write

## What files do I need edit to download it encrypted?
Modify the s3fs_read

## How do I convert chars into ASCII?
We can convert char into ASCII by converting char to int