# Spartacus storefront snapshot builds

Snapshot builds for the Spartacus storefront library

The sources for this package are in the `storefront` library of the [cloud-commerce-spartacus-storefront](https://github.com/SAP/cloud-commerce-spartacus-storefront) repo. Please file issues and pull requests against that repo.

Information about snapshot builds can be found [here](https://github.com/SAP/cloud-commerce-spartacus-storefront/blob/develop/docs/snapshot_builds.md)

## License

Copyright (c) 2019 SAP SE or an SAP affiliate company. All rights reserved. This file is licensed under the Apache Software License, v. 2 except as noted otherwise in the [LICENSE](https://github.com/SAP/cloud-commerce-spartacus-storefront-storefront-builds/blob/master/LICENSE) file

## Ficha del proyecto

Paquete del storefront Avon basado en Angular y Spartacus, con componentes CMS, navegación y layout.

### Contenido

- [esm2015](./esm2015), [cms-components](./cms-components), [shared](./shared), [cms-structure](./cms-structure), [package.json](./package.json).

### Uso

Consulta [package.json](./package.json) para comprobar los requisitos de Node.js y los scripts disponibles en esta revisión.

### Origen

- [Repositorio de origen](https://github.com/mac2394q/avon-storefront-prod-angular-v5.0)

<!-- station-x-repository-guide:start -->

## Guía de esta copia

### Qué contiene esta revisión
[BUILD_INFO](./BUILD_INFO) identifica la compilación y [package.json](./package.json) describe el paquete. [esm2015](./esm2015), [fesm2015](./fesm2015) y [bundles](./bundles) contienen los formatos de distribución. [public_api.d.ts](./public_api.d.ts) y [storefront-config.d.ts](./storefront-config.d.ts) sirven de referencia para integración TypeScript.
### Integración
Consulta la versión de Angular y Spartacus del proyecto consumidor antes de instalar el paquete. Revisa [cms-components](./cms-components), [cms-structure](./cms-structure) y [layout](./layout) para localizar el componente o comportamiento que buscas.
### Verificación del consumidor
Comprueba la resolución de dependencias, la importación del API público y la renderización del componente en una aplicación compatible. El manifiesto de esta revisión se usa como paquete y carece de scripts propios de compilación.

<!-- station-x-repository-guide:end -->
