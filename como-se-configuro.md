# Cómo se configuró

La documentación vive en un repositorio de GitHub y GitBook la importa. Todo el repositorio se preparó por terminal.

## 1. Crear el repositorio (PowerShell, PC con Windows)

```
gh repo create pi1-gitbook --public --add-readme --description "Documentación PI-1 publicada con GitBook"
```

Se comprobó antes que `gh` estaba instalado y con sesión iniciada:

```
gh --version
gh auth status
```

## 2. Descargarlo al disco D

```
cd D:\; gh repo clone lkyjovska/pi1-gitbook; cd pi1-gitbook; dir
```

## 3. Añadir los archivos de documentación

GitBook usa dos archivos especiales:

| Archivo | Para qué sirve |
|---|---|
| `README.md` | Página de inicio |
| `SUMMARY.md` | Índice: define qué páginas hay y en qué orden |

El resto de archivos `.md` son las páginas.

## 4. Subirlo a GitHub

```
git add .
git commit -m "Documentación PI-1 para GitBook"
git push
```

## 5. Conectar GitBook con GitHub

1. Crear cuenta gratuita en GitBook iniciando sesión con GitHub.
2. Crear un espacio nuevo.
3. Abrir **Configure → GitHub Sync** y autorizar la aplicación de GitBook en GitHub.
4. Elegir el repositorio `lkyjovska/pi1-gitbook` y la rama `main`.
5. Importar el contenido desde GitHub.
6. Publicar la web.

{% hint style="success" %}
Después, un cambio hecho en GitHub aparece en GitBook, y uno hecho en el editor de GitBook se guarda en GitHub como un commit.
{% endhint %}
