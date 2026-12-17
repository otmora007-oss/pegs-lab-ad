# Laboratorio de Active Directory: `pegs.lab`

Laboratorio práctico montado en VirtualBox para simular la administración básica de un dominio Windows en un entorno de soporte técnico y sistemas: controlador de dominio, DNS, unión de equipos cliente, unidades organizativas (OU), grupos de seguridad, directivas de grupo (GPO), verificación y resolución de incidentes.

---

## Arquitectura e infraestructura

El entorno corre en VirtualBox utilizando una red interna aislada llamada `labad`, más un adaptador NAT en el servidor para salida a internet:

| Equipo | Sistema operativo | Rol | Red / IP | DNS |
| :--- | :--- | :--- | :--- | :--- |
| **DC01** | Windows Server 2025 | Controlador de dominio (`pegs.lab` / NetBIOS `PEGS`), AD DS y DNS | `192.168.56.10` (`labad`) + NAT | Local (`DC01`) |
| **Nubes2.0** | Windows 11 Pro | Equipo cliente unido al dominio | `192.168.56.20` (`labad`) | `192.168.56.10` (`DC01`) |

* **Estructura del dominio:**
  * **OU:** `Empleados` (`OU=Empleados,DC=pegs,DC=lab`)
  * **Grupo de seguridad global:** `GG_Soporte`
  * **Usuario de prueba:** `PEGS\prueba` (ubicado dentro de `Empleados` y miembro de `GG_Soporte`)

---

## Directivas de grupo (GPO) implementadas

Ambas políticas son de configuración de usuario y están vinculadas a la OU `Empleados` para que apliquen únicamente a los usuarios dentro de esa unidad organizativa (sin afectar a la cuenta `Administrador`):

1. **`Restringir Panel de Control`**
   * **Ruta:** `User Configuration > Policies > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings` (`Enabled`)
   * **Resultado:** Al intentar ejecutar `control`, el sistema muestra el mensaje de operación cancelada por restricciones del equipo.

2. **`Bloquea Simbolo del sistema`**
   * **Ruta:** `User Configuration > Policies > Administrative Templates > System > Prevent access to the command prompt` (`Enabled`dejando sin configurar el bloqueo de scripts por lotes para aplicar un solo ajuste a la vez)
   * **Resultado:** Al ejecutar `cmd`, aparece el mensaje `The command prompt has been disabled by your administrator`.

---

## Comandos principales utilizados

| Comando | Propósito |
| :--- | :--- |
| `Get-ADDomain` | Consultar información general del dominio |
| `Get-ADOrganizationalUnit -Filter 'Name -eq "Empleados"'` | Verificar existencia y ruta de la OU |
| `New-ADOrganizationalUnit` / `New-ADGroup` | Crear la OU `Empleados` y el grupo global `GG_Soporte` |
| `Add-ADGroupMember` / `Get-ADGroupMember` | Agregar y verificar miembros de `GG_Soporte` |
| `Get-ADUser -Identity prueba \| Move-ADObject ...` | Mover el usuario `prueba` a la OU `Empleados` |
| `gpupdate /force` | Forzar la actualización de directivas en el cliente |
| `gpresult /r /scope user` | Confirmar qué GPO de usuario y grupos aplicaron en la sesión |
| `dcdiag /v` y `dcdiag /test:dfsrevent` | Diagnosticar la salud del controlador de dominio y eventos DFSR |
| `Get-Date` | Comparar sincronización horaria entre `DC01` y `Nubes2.0` (clave para Kerberos) |
| `dir \\pegs.lab\SYSVOL\pegs.lab\Policies` | Confirmar acceso del cliente al recurso `SYSVOL` |

---

## Verificación y pruebas

* **Conectividad y DNS:** Pruebas con `ping` y `nslookup pegs.lab` antes de unir `Nubes2.0` al dominio.
* **Aplicación de GPO:** Ejecución de `gpupdate /force` e inicio de sesión como `PEGS\prueba` para validar el bloqueo real de `control` y `cmd`.
* **Auditoría con RSOP:** Verificación desde PowerShell mediante `gpresult /r /scope user` `Restringir Panel de Control` `Bloquea Simbolo del sistema` `GG_Soporte`
* **Salud del dominio:** Diagnóstico `dcdiag` `DC01` tras un evento `DFSREvent` (evento 2212) por apagado inesperado, el servicio se recuperó y la prueba pasó sin errores.

---

## Problemas encontrados y lecciones aprendidas

* **Congelamiento de `DC01` y restauración de snapshot:** Al volver a un snapshot anterior se perdió la OU, el grupo, la GPO y el movimiento del usuario; fue necesario rehacerlos y documentar cada paso.
* **Fallo en el primer `gpupdate /force` tras restaurar snapshot:** Se descartó problema de acceso a `SYSVOL` y se asoció a un desfase temporal del reloj (Kerberos tolera hasta 5 minutos); al repetir el comando funcionó correctamente.
* **Errores de sintaxis y rutas en PowerShell:** Se corrigieron rutas erróneas (`DC=labs` vs `DC=lab`) y la ejecución de múltiples comandos en una sola línea.
* **Buenas prácticas adoptadas:**
  * Tomar *snapshots* después de cada avance importante.
  * Apagar siempre las máquinas virtuales desde Windows, nunca cerrando la ventana de VirtualBox.
  * Cambiar un solo ajuste a la vez y validar cada cambio con pruebas reales.

---

## Próximos pasos

* Automatizar la creación y gestión de usuarios y grupos con scripts de PowerShell.
* Ampliar las pruebas con nuevas directivas de grupo y escenarios de diagnóstico.
* Conectar el entorno a futuro con **Microsoft Azure** para integrar identidades y servicios de directorio en escenarios híbridos.
