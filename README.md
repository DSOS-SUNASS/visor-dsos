# Visor Integrado DSOS

Portal web estático para centralizar los reportes Power BI de DSOS.

## Archivos

- `index.html`: estructura y funcionamiento del visor. Normalmente no necesitas modificarlo.
- `styles.css`: diseño visual. Normalmente no necesitas modificarlo.
- `iconos.js` e `img/`: dibujos, logo y foto de la entrada. Si agregas un módulo, su dibujo va en `iconos.js` con el mismo `id`.
- `config.js`: nombres, descripciones, estados y enlaces de los reportes. **Este es el archivo que normalmente editarás.**
- `README.md`: estas instrucciones.

## Cómo activar un reporte pendiente

Abre `config.js`.

Busca el reporte. Por ejemplo:

```javascript
{
  id: "intervenciones",
  nombre: "Mapa de Intervenciones MERESE",
  url: "",
  activo: false
}
```

Reemplaza únicamente:

```javascript
url: "",
activo: false
```

por:

```javascript
url: "https://app.powerbi.com/view?r=TU_NUEVO_ENLACE",
activo: true
```

Después guarda el cambio mediante **Commit changes**.

GitHub Pages volverá a publicar automáticamente el visor.

## Publicar por primera vez con GitHub Pages

1. Sube `index.html`, `styles.css`, `config.js`, `iconos.js`, `README.md` y la carpeta `img` al repositorio.
2. Ve a **Settings**.
3. En el menú izquierdo, entra a **Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. En **Branch**, selecciona `main`.
6. En la carpeta, selecciona `/ (root)`.
7. Pulsa **Save**.
8. Espera aproximadamente 1–3 minutos y vuelve a **Settings > Pages** para ver la URL publicada.

El portal está en la organización `DSOS-SUNASS` y el repositorio se llama `visor-dsos`, así que la dirección es:

`https://dsos-sunass.github.io/visor-dsos/`

Las tarjetas MERESE abren los visores de https://visor-merese.pages.dev. Ese sitio solo se deja mostrar dentro de esta dirección: si el portal pasa a otra organización o a un dominio propio, hay que avisar a quien mantiene el visor MERESE.
