## Autor King Pitiki OFC | Hack Purgatory
## Licencia y Aviso Legal
Este proyecto se publica únicamente con fines de investigación, aprendizaje e ingeniería inversa. Su contenido está destinado al estudio del funcionamiento interno de aplicaciones Android, la seguridad informática y el análisis de software.

No se promueve ni se autoriza el uso de este proyecto para infringir derechos de autor, eludir mecanismos de protección, distribuir software modificado sin autorización o realizar actividades que vulneren la legislación vigente o los términos de servicio de terceros.

Cada usuario es el único responsable del uso que haga de la información y herramientas aquí presentadas.

© 2026 King Pitiki OFC | Hack Purgatory. Todos los derechos reservados.

## Tutorial

-> extraer en formato .apk la aplicación de Duolingo en su última versión actual 6.87.6

-> matar verification de firma con la herramienta MT Manager.

```
clave de firma: predeterminado
esquema: V1+V2+V3
usar versión mejorada [activa]
```

-> Dentro de los archivos internos que componen la aplicación de Duolingo.apk eliminar los archivos:

```DebugProbesKt.bin 
androidsupportmultidexversion.txt
app-update-ktx.properties
app-update.properties 
billing.properties
client_analytics.proto
core-common.properties
firebase-analytics.properties
firebase-encoders-proto.properties
firebase-encoders.properties
firebase-iid-interop.properties
firebase-measurement-connector.properties
googleid.properties 
integrity.properties
messaging_event.proto 
messaging_event_extension.proto
play-services-ads-api.properties
play-services-ads-identifier.properties
play-services-ads.properties
play-services-appset.properties
play-services-auth-api-phone.properties
play-services-auth-base.properties
play-services-auth-blockstore.properties
play-services-auth.properties
play-services-base.properties
play-services-basement.properties
play-services-cloud-messaging.properties
play-services-cronet.properties
play-services-fido.properties
play-services-identity-credentials.properties
play-services-location.properties
play-services-measurement-api.properties
play-services-measurement-base.properties
play-services-measurement-impl.properties
play-services-measurement-sdk-api.properties
play-services-measurement-sdk.properties
play-services-measurement.properties
play-services-places-placereport.properties
play-services-stats.properties
play-services-tasks.properties
review-ktx.properties 
review.properties 
stamp-cert-sha256 
user-messaging-platform.properties

```

-> eliminar el archivo audience_network.dex en la carpeta assets:

```
assets/audience_network.dex
```

-> y eliminar las carpetas:

```
com
google
kotlin
org
src
```

-> importar patch1 a classes7.dex
```
com/duolingo/plus/dashboard/b
eih
h7q
pcq
```

-> importar patch2 a classes4.dex
```
mfe
nep
zhp
```

-> importar patch3 a classes.dex
```
com/duolingo/data/user/User
dvl
jqa
kul
```

-> guardar y firmar la ampliación

```
clave de firma: predeterminado 
esquema: V3 (Android 9.0+)
```
-> Finalmente se desinstala la aplicación original de Duolingo (si ya está instalado) y se instala el Duolingo modificado (aceptar los permisos de instalar de todas formas)



