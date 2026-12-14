# Nodo Sonda · Recorrido virtual

Visor 3D (three.js) del layout Versión 1 (620 m²) con recorrido guiado, caminata en primera persona,
planta, vista aérea y modo giroscopio para celular.

## Publicar gratis en GitHub Pages

### Opción A: desde el navegador (sin instalar nada)
1. Entra a <https://github.com> e inicia sesión (o crea una cuenta gratis).
2. Arriba a la derecha: **+** → **New repository**. Nombre sugerido: `nodo-sonda`. Déjalo **Public** y pulsa **Create repository**.
3. En el repositorio nuevo pulsa **uploading an existing file**.
4. Descomprime el ZIP y arrastra **todo el contenido** de la carpeta (incluida la carpeta `vendor`) a la ventana. Debe quedar `index.html` en la raíz.
5. Abajo pulsa **Commit changes**.
6. Ve a **Settings** → **Pages**. En *Build and deployment* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)** y pulsa **Save**.
7. Espera 1 o 2 minutos. Arriba de esa misma pantalla aparece la dirección, algo como
   `https://TU-USUARIO.github.io/nodo-sonda/`.

### Opción B: con git
```bash
cd nodo-sonda-pages
git init -b main
git add .
git commit -m "Nodo Sonda recorrido virtual"
git remote add origin https://github.com/TU-USUARIO/nodo-sonda.git
git push -u origin main
# luego: Settings → Pages → Deploy from a branch → main / (root)
```

## Usar el giroscopio
1. Abre la dirección de GitHub Pages en el computador y pulsa **📱 Celular**: aparece un QR que apunta a esa misma dirección.
2. Escanea el QR con la cámara del celular.
3. En el celular pulsa **🧭 Giroscopio** y acepta el permiso de movimiento (iPhone lo pide siempre).
4. Mueve el celular para mirar alrededor. **▲ ▼** caminan; **Recentrar vista** alinea el frente.

Notas:
- Debe abrirse por **HTTPS** (GitHub Pages ya lo es) y directamente en Safari o Chrome, no dentro del navegador de otra app.
- Si el celular no entrega datos de movimiento, el visor lo avisa a los 2 segundos.

## Contenido
- `index.html` visor y lógica del recorrido
- `nodo_sonda_glb_base64.txt` modelo 3D (glTF con compresión Draco, en base64)
- `lightmap.jpg`, `lightmap.json` iluminación global horneada en Blender (Cycles), 4096 px
- `tex/` texturas (alfombra en palmetas, roble, acero cepillado, tela tejida, hoja, corteza) con sus mapas de relieve
- `vendor/` three.js 0.170, decodificador Draco y generador de QR (sin dependencias externas)

## Modo celular
En el celular la pantalla queda limpia: pestaña **MENÚ** en el borde derecho (modos, paradas, plano, giroscopio) y **joystick** a la izquierda para caminar.

## Logo en la pantalla del auditorio
Pon el logo en `/home/claude/logo/sonda.png` y ejecuta `python3 make_screen_tex.py` (genera `tex/aud_screen.jpg`), o reemplaza directamente `tex/aud_screen.jpg` (relación 2.3:1, p. ej. 2300×1000 px).
