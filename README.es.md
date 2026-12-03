[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | **🇪🇸 Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Fatture

![Fatture: fotografía, analiza, archiva tus tickets](docs/screenshot-fatture-es.png)

![Demo Fatture: fotografía, analiza, revisa, archiva, paso a paso](docs/demo-fatture-es.gif)

Web app, tu **archivo local de facturas y tickets**: fotografía el ticket, pega el texto, extracción automática de proveedor, fecha, importe e IVA — con aviso de datos sensibles, total del mes, gráfico mensual, búsqueda por etiquetas y exportación CSV/TXT. Todo queda en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 🧾 Análisis del texto pegado: proveedor, fecha (ES + ISO), importe (€ 1.234,56 / 1,234.56), IVA (ES + prefijos UE)
- ⚠️ Aviso de datos sensibles (IBAN, teléfonos, documentos) antes de guardar
- 📷 Foto del ticket adjunta (comprimida, con límite), gráfico de barras mensual, búsqueda por etiquetas
- 📤 Exportación CSV/TXT, 🌐 5 idiomas, cero dependencias, instalable, 100% sin conexión

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Fatture.git
cd BoduareLabs-NEW-Fatture
```

1. Abre `index.html` (o `python3 server.py`).
2. \+ Nueva: fotografía, pega el texto, pulsa Analizar, revisa, Guarda.
3. El Archivo muestra el total del mes y el gráfico; Buscar filtra por texto o etiqueta.

## Privacidad

Todo queda en tu dispositivo (localStorage). Documentación interna en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
