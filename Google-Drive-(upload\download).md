# Upload files

**1. SSH on to your linux box and [download](https://github.com/gdrive-org/gdrive#downloads) the Linux version of gdrive from GitHub.**

```console
wget https://docs.google.com/uc?id=0B3X9GlR6EmbnWksyTEtCM0VfaFE&export=download
```

**2. Rename this file to "_gdrive_".**

```console
mv uc\?id\=0B3X9GlR6EmbnWksyTEtCM0VfaFE gdrive
```

**3. Assign this file executable rights.**

```console
chmod +x gdrive
```

**4. Install the file to your usr folder.**

```console
sudo install gdrive /usr/local/bin/gdrive
```

**5. You’ll need to tell Google Drive to allow this program to connect to your account. To do this, run the gdrive program with any parameter and copy the text it gives you to your browser. Then paste in to your SSH window the response code that Google gives you.Run the following.**

```console
gdrive list
```


***


>
> ### You can see that 
>```console
>[user@server ~]$ gdrive list
>Authentication needed
>Go to the following url in your browser:
>https://accounts.google.com/o/oauth2/auth?access_type=offline&client_id=33335136212053->fwerwerwgtyleh45fnsyrsderrg23.apps.googleusercontent.com&redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&response_type=c>ode&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive&state=state
>
>Enter verification code:
>
>```
> 


***


**6. YOU ARE DONE! Now you can upload files as required.**

```console
gdrive upload backups.tar.gz
```


***


[Source link](https://olivermarshall.net/how-to-upload-a-file-to-google-drive-from-the-command-line/)


***

***
# Download

```console
wget https://raw.githubusercontent.com/pavanjadhaw/gdown.pl/master/gdown.pl && chmod u+x gdown.pl
```

```console
./gdown.pl "link_to_file" file.mp4
```