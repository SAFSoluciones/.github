# 
Configuraciones globales y plantillas predeterminadas (Templates) para toda la organización.

# ⚙️ .github - SAFSoluciones

Este es un repositorio especial de la organización. Contiene plantillas y estándares de "Community Health" que se aplican automáticamente a **todos los repositorios** públicos y privados de la organización **SAFSoluciones**.

> **Nota:** GitHub utiliza los archivos de este repositorio como valores predeterminados cuando no existen archivos específicos en un proyecto individual.

---

## 📂 Contenido Actual

### 1. Plantilla de Pull Request (`pull_request_template.md`)
Define la estructura estándar que aparece al abrir un nuevo Pull Request en cualquier proyecto.

**Objetivo:**
* Asegurar que se incluya el **Ticket de Jira** para las automatizaciones de Release (días 15 y 30).
* Separar la documentación funcional (Jira) de la **explicación técnica** (GitHub).
* Incluir un **Checklist de Calidad** obligatorio antes de solicitar revisión.

---

## 📝 ¿Cómo funciona?

No necesitas copiar estos archivos en tu repositorio.
1.  Al crear un PR en cualquier proyecto de la organización, GitHub busca si existe una plantilla local.
2.  Si no la encuentra, **automáticamente carga la plantilla definida aquí**.

---

## 🤝 ¿Cómo proponer cambios?

Si crees que necesitamos agregar un nuevo ítem al checklist o mejorar la plantilla:

1.  Abre un Issue o Pull Request en **este** repositorio.
2.  Describe la mejora propuesta.
3.  Una vez aprobado y fusionado (merged), el cambio se reflejará inmediatamente en todos los proyectos de la empresa.

---

### 🔗 Referencias
* [Creando un archivo de salud de la comunidad por defecto](https://docs.github.com/es/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
