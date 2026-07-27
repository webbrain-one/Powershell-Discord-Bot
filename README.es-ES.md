# PowerShell-Discord-Bot

## Descripción
Un bot de Discord en PowerShell que puede utilizarse para ejecutar comandos y scripts de PowerShell.

Para un bot más sencillo en un solo archivo, puedes consultar este commit anterior: https://github.com/1-chris/Powershell-Discord-Bot/tree/67d04b6e9854ccb84fabfaacfadc542be13e52ae

## Requisitos
- Probado con PowerShell 7.x
- Creado pensando en Linux, por lo que algunos comandos/scripts incluidos necesitarán ajustes para Windows

## Configuración
1. Asegúrate de tener un token de bot de Discord e invita al bot a tu servidor.
2. Configura las variables dentro del archivo variables.ps1. 
3. Dónde ejecutar el bot:
 - Recomiendo ejecutarlo en un servidor Linux o contenedor.
 - Es posible ejecutarlo dentro de Azure Functions o dentro de Azure App Service 
 -- Nota: Usando ASP, verás que no funciona en el nivel gratuito de Linux ya que no soporta PowerShell 7.x de 64 bits)


### Ejecuta el bot con el siguiente comando

```powershell
./Invoke-DiscordBot.ps1
```

## Comandos Predeterminados

### .enableprefix <nombre del script>
- Habilita un script que escucha el prefijo de comando del bot para que este responda

### .disableprefix <nombre del script>
- Deshabilita un script que escucha el prefijo de comando del bot para que este responda

### .enableunprefixed <nombre del script>
- Habilita un script que se ejecuta con cualquier mensaje enviado a un canal en el que esté el bot

### .disableunprefixed <nombre del script>
- Deshabilita un script que se ejecuta con cualquier mensaje enviado a un canal en el que esté el bot

### "hi " / "hello "
- Responde con un saludo. Esto se incluye como un ejemplo muy básico de cómo crear un comando.

## Scripts Incluidos
- Puedes encontrar los scripts incluidos en las carpetas Logic y Unprefixed.

### Logic
Estos scripts se ejecutan cuando se envía un mensaje a un canal en el que está el bot y el mensaje comienza con el prefijo definido en el archivo variables.ps1.
#### animefind.ps1
- Busca un anime utilizando la API de AniList y devuelve el primer resultado.

#### lookup.ps1 
- Búsqueda de información de IP utilizando ipinfo.io y búsqueda de registros DNS

#### ps.ps1
- Ejecuta comandos de PowerShell y devuelve la salida.
- Permite guardar comandos como scripts personalizados para su uso posterior.
- Estos comandos están restringidos al propietario del bot.

### Unprefixed
Estos scripts se ejecutan cuando se envía un mensaje a un canal en el que está el bot y el mensaje no comienza con el prefijo definido en el archivo variables.ps1.

#### ps.ps1
- Permite utilizar un canal como shell.
- Personaliza el acceso al shell con el archivo variables.ps1.
- Estos comandos están restringidos al propietario del bot.
