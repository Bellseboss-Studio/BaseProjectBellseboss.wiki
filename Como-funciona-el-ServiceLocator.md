ServiceLocator es el patron de diseño que vamos a usar para extraer funcionalidades que no dependen de escenas en especificos. Como por ejemplo un sistema de misiones. La cual si es verdad que se requere una escena para iniciarla, pero no significa que deba vivir solamente en esa escena. Por lo que los servicios que encontraras genericos y que no dependan de una escena en especifico estaran en el directorio:

`Assets/Script/ServiceLocatorPath/[Service]`

Listado de Servicios:

- DialogSystem: Sistema de dialogos para mostrar en pantalla
- LoadScene: Sistema creado para cambiar de escenas usando una transicion para no hacer el cambio de un pump