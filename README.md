# Betterapp-Update

Öffentlich gehostete Update-Metadaten für die BetterWorld-Desktop-App (Quellcode liegt separat im privaten Repo `Betterapp`).

`version.json` wird von der App periodisch abgerufen (über GitHub Pages):

```json
{
  "version": "1.0.1",
  "downloadUrl": "https://.../BetterWorld-1.0.1.zip"
}
```

Bei einem neuen Release: `version` auf die neue Versionsnummer setzen (muss mit `<Version>` in `BetterWorld.App.csproj` übereinstimmen) und `downloadUrl` auf ein `.zip` mit dem Inhalt von `installer/publish/app` zeigen lassen.
