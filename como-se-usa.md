# Cómo se usa

## Editar desde GitBook

1. Abrir el espacio y elegir la página.
2. Escribir en el editor; con `/` se insertan bloques (tablas, código, avisos).
3. Guardar o fusionar el cambio: GitBook lo envía a GitHub como commit.

## Editar desde GitHub o desde el PC

1. Modificar el archivo `.md` en el repositorio.
2. Subir el cambio con `git push`.
3. GitBook lo detecta y actualiza la página.

## Añadir una página nueva

1. Crear el archivo, por ejemplo `nueva-pagina.md`.
2. Añadirlo a `SUMMARY.md`:

```
* [Nueva página](nueva-pagina.md)
```

## Avisos

GitBook añade bloques de aviso con esta sintaxis:

```
{% hint style="info" %}
Texto del aviso.
{% endhint %}
```

Los estilos disponibles son `info`, `success`, `warning` y `danger`.
