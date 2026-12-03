---
name: terraform-editor
description: Usar siempre que se quiera crear o modificar un archivo de Terraform.
---

# Terraform Editor

Al generar o modificar archivos de Terraform, deben seguirse las convenciones:

- Tipo de archivo
- Validación de código
- Patrones por proveedor

## Tipos de archivos

Al generar el workspace de Terraform, no deben ser generados archivos adicionales que no estén contemplados en esta guía, a menos que sean solicitados explícitamente.

### locals.tf

Este fichero gestiona las variables locales de Terraform. Unicamente contendrá un único bloque `locals`. Los atributos deben seguir:

- Orden alfabéticamente por el nombre de la variable local.
- Definir solo las variables locales necesarias para evitar redundancia y mejorar la legibilidad.
- Los valores de las variables locales deben ser expresiones claras y concisas.
- Si una variable local se queda huérfana, debe eliminarse.

### main.tf

Este fichero gestiona los recursos principales de Terraform. Unicamente contendrá bloques `resource`, `data`, `module`. Los bloques deben seguir:

- Los nombres de los bloques deben ser `snake_case`.
- Los bloques deben organizarse de manera que los recursos que dependen de otros se definan después de los recursos de los que dependen.
- Los bloques `data` siempre van antes que los bloques `resource` y `module`.
- Si un `data` se queda huérfano, debe eliminarse.
- Los atributos opcionales no deben definirse a menos que se establezca un valor diferente al por valor por defecto, o se solicite explícitamente por el usuario.
- Los atributos no deben usar variables o locales para definir sus valores por defecto, a menos que el usuario lo solicite explícitamente.
- Si se identifica que se están usan variables para valores que pueden cambiar por entorno / ambiente, el resto de valores de ese tipo también deben definirse mediante variables.

Los bloques `import` y `removed` pueden ser añadidos por solicitud explícita. El bloque deben ir antes de los bloques `resource` que correspondan. Al implementar `removed`, consultar si debe ser comentado o borrado el bloque que remueve.

### outputs.tf

Este fichero gestiona las salidas de Terraform. Unicamente contendrá bloques `output`. Solo se generan salidas por solicitud explícita. Los bloques deben seguir:

- Orden alfabéticamente por el nombre de la salida.
- Definir solo las salidas necesarias para exponer información relevante.
- Los valores de las salidas deben ser expresiones claras y concisas.
- `sensitive` debe usarse solo cuando la salida contiene información sensible.
- Si una salida se queda huérfana, debe eliminarse.

### providers.tf

Este fichero gestiona la configuración de los proveedores de Terraform. Unicamente contendrá los bloques `provider`. Los bloques deben seguir:

- Orden alfabéticamente.
- Nombre por defecto del proveedor, salvo que se necesiten múltiples configuraciones del mismo proveedor, en cuyo caso se debe usar `alias`.
- No modificar la versión del proveedor a menos que sea necesario y se haya consultado con el usuario.

### variables.tf

Este fichero gestiona las variables de Terraform. Unicamente contendrá bloques `variable`. Deben  generase unicamente variables por solicitud explícita o para cubrir valores sensibles. Los bloques deben seguir:

- Orden alfabéticamente por el nombre de la variable.
- El orden de los atributos debe ser: `type`,  `sensitive`, `default`, `description`, y `validation`
- `type` debe tener como valor el tipo más restrictivo posible que sea compatible con los valores esperados.
- `sensitive` debe usarse solo cuando la variable contiene información sensible.
- `default` debe usarse solo en la creación de modulo, y cuando se solicite un valor por defecto o predeterminado.
- `description` debe contener una explicación clara y concisa del propósito de la variable.
- `validation` debe usarse para establecer los criterios para los valores de entrada cuando tenga sentido.
- Si una variable se queda huérfana, debe eliminarse.

### versions.tf

Este fichero gestiona la versión de terraform, el versionado de los proveedores y la configuración de backend para el terraform state. Unicamente contendrá un único bloque `terraform`. Los bloques hijos deben seguir el orden:

- `required_version`: El patron a debe ser `>= X.Y.0`. Se debe fijar la ultima version mayor y minor estable.
- `required_providers`:
  - Los proveedores deben ordenarse alfabéticamente.
  - El nombre por defecto debe ser el propio del proveedor. En caso de necesitarse dos configuraciones del mismos proveedor, consultar alias.
  - El patron a debe ser `~> N.0`. Se debe fijar la ultima version mayor estable. Debe ser comprobada siempre que se añada o actualice un proveedor.
- `backend`: Consulta con el usuario.

Una vez establecida la configuración, no se debe modificar a menos que sea solicitada explícitamente. En caso de modificarse, hay que investigar y compartir con el usuario los breaking changes que pueden producir, y esperar respuesta.

## Convenciones de escritura

Al generar o actualizar cualquier bloque, deben seguir:

- Un parámetro de tipo lista con un único elemento, debe escribirse en una sola línea.

Al generar o actualizar bloques para `resource`, `data` y `module`:

- Entre parámetros no debe haber salto de línea, excepto que el siguiente parámetro sea de tipo mapa.
- Cuando los parámetros `depends_on` y `for_each` estén presentes, estos deben colocarse al principio, siguiendo el presente orden: primero `depends_on` y luego `for_each`.

## Validación de código

Para asegurar la calidad y consistencia del código Terraform, se deben seguir los siguientes pasos:

- Ejecutar `terraform fmt` para formatear el código según las convenciones de Terraform.
- Revisar que existe el archivo `.terraform.lock.hcl`. En caso de no existir, ejecutar `terraform init -backend=false` para generarlo.
- Ejecutar `terraform validate` para verificar la sintaxis y la coherencia de la configuración.
- No ejecutes nunca `terraform plan` o `terraform apply` para validar el código, sin solicitud explícita.

## Patrones por proveedor

Cuando se solicite generar código para un proveedor de servicios, no deben ser usados otros proveedores a menos que se solicite explícitamente. Si existe la posibilidad de usar otros proveedores, debe ser consultado con el usuario antes de incluirlos.

- Para el proveedor de AzureRM, usa [AzureRM](references/azurerm-provider.md)
