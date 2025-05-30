Users must patch their vatSys installation to replace the status.txt and fsd-jwt endpoints.

Additionally, since the VATSIM status.txt endpoint is cached in the individual controller Profiles, one must create a new Profile or edit an existing Profile.xml:

```
C:\Users\<your username>\Documents\vatSys Files\Profiles\<your profile>\Profile.xml
```

Delete the `<VATSIMStatus>` block.