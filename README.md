![ANDES](https://github.com/andes/andes.github.io/raw/master/images/logo.png)

# Plex: UI/UX para ANDES

Plex es un conjunto de componentes de UI/UX para el proyecto ANDES.


## Instalación
1. Crear una nueva aplicación con [angular-cli](https://cli.angular.io/)

    ```
   ng new my-app
   cd my-app
    ```
 
2. Descargar desde npm

    ```
   npm install @andes/plex --save
    ```

3. Crear un nuevo archivo `src/styles.sass` y editarlo para vincular al archivo `.sass` de Plex

    ```less
   @import '~andes-plex/src/lib/styles.sass';
    ```

4. Registrar en `angular-cli.json` los siguiente archivos:

    ```json
   ...
   "styles": [
       "styles.sass",
   ],
   "scripts": [
        "../node_modules/intro.js/intro.js"
    ],
   ...
    ```

5. Modificar `app.component.html` con el siguiente contenido:

    ```html
   <plex-app>  
   </plex-app>
    ```

6. Crear un componente `home.component.ts` con el siguiente contenido:

    ```typescript
   import { Component } from '@angular/core';

   @Component({
      template: 'Hello World',
   })
   export class HomeComponent {
   }
    ```

7. Crear el archivo `app.routing.ts` y registrar el componente:

    ```typescript
   import { Routes, RouterModule } from '@angular/router';
   import { ModuleWithProviders } from '@angular/core';
   import { HomeComponent } from './home.component';

   const appRoutes: Routes = [
     { path: '**', component: HomeComponent } 
   ];

   export const appRoutingProviders: any[] = [];
   export const routing: ModuleWithProviders = RouterModule.forRoot(appRoutes);
    ```

8. En `app.module.ts` importar `PlexModule` y registrar los routings y el servicio `Plex`: 

    ```typescript
   import { BrowserModule } from '@angular/platform-browser';
   import { NgModule } from '@angular/core';
   import { FormsModule } from '@angular/forms';
   import { HttpModule } from '@angular/http';
   import { Plex, PlexModule } from '@andes/plex';
   import { routing, appRoutingProviders } from './app.routing';

   // Components
   import { AppComponent } from './app.component';
   import { HomeComponent } from './home.component';

   @NgModule({
     declarations: [
       AppComponent,
       HomeComponent
     ],
     imports: [
       BrowserModule,
       FormsModule,
       HttpModule,
       PlexModule,
       routing
     ],
     providers: [
       Plex,  
       appRoutingProviders  
     ],
     bootstrap: [AppComponent]
   })
   export class AppModule { }

    ```

9. Correr la aplicacion `ng serve` 

    ```
   ng serve
    ```

10. Navegar hasta `http://localhost:4200` 

## Publicación

La publicación la hace GitHub Actions (`.github/workflows/publish.yml`) con [Trusted Publishing](https://docs.npmjs.com/trusted-publishers) de npm: no hay tokens de npm. El paquete que se publica es el de `dist/`, generado por `npm run build`.

- **Prod:** cada merge a `master` corre semantic-release. Si hay un `feat:`, `fix:` o `BREAKING CHANGE`, crea el tag `vX.Y.Z-beta.N` y el release en GitHub, y publica esa versión en npm. `master` es hoy la línea `9.0.0-beta`, así que sale con el dist-tag `beta` y `latest` no se mueve. Con `ci:`, `docs:`, `chore:`, etc. no se publica nada.
- **Dev:** un pull request con el label `publish-dev` publica un prerelease `X.Y.Z-beta.N.dev.<PR>.<run>` con el dist-tag `dev` (`npm install @andes/plex@dev`). No toca `beta` ni `latest`.
- **Documentación:** el workflow manual `deploy` publica la doc en GitHub Pages. Ya no publica en npm.

`package.json` no se actualiza: la versión se fija al publicar.

Para pasar a la `9.0.0` estable, en `publish.yml` se cambia `branches` a `"['master']"` y `dist_tag` a `latest`.

### Versionado semántico

`MAJOR.MINOR.PATCH`: `PATCH` para arreglos, `MINOR` para funcionalidad nueva compatible, `MAJOR` para cambios que rompen compatibilidad. Al subir una parte, las de la derecha vuelven a cero. Un prerelease agrega `-beta.N` (por ejemplo `9.0.0-beta.9`).

### Conventional commits

El título del PR (con squash merge, el mensaje del commit) define la versión. Formato: `tipo(scope opcional): descripción`, con el tipo en minúscula. El check `pr-title.yml` falla si no se respeta.

| Tipo | Versión |
|---|---|
| `fix:` | patch |
| `feat:` | minor |
| `feat!:` o `BREAKING CHANGE:` en el cuerpo | major |
| `ci:`, `docs:`, `chore:`, `refactor:` | no publica |

```
feat(plex-select): permite crear items on demand
fix(plex-datetime): corrige el validador de fechas
feat!: renombra el input label de plex-text
```
