# Proveedor de AzureRM

## Configuración del proveedor

La plantilla por defecto para la configuración del proveedor es:

```hcl
provider "azurerm" {
  subscription_id = "<SUBSCRIPTION_ID>"
  features {}
}
```

- subscription_id no es un valor sensible.

## Patrones de los recursos

Los recursos generados o actualizados siempre deben:

- Tener como primeros atributos y siguiendo el siguiente orden: `name`, `resource_group_name`, `location`, `tags`. Si algún atributo no está soportado por el recurso en cuestión, se omite.

- Si existe algún `resource` o `data` de tipo `azurerm_resource_group`:
  - Los atributos `location` y `tags` deben definirse sin uso de locales.
  - El resto de recursos deben heredar los atributos `resource_group_name`, `location` y `tags` del `resource` o `data` correspondiente.
  - En caso de que se definan múltiples `azurerm_resource_group`, se debe consultar con el usuario cuál utilizar para los recursos que heredan sus atributos. Se le debe permitir escoger la opción de elegir si uno para todos los recursos o seleccionar individualmente. No asumir como contexto la selección, cada nueva solicitud debe ser consultada nuevamente.

## Nomenclatura

Los nombre de los recursos y los nombre de los bloques son cosas diferentes y deben tener nombres diferentes. Por definición:

- El nombre del recurso es el atributo `name` dentro del bloque de recurso.
- El nombre del bloque de recurso es el identificador propio del bloque, y afecta los bloques: `resource`, `data` y `module`.

## Configuraciones por defecto

Al generar recursos deben seguir patrones por defecto:

- Los recursos que lo soporte deben tener deshabilitado el acceso público.

Para ámbitos específicos, se deben seguir configuraciones adicionales según el tipo de recurso.

### Web App / Function App

- Las variables de entorno no pueden recibir valores sensibles directamente o por variable de Terraform, debe usarse referencias a Key Vault siempre.

### Storage Account

- Deben tener deshabilitado el acceso público.

### Virtual Machine

- Deben usar credenciales de usuario y contraseña.

### Virtual Network

- Deben tener deshabilitado el acceso público.

