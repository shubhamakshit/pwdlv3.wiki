# First steps 

## 1. Logging in

This command sends the OTP to your `whatsapp`.

As of now this process is interactive.You can obviously use **bash**/cli scripting to get around this.We have decided to keep this interactive as of now so as to avoid additional arguments to the pwdl.
```
pwdl --login
```

## 2. First run 

Always do a quick `pwdl --verbose` to check if pwdl is functioning properly.

### 1. Checking for 3rd party Dependencies 

This project uses [vsd](https://github.com/clitic/vsd) by [@clitic](https://github.com/clitic).`vsd` is a powerful tool with feature rich cli to download `MPEG-DASH` playlist.

In order to decrypt the encrypted file segments, we use [mp4decrypt](https://www.bento4.com/documentation/mp4decrypt/).

We use [ffmpeg](https://www.ffmpeg.org/) to merge decrypted file segments.

pwdl always checks for `required dependecies (3rd party binary)` at each run. However there is no implementation currently to check if these executables are functioning properly.

However it's mostly not an issue as our post-install scripts (`pwdl.bat` for windows and `setup.sh` for linux) downloads the latest supported versions of ffmpeg (only for linux) and mp4decrypt and vsd from official [pwdlv3_assets](https://github.com/shubhamakshit/pwdlv3_assets) repository.

Make sure it says `Token Valid`.

## 3.Downloading a lecture.

You need to get the video-id of the lecture you wish to download.
