# 🧠 AI-Powered Todo List

Una aplicación de gestión de tareas inteligente que utiliza Inteligencia Artificial para combatir la parálisis por análisis. Este proyecto no solo permite listar tareas, sino que **descompone automáticamente objetivos complejos en pasos accionables y manejables**.

![Project Status](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-MIT-blue)

## ✨ Características Principales

* **Desglose de Tareas con IA:** Ingresa una meta compleja (ej: "Aprender Rust") y el agente de IA generará un plan de acción paso a paso.
* **Gestión de Estado en Tiempo Real:** Actualizaciones instantáneas de tareas completadas y pendientes.
* **Interfaz Minimalista y Veloz:** Gracias a la arquitectura de Islas de Astro.
* **Backend Edge-Ready:** API ultraligera construida con Hono.

## 🛠️ Tech Stack

El proyecto utiliza una arquitectura moderna enfocada en el rendimiento y la escalabilidad serverless:

* **Frontend:** [Astro](https://astro.build/) (Renderizado híbrido y componentes interactivos).
* **Backend / API:** [Hono](https://hono.dev/) (Framework web ligero para el Edge).
* **Base de Datos:** [Supabase](https://supabase.com/) (PostgreSQL + Auth).
* **Infraestructura & Hosting:** [Netlify](https://www.netlify.com/) (Hosting de estáticos y Serverless Functions).
* **IA:** Gemini API

## 🚀 Instalación y Configuración Local

Sigue estos pasos para levantar el proyecto en tu entorno local.

### Prerrequisitos

* Node.js (v24)
* Cuenta en Supabase y Netlify

### 1. Clonar el repositorio

```bash
git clone [https://github.com/tu-usuario/ai-todo-list.git](https://github.com/tu-usuario/ai-todo-list.git)
cd ai-todo-list