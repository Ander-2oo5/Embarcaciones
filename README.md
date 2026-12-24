# ⛵ Sistema de Gestión de Embarcaciones — React + TypeScript

Aplicación web *frontend* para el registro, consulta y administración de embarcaciones, construida con **React, TypeScript, Bootstrap, React Router y Axios**.

---

## 🏗️ Arquitectura de Componentes

```mermaid
flowchart LR
    A[App.tsx + Router] --> B[EmbaForm.tsx<br/>Alta / Edición]
    A --> C[EmbaList.tsx<br/>Listado y Gestión]
    B & C --> D[types.ts<br/>Modelos TS]
    B & C --> E[API REST / Axios]
```

## ✨ Funcionalidades Principales
- **Registro y edición (`EmbaForm`):** Formulario estructurado para gestionar datos de embarcaciones.
- **Listado y navegación (`EmbaList`):** Vista tabular/tarjetas con **Bootstrap** y enrutamiento mediante **React Router**.
- **Tipado fuerte (`types.ts`):** Contratos de datos en **TypeScript** e integración con **Axios**.

## 🛠️ Stack Técnico
`React` · `TypeScript` · `Vite` · `Bootstrap` · `React Router` · `Axios`

## ⚙️ Ejecución Local

```bash
git clone https://github.com/Ander-2oo5/Embarcaciones.git
cd Embarcaciones
npm install
npm run dev
```

## 👤 Autor
**Andersson Jaren Flores Ruiz** — Egresado de Ingeniería de Sistemas | Full Stack Developer & Data Analyst  
🌐 [andersonfloresruiz.vercel.app](https://andersonfloresruiz.vercel.app) · 🐙 [github.com/Ander-2oo5](https://github.com/Ander-2oo5)
