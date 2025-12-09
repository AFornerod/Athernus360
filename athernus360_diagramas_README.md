# Diagramas ER - Athernus360 v2.2
## Guía de Visualización del Modelo de Datos

---

## 📋 DESCRIPCIÓN

Esta colección incluye **diagramas ER (Entidad-Relación)** completos del modelo de datos Athernus360 v2.2 en múltiples formatos para diferentes propósitos.

### Contenido:
- ✅ **Diagrama general** del modelo completo
- ✅ **3 diagramas modulares** detallados
- ✅ **Formato dbdiagram.io** para edición visual
- ✅ **Leyendas y documentación** incluida
- ✅ **Casos de uso** por módulo
- ✅ **Matriz de acceso** por rol

---

## 📁 ARCHIVOS INCLUIDOS

### 1. Diagrama General (Vista Completa)
**Archivo:** `athernus360_diagrama_er_general.md`  
**Formato:** Mermaid ER Diagram  
**Contenido:** 
- Las 45 tablas del modelo
- Relaciones principales entre módulos
- Vista de alto nivel de la arquitectura
- Leyenda de cardinalidades

**Cuándo usar:** Para tener una visión completa del sistema y entender cómo se relacionan los módulos principales.

---

### 2. Diagrama Modular - Empresas y Usuarios
**Archivo:** `athernus360_diagrama_er_modulo1_empresas_usuarios.md`  
**Formato:** Mermaid ER Diagram  
**Contenido:**
- Estructura organizacional (Empresas, Áreas, Equipos)
- Personas y sus relaciones
- Sistema de usuarios y autenticación
- Asignaciones Admin Equipo (NUEVO v2.2)
- Sistema de permisos granular

**Tablas incluidas:**
- `empresas`
- `areas_empresa`
- `equipos_empresa`
- `personas`
- `usuarios`
- `sesiones_usuario`
- `invitaciones_usuario`
- `permisos`
- `asignaciones_admin_equipo` ⭐ NUEVO

**Cuándo usar:** Para implementar la gestión organizacional, autenticación y el nuevo rol de Admin Equipo.

---

### 3. Diagrama Modular - Coaching Multi-Nivel
**Archivo:** `athernus360_diagrama_er_modulo2_coaching.md`  
**Formato:** Mermaid ER Diagram  
**Contenido:**
- 3 tipos de asignaciones de coaching
- Sesiones de coaching (todas las modalidades)
- Competencias y evaluaciones
- Objetivos de desarrollo
- Flujos completos por tipo de coaching

**Tablas incluidas:**
- `asignaciones_coach_organizacion`
- `asignaciones_coach_equipo`
- `asignaciones_coach_individual`
- `sesiones_coaching`
- `competencias_persona`
- `objetivos_desarrollo`

**Casos de uso detallados:**
1. Coaching organizacional completo
2. Coaching de equipo con sesiones
3. Coaching individual 1:1

**Cuándo usar:** Para implementar el sistema de coaching en cualquiera de sus niveles.

---

### 4. Diagrama Modular - Diagnósticos y Planes
**Archivo:** `athernus360_diagrama_er_modulo3_diagnosticos_planes.md`  
**Formato:** Mermaid ER Diagram  
**Contenido:**
- Sistema completo de diagnósticos cuantitativos
- Invitaciones y respuestas
- Cálculo de resultados
- Items de acción y seguimiento
- Check-ins y comentarios

**Tablas incluidas:**
- `diagnosticos`
- `invitaciones_diagnostico`
- `preguntas_diagnostico`
- `respuestas_diagnostico`
- `resultados_diagnostico`
- `items_accion`
- `check_ins_item_accion`
- `comentarios_item_accion`

**Flujos detallados:**
1. Creación de diagnóstico → invitaciones
2. Respuestas → cálculo de resultados
3. Resultados → generación de plan de acción
4. Seguimiento con check-ins

**Cuándo usar:** Para implementar evaluaciones y planes de desarrollo.

---

### 5. Diagrama dbdiagram.io (Editable)
**Archivo:** `athernus360_diagrama_dbdiagram.txt`  
**Formato:** DBML (Database Markup Language)  
**Contenido:**
- Todas las tablas con tipos de datos
- Relaciones con foreign keys
- Índices principales
- Grupos visuales por módulo
- Notas explicativas

**Cómo usar:**
1. Ir a https://dbdiagram.io/d
2. Copiar TODO el contenido del archivo
3. Pegar en el editor
4. Visualizar interactivamente
5. Exportar como PNG, PDF o SVG

**Ventajas:**
- ✅ Editor visual interactivo
- ✅ Zoom y navegación
- ✅ Exportación en múltiples formatos
- ✅ Compartir con link público
- ✅ Editable para ajustes

**Cuándo usar:** Para presentaciones, documentación visual, o exploración interactiva del modelo.

---

## 🎨 CÓMO VISUALIZAR LOS DIAGRAMAS

### Opción 1: GitHub/GitLab (Automático)
Los archivos `.md` con código Mermaid se renderizan automáticamente en:
- GitHub
- GitLab
- Bitbucket
- Azure DevOps

**Pasos:**
1. Subir archivos `.md` a tu repositorio
2. Abrir en el navegador
3. Los diagramas se renderizan automáticamente

---

### Opción 2: Mermaid Live Editor (Online)
**URL:** https://mermaid.live

**Pasos:**
1. Abrir https://mermaid.live
2. Copiar el código Mermaid del archivo `.md` (la parte entre ` ```mermaid` y ` ``` `)
3. Pegar en el editor
4. Visualizar en tiempo real
5. Descargar como PNG o SVG

**Ventajas:**
- ✅ No requiere instalación
- ✅ Exportación directa a imagen
- ✅ Edición en tiempo real
- ✅ Compartir con link

---

### Opción 3: VS Code (Local)
**Extensiones necesarias:**
- "Markdown Preview Mermaid Support" por mjbvz
- O "Mermaid Markdown Syntax Highlighting" por Bpruitt-goddard

**Pasos:**
1. Instalar extensión en VS Code
2. Abrir archivo `.md`
3. Click derecho → "Open Preview" (Ctrl+Shift+V)
4. Ver diagrama renderizado

**Ventajas:**
- ✅ Trabajo offline
- ✅ Integrado en tu editor
- ✅ Edición y vista en paralelo

---

### Opción 4: dbdiagram.io (Editable)
**URL:** https://dbdiagram.io/d

**Pasos:**
1. Abrir https://dbdiagram.io/d
2. Copiar contenido de `athernus360_diagrama_dbdiagram.txt`
3. Pegar en el editor
4. Explorar interactivamente
5. Exportar como PNG/PDF/SVG

**Ventajas:**
- ✅ Más interactivo
- ✅ Mejor para presentaciones
- ✅ Zoom y navegación
- ✅ Exportación profesional

---

## 📊 LEYENDA DE RELACIONES

### Símbolos Mermaid

| Símbolo | Significado | Ejemplo |
|---------|-------------|---------|
| `||--o{` | Uno a Muchos | Una empresa tiene muchas personas |
| `||--||` | Uno a Uno | Un diagnóstico tiene un resultado |
| `}o--||` | Muchos a Uno | Muchas personas pertenecen a una empresa |
| `||--o|` | Uno a Uno (opcional) | Un equipo puede tener un líder |
| `}o--o{` | Muchos a Muchos | A través de tabla intermedia |

### Cardinalidades

- **1:1** - Relación uno a uno (ej: diagnostico ↔ resultado)
- **1:N** - Relación uno a muchos (ej: empresa → personas)
- **N:M** - Relación muchos a muchos (ej: usuario ↔ equipos vía asignaciones_admin_equipo)

---

## 🎯 CASOS DE USO POR MÓDULO

### Módulo 1: Empresas y Usuarios

#### Caso: Onboarding de Empresa
```
1. Crear EMPRESA
2. Crear estructura de AREAS_EMPRESA
3. Crear EQUIPOS_EMPRESA por área
4. Crear PERSONAS (empleados)
5. Asignar personas a equipos y áreas
6. Crear USUARIOS para los que necesitan acceso al sistema
```

#### Caso: Admin Equipo (NUEVO v2.2)
```
1. Crear USUARIO con rol 'admin_equipo'
2. Crear ASIGNACION_ADMIN_EQUIPO para uno o más equipos
3. Admin equipo tiene ACCESO TOTAL a:
   - Resultados de diagnósticos individuales de miembros
   - Planes de acción individuales
   - Sesiones de coaching (incluye notas privadas)
   - Progreso de desarrollo personal
```

---

### Módulo 2: Coaching Multi-Nivel

#### Caso: Coaching Organizacional
```
Objetivo: Transformación cultural de toda la empresa

1. Crear ASIGNACION_COACH_ORGANIZACION
   - Coach externo asignado por 12 meses
   - Alcance: todas las áreas
   
2. Programar SESIONES_COACHING (tipo: organizacional)
   - Mensual con comité ejecutivo
   - Talleres trimestrales con líderes medios
   
3. Realizar DIAGNOSTICOS organizacionales
   - Baseline cultural (t=0)
   - Follow-up (t=6 meses)
   
4. Generar ITEMS_ACCION organizacionales
   - Nuevas políticas
   - Cambios estructurales
   
5. Medir OBJETIVOS_DESARROLLO
   - % engagement
   - NPS interno
   - Rotación voluntaria
```

#### Caso: Coaching de Equipo
```
Objetivo: Mejorar colaboración y resultados del equipo

1. Crear ASIGNACION_COACH_EQUIPO
   - Coach interno por 6 meses
   - Equipo de ventas (8 personas)
   
2. Programar SESIONES_COACHING (tipo: equipo)
   - Quincenal, 2 horas
   - Presencial en oficina
   
3. Realizar DIAGNOSTICOS de equipo
   - Dinámicas de equipo
   - Evaluación 360° del líder
   
4. Generar ITEMS_ACCION para el equipo
   - Acuerdos de trabajo
   - Experimentos de proceso
   
5. Medir OBJETIVOS_DESARROLLO
   - Velocidad de cierre de deals
   - Satisfacción del cliente
   - Clima interno
```

#### Caso: Coaching Individual
```
Objetivo: Desarrollo de competencias de liderazgo

1. Crear ASIGNACION_COACH_INDIVIDUAL
   - Coach externo certificado
   - 20 sesiones en 10 meses
   - Sponsor: CEO
   
2. Programar SESIONES_COACHING (tipo: individual)
   - Quincenal, 60 min
   - Virtual (Zoom)
   - Notas privadas en cada sesión
   
3. Realizar DIAGNOSTICOS individuales
   - Autoevaluación inicial
   - 360° feedback (t=3 meses)
   
4. Definir COMPETENCIAS_PERSONA
   - Comunicación: 2 → 4
   - Delegación: 2 → 3
   - Visión estratégica: 3 → 4
   
5. Generar ITEMS_ACCION individuales
   - Practicar feedback semanal
   - Delegar 3 proyectos
   - Liderar comité estratégico
   
6. Medir OBJETIVOS_DESARROLLO
   - Evaluación de equipo (baseline: 3.2 → objetivo: 4.0)
   - Proyectos entregados a tiempo (70% → 90%)
```

---

### Módulo 3: Diagnósticos y Planes

#### Caso: Diagnóstico de Equipo → Plan
```
1. Coach crea DIAGNOSTICO
   - Tipo: equipo
   - Equipo: Marketing (10 personas)
   
2. Genera INVITACIONES_DIAGNOSTICO
   - 10 invitaciones con token único
   - Expira en 7 días
   
3. Miembros responden
   - 50 PREGUNTAS_DIAGNOSTICO
   - Escala 1-5
   - 100% de respuesta
   
4. Sistema calcula RESULTADOS_DIAGNOSTICO
   - Puntuación general: 3.4 (Nivel 3)
   - Cuerpo: 3.8
   - Mente: 3.5
   - Alma: 2.9 ← Oportunidad
   
   Top Oportunidades:
   - Propósito compartido (2.6)
   - Celebración de logros (2.8)
   - Conexión emocional (3.0)
   
5. Coach crea ITEMS_ACCION
   Item 1: "Definir propósito del equipo"
   - Tipo: equipo
   - Dimensión: Alma
   - Prioridad: Alta
   - Fecha: 30 días
   
   Item 2: "Ritual mensual de celebración"
   - Tipo: equipo
   - Dimensión: Alma
   - Prioridad: Media
   - Fecha: 60 días
   
6. Equipo ejecuta con CHECK_INS semanales
   - Semana 1: Progreso 20%
   - Semana 2: Progreso 40%
   - Semana 3: Progreso 70%
   - Semana 4: Completado 100%
   
7. Rediagnóstico (t=3 meses)
   - Alma: 2.9 → 3.7 ✅
   - Propósito compartido: 2.6 → 4.1 ✅
```

---

## 🔑 MATRIZ DE ACCESO (v2.2)

### Resultados de Diagnósticos

| Rol | Organizacional | Equipo | Individual |
|-----|----------------|--------|-----------|
| Super Admin | ✅ Todo | ✅ Todo | ✅ Todo |
| Admin Empresa | ✅ Su empresa | ✅ Su empresa | ✅ Su empresa |
| **Admin Equipo** | ❌ No | ✅ Sus equipos | ✅ **Sus miembros (TOTAL)** |
| Coach | ✅ Asignaciones | ✅ Asignaciones | ✅ Asignaciones |
| Colaborador | ❌ No | ❌ No | ✅ Solo propio |

### Sesiones de Coaching

| Rol | Organizacional | Equipo | Individual |
|-----|----------------|--------|-----------|
| Super Admin | ✅ Todo | ✅ Todo | ✅ Todo + notas |
| Admin Empresa | ✅ Su empresa | ✅ Su empresa | ✅ Su empresa + notas |
| **Admin Equipo** | ❌ No | ✅ Sus equipos | ✅ **Sus miembros + NOTAS** |
| Coach | ✅ Propias | ✅ Propias | ✅ Propias + notas |
| Colaborador | ❌ No | ❌ No | ✅ Propias + notas |

### Items de Acción

| Rol | Organizacional | Equipo | Individual |
|-----|----------------|--------|-----------|
| Admin Empresa | ✅ Crear/Ver/Editar | ✅ Crear/Ver/Editar | ✅ Crear/Ver/Editar |
| **Admin Equipo** | ❌ No | ✅ Crear/Ver/Editar | ✅ **Ver todos de miembros** |
| Coach | ✅ Crear/Ver/Editar | ✅ Crear/Ver/Editar | ✅ Crear/Ver/Editar |
| Colaborador | ❌ No | ❌ No | ✅ Ver/Actualizar asignados |

**Nota clave:** Admin Equipo tiene **ACCESO TOTAL** (incluye notas privadas coach-coachee) a todos los datos de sus miembros.

---

## 📈 ESTADÍSTICAS DEL MODELO

### Totales
- **45 tablas** (modelos)
- **6 módulos** funcionales
- **300+ campos** en total
- **80+ relaciones** entre tablas
- **50+ índices** optimizados

### Por Módulo
1. **Empresas y Organización:** 3 tablas
2. **Personas:** 1 tabla
3. **Usuarios y Autenticación:** 4 tablas
4. **Coaching Multi-Nivel:** 8 tablas (incluye nueva tabla admin_equipo)
5. **Diagnósticos:** 5 tablas
6. **Planes de Acción:** 3 tablas

### Nuevas en v2.2
- ✅ `asignaciones_admin_equipo` - Rol Admin Equipo con acceso total

---

## 💡 TIPS DE USO

### Para Desarrolladores
1. Usa el **diagrama general** para entender el panorama completo
2. Usa los **diagramas modulares** para implementar features específicas
3. Usa **dbdiagram.io** para presentaciones y documentación
4. Implementa las tablas en el orden de dependencias (empresas → personas → usuarios → coaching)

### Para Product Managers
1. Usa el **diagrama general** en planning sessions
2. Usa los **casos de uso** de cada módulo para definir stories
3. La **matriz de acceso** define los requerimientos de permisos

### Para Diseñadores UX
1. Los **flujos detallados** en cada diagrama modulan guían el user journey
2. La **matriz de acceso** define qué ve cada tipo de usuario
3. Los **casos de uso** ejemplifican escenarios reales

---

## 🔗 RECURSOS ADICIONALES

### Documentación Complementaria
- **Scripts SQL:** `athernus360_sqlserver_parte*.sql`
- **Schema Prisma:** `athernus360_prisma_schema.prisma`
- **Modelo v2.2 Completo:** `Athernus360_Modelo_v2.2_Resumen_Ejecutivo.md`

### Herramientas Recomendadas
- **Mermaid Live:** https://mermaid.live
- **dbdiagram.io:** https://dbdiagram.io
- **VS Code Extension:** Markdown Preview Mermaid Support
- **Prisma Studio:** `npx prisma studio` (para explorar datos)

### Formatos de Exportación
- **PNG/SVG:** Desde mermaid.live o dbdiagram.io
- **PDF:** Desde dbdiagram.io (mejor calidad)
- **Markdown:** Archivos originales (.md)

---

## ✅ CHECKLIST DE IMPLEMENTACIÓN

Usa esta lista para implementar el modelo completo:

### Fase 1: Base
- [ ] Crear base de datos
- [ ] Ejecutar scripts SQL parte 1 (empresas, usuarios)
- [ ] Crear usuarios super_admin y admin_empresa
- [ ] Crear empresa demo
- [ ] Crear estructura organizacional (áreas, equipos)

### Fase 2: Coaching
- [ ] Ejecutar scripts SQL parte 2 (coaching)
- [ ] Crear coaches (internos/externos)
- [ ] Implementar asignaciones admin equipo (v2.2)
- [ ] Crear asignaciones de coaching (3 niveles)
- [ ] Implementar sesiones de coaching

### Fase 3: Diagnósticos
- [ ] Ejecutar scripts SQL parte 3 (diagnósticos)
- [ ] Cargar preguntas de diagnóstico (50 preguntas)
- [ ] Implementar sistema de invitaciones
- [ ] Implementar cálculo de resultados
- [ ] Testing con diagnósticos de prueba

### Fase 4: Planes de Acción
- [ ] Implementar creación de items
- [ ] Implementar check-ins
- [ ] Implementar comentarios
- [ ] Dashboard de seguimiento

### Fase 5: Permisos
- [ ] Ejecutar scripts SQL parte 4 (seeds)
- [ ] Implementar middleware de permisos
- [ ] Testing por rol (5 roles)
- [ ] Verificar acceso total de admin equipo

---

**Versión:** 2.2  
**Fecha:** Diciembre 2025  
**Formato:** Mermaid ER + DBML  
**Tablas:** 45  
**Módulos:** 6
