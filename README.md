# Cuenta Regresiva - Rural

Una aplicación web de cuenta regresiva con estilo Apple Clock, diseñada para mostrar el tiempo restante hasta el 22 de diciembre de 2026.

## 🚀 Características

- ⏱️ Cuenta regresiva en tiempo real (días, horas, minutos, segundos)
- 🎨 Diseño minimalista inspirado en la UI del reloj de Apple
- 📱 Completamente responsive
- ⚙️ Configurable mediante archivo JSON
- 🌙 Tema oscuro elegante

## 📦 Instalación

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# Compilar para producción
npm run build
```

## ⚙️ Configuración

Puedes modificar la fecha objetivo y los textos editando el archivo `public/config.json`:

```json
{
  "targetDate": "2026-12-22T00:00:00",
  "title": "Fin de la Rural",
  "description": "Cuenta regresiva hasta el fin del servicio"
}
```

## 🎨 Características de Diseño

- Tipografía SF Pro Display (sistema Apple)
- Números grandes y legibles con peso ultraligero (200)
- Animaciones suaves y transiciones
- Fondo negro puro con texto blanco
- Efectos de sombra sutiles para profundidad

## 🛠️ Tecnologías

- Vue 3 (Composition API)
- Vite
- CSS moderno con animaciones

## 📱 Responsive

La aplicación se adapta perfectamente a:

- Desktop (1920px+)
- Tablet (768px - 1024px)
- Mobile (320px - 767px)

¡Disfruta viendo cómo pasa el tiempo hasta el gran día! 🎉
