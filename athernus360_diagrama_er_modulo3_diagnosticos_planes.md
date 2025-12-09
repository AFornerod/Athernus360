# Diagrama ER Modular - Athernus360 v2.2
## Módulo 3: Diagnósticos y Planes de Acción

Este diagrama detalla el sistema de evaluaciones cuantitativas y la gestión de planes de desarrollo.

```mermaid
erDiagram
    %% ============================================
    %% DIAGNÓSTICOS CUANTITATIVOS
    %% ============================================
    
    DIAGNOSTICOS }o--|| EMPRESAS : "pertenece a"
    DIAGNOSTICOS }o--|| USUARIOS : "creado por"
    DIAGNOSTICOS }o--o| EQUIPOS_EMPRESA : "para equipo"
    DIAGNOSTICOS }o--o| PERSONAS : "para persona"
    DIAGNOSTICOS }o--o| ASIGNACIONES_COACH_ORG : "en coaching org"
    DIAGNOSTICOS }o--o| ASIGNACIONES_COACH_EQUIPO : "en coaching equipo"
    DIAGNOSTICOS }o--o| ASIGNACIONES_COACH_INDIVIDUAL : "en coaching individual"
    
    DIAGNOSTICOS ||--o{ INVITACIONES_DIAGNOSTICO : "genera invitaciones"
    DIAGNOSTICOS ||--|| RESULTADOS_DIAGNOSTICO : "produce resultado"
    DIAGNOSTICOS ||--o{ COMPETENCIAS_PERSONA : "evalúa competencias"
    DIAGNOSTICOS ||--o{ ITEMS_ACCION : "genera acciones"
    
    INVITACIONES_DIAGNOSTICO }o--o| PERSONAS : "para persona"
    INVITACIONES_DIAGNOSTICO }o--|| USUARIOS : "invitado por"
    INVITACIONES_DIAGNOSTICO ||--o{ RESPUESTAS_DIAGNOSTICO : "recibe respuestas"
    
    RESPUESTAS_DIAGNOSTICO }o--|| PREGUNTAS_DIAGNOSTICO : "responde a"
    
    %% ============================================
    %% ITEMS DE ACCIÓN Y SEGUIMIENTO
    %% ============================================
    
    ITEMS_ACCION }o--o| DIAGNOSTICOS : "originado en"
    ITEMS_ACCION }o--|| EMPRESAS : "pertenece a"
    ITEMS_ACCION }o--|| USUARIOS : "creado por"
    ITEMS_ACCION }o--o| PERSONAS : "dueño (persona)"
    ITEMS_ACCION }o--o| EQUIPOS_EMPRESA : "dueño (equipo)"
    ITEMS_ACCION }o--o| PERSONAS : "asignado a"
    ITEMS_ACCION }o--o| ASIGNACIONES_COACH_ORG : "en coaching org"
    ITEMS_ACCION }o--o| ASIGNACIONES_COACH_EQUIPO : "en coaching equipo"
    ITEMS_ACCION }o--o| ASIGNACIONES_COACH_INDIVIDUAL : "en coaching individual"
    
    ITEMS_ACCION ||--o{ CHECK_INS_ITEM_ACCION : "registra check-ins"
    ITEMS_ACCION ||--o{ COMENTARIOS_ITEM_ACCION : "tiene comentarios"
    
    CHECK_INS_ITEM_ACCION }o--o| USUARIOS : "registrado por usuario"
    CHECK_INS_ITEM_ACCION }o--o| PERSONAS : "registrado por persona"
    
    COMENTARIOS_ITEM_ACCION }o--o| USUARIOS : "comentado por usuario"
    COMENTARIOS_ITEM_ACCION }o--o| PERSONAS : "comentado por persona"
    
    %% ============================================
    %% DEFINICIONES DE ENTIDADES
    %% ============================================
    
    DIAGNOSTICOS {
        uuid id PK "Identificador único"
        uuid empresa_id FK "Empresa"
        uuid creado_por_usuario_id FK "Creador"
        string nombre "Nombre del diagnóstico"
        string descripcion "Descripción"
        string tipo_test "organizacional, equipo, lider, individual"
        uuid equipo_id FK "Equipo (si tipo=equipo)"
        uuid persona_id FK "Persona (si tipo=lider/individual)"
        uuid asignacion_organizacion_id FK "Coaching org"
        uuid asignacion_equipo_id FK "Coaching equipo"
        uuid asignacion_individual_id FK "Coaching individual"
        string estado "borrador, activo, completado, archivado"
        datetime iniciado_en "Fecha de inicio"
        datetime completado_en "Fecha de completado"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    INVITACIONES_DIAGNOSTICO {
        uuid id PK "Identificador único"
        uuid diagnostico_id FK "Diagnóstico"
        string email "Email del invitado"
        string nombre "Nombre (opcional)"
        string apellido "Apellido (opcional)"
        uuid persona_id FK "Persona (si existe)"
        uuid invitado_por_usuario_id FK "Invitador"
        string token UK "Token único"
        string estado "pendiente, en_progreso, completado, expirada"
        datetime enviada_en "Fecha de envío"
        datetime iniciada_en "Fecha de inicio"
        datetime completada_en "Fecha de completado"
        datetime expira_en "Fecha de expiración"
        datetime creado_en "Fecha de creación"
    }
    
    PREGUNTAS_DIAGNOSTICO {
        uuid id PK "Identificador único"
        int numero_pregunta UK "Número de pregunta (1-50)"
        string texto_pregunta "Texto de la pregunta"
        string dimension "cuerpo, mente, alma"
        string subdimension "Subdimensión específica"
        string competencia "Competencia evaluada"
        json comportamientos_observables "Comportamientos (array)"
        boolean esta_activa "Activa/Inactiva"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    RESPUESTAS_DIAGNOSTICO {
        uuid id PK "Identificador único"
        uuid invitacion_diagnostico_id FK "Invitación"
        uuid pregunta_id FK "Pregunta"
        int puntuacion "Puntuación 1-5"
        datetime creado_en "Fecha de creación"
    }
    
    RESULTADOS_DIAGNOSTICO {
        uuid id PK "Identificador único"
        uuid diagnostico_id FK UK "Diagnóstico (1:1)"
        decimal puntuacion_general "Puntuación general 1-5"
        string nivel_madurez "nivel_1, nivel_2, nivel_3, nivel_4, nivel_5"
        decimal puntuacion_cuerpo "Puntuación dimensión Cuerpo"
        decimal puntuacion_mente "Puntuación dimensión Mente"
        decimal puntuacion_alma "Puntuación dimensión Alma"
        json puntuaciones_subdimension "Puntuaciones por subdimensión"
        json puntuaciones_competencia "Puntuaciones por competencia"
        json top_fortalezas "Top 5 fortalezas (array)"
        json top_oportunidades "Top 5 oportunidades (array)"
        int total_respuestas "Total de respuestas recibidas"
        decimal tasa_completitud "% de completitud"
        datetime calculado_en "Fecha de cálculo"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    ITEMS_ACCION {
        uuid id PK "Identificador único"
        uuid diagnostico_id FK "Diagnóstico origen"
        uuid juego_tarjetas_id FK "Juego de tarjetas (futuro)"
        uuid empresa_id FK "Empresa"
        uuid creado_por_usuario_id FK "Creador"
        uuid persona_id FK "Dueño persona"
        uuid equipo_id FK "Dueño equipo"
        uuid asignacion_organizacion_id FK "Coaching org"
        uuid asignacion_equipo_id FK "Coaching equipo"
        uuid asignacion_individual_id FK "Coaching individual"
        string titulo "Título del action item"
        string descripcion "Descripción detallada"
        string dimension "cuerpo, mente, alma"
        string subdimension "Subdimensión"
        string competencia "Competencia a desarrollar"
        string tipo_item "organizacional, equipo, individual"
        uuid asignado_a_persona_id FK "Persona asignada"
        string estado "pendiente, en_progreso, completado, bloqueado, cancelado"
        string prioridad "baja, media, alta, critica"
        date fecha_vencimiento "Fecha de vencimiento"
        datetime completado_en "Fecha de completado"
        int progreso_porcentaje "Progreso 0-100%"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    CHECK_INS_ITEM_ACCION {
        uuid id PK "Identificador único"
        uuid item_accion_id FK "Item de acción"
        uuid usuario_id FK "Usuario (si aplica)"
        uuid persona_id FK "Persona (si aplica)"
        string estado_anterior "Estado anterior"
        string estado_nuevo "Estado nuevo"
        int progreso_anterior "Progreso anterior %"
        int progreso_nuevo "Progreso nuevo %"
        string comentario "Comentario del check-in"
        datetime creado_en "Fecha de creación"
    }
    
    COMENTARIOS_ITEM_ACCION {
        uuid id PK "Identificador único"
        uuid item_accion_id FK "Item de acción"
        uuid usuario_id FK "Usuario (si aplica)"
        uuid persona_id FK "Persona (si aplica)"
        string comentario "Texto del comentario"
        boolean es_privado "Privado (solo coach-coachee)"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
        datetime eliminado_en "Soft delete"
    }
    
    COMPETENCIAS_PERSONA {
        uuid id PK
        uuid persona_id FK
        string competencia
        string dimension
        int nivel_actual
        int nivel_objetivo
    }
    
    EMPRESAS {
        uuid id PK
        string nombre
    }
    
    EQUIPOS_EMPRESA {
        uuid id PK
        string nombre
    }
    
    PERSONAS {
        uuid id PK
        string nombre
        string apellido
    }
    
    USUARIOS {
        uuid id PK
        string nombre
        string rol
    }
    
    ASIGNACIONES_COACH_ORG {
        uuid id PK
        string objetivo_coaching
    }
    
    ASIGNACIONES_COACH_EQUIPO {
        uuid id PK
        string objetivo_coaching
    }
    
    ASIGNACIONES_COACH_INDIVIDUAL {
        uuid id PK
        string objetivo_coaching
    }
```

## 🎯 Flujo de Diagnóstico Completo

### 1. Creación de Diagnóstico
```
1. Admin/Coach crea DIAGNOSTICO
   - Tipo: organizacional / equipo / lider / individual
   - Vincula a empresa, equipo o persona
   - Estado: borrador

2. Genera INVITACIONES_DIAGNOSTICO
   - Email + token único
   - Expira en 7-14 días
   - Estado: pendiente

3. Envía emails con link + token
```

### 2. Respuesta de Diagnóstico
```
1. Usuario abre link con token
   - Estado invitación: en_progreso
   - Carga PREGUNTAS_DIAGNOSTICO

2. Usuario responde 50 preguntas
   - Escala 1-5 por pregunta
   - Guarda RESPUESTAS_DIAGNOSTICO
   - Progreso autograbado

3. Al completar todas
   - Estado invitación: completado
   - Trigger cálculo de resultados
```

### 3. Cálculo de Resultados
```
1. Agrupa respuestas por:
   - Dimensión (Cuerpo, Mente, Alma)
   - Subdimensión
   - Competencia

2. Calcula promedios:
   - Puntuación general (1-5)
   - Puntuación por dimensión
   - Puntuación por competencia

3. Determina nivel de madurez:
   - Nivel 1: 1.0-1.8
   - Nivel 2: 1.9-2.6
   - Nivel 3: 2.7-3.4
   - Nivel 4: 3.5-4.2
   - Nivel 5: 4.3-5.0

4. Identifica:
   - Top 5 fortalezas (mayor puntuación)
   - Top 5 oportunidades (menor puntuación)

5. Guarda RESULTADOS_DIAGNOSTICO
   - Estado diagnóstico: completado
```

### 4. Generación de Plan de Acción
```
1. Coach/Admin revisa RESULTADOS_DIAGNOSTICO

2. Por cada oportunidad identificada:
   - Crea ITEM_ACCION
   - Vincula a dimensión/competencia
   - Asigna a persona/equipo
   - Define prioridad y fecha

3. Colaborador/Coachee trabaja items:
   - Registra CHECK_INS periódicos
   - Actualiza progreso %
   - Agrega COMENTARIOS

4. Seguimiento continuo:
   - Coach revisa avance
   - Ajusta plan según necesidad
   - Celebra logros
```

## 📊 Tipos de Diagnóstico

### Diagnóstico Organizacional
- **Objetivo:** Evaluar cultura organizacional
- **Respondientes:** Muestra representativa (30-100+ personas)
- **Resultado:** Puntuación agregada por área/nivel
- **Uso:** Baseline cultural, identificar gaps sistémicos

### Diagnóstico de Equipo
- **Objetivo:** Evaluar dinámicas y madurez del equipo
- **Respondientes:** Todos los miembros del equipo (5-15)
- **Resultado:** Perfil del equipo, fortalezas colectivas
- **Uso:** Plan de desarrollo de equipo

### Diagnóstico de Líder
- **Objetivo:** 360° feedback de competencias de liderazgo
- **Respondientes:** Jefe, pares, subordinados (8-12)
- **Resultado:** Autoevaluación vs percepción de otros
- **Uso:** Plan de desarrollo de liderazgo

### Diagnóstico Individual
- **Objetivo:** Autoevaluación de competencias personales
- **Respondiente:** El propio colaborador
- **Resultado:** Perfil personal, fortalezas y áreas
- **Uso:** Plan de desarrollo personal

## 🔑 Acceso a Información (v2.2)

### Resultados de Diagnóstico

| Rol | Org | Equipo | Individual |
|-----|-----|--------|-----------|
| **Super Admin** | ✅ Todo | ✅ Todo | ✅ Todo |
| **Admin Empresa** | ✅ Empresa | ✅ Empresa | ✅ Empresa |
| **Admin Equipo** | ❌ No | ✅ Sus equipos | ✅ Sus miembros (TOTAL) |
| **Coach** | ✅ Asignaciones | ✅ Asignaciones | ✅ Asignaciones |
| **Colaborador** | ❌ No | ❌ No | ✅ Solo propio |

### Items de Acción

| Rol | Org | Equipo | Individual |
|-----|-----|--------|-----------|
| **Admin Empresa** | ✅ Empresa | ✅ Empresa | ✅ Empresa |
| **Admin Equipo** | ❌ No | ✅ Sus equipos | ✅ Sus miembros (TOTAL) |
| **Coach** | ✅ Asignaciones | ✅ Asignaciones | ✅ Asignaciones |
| **Colaborador** | ❌ No | ❌ No | ✅ Asignados |

**Nota:** Admin Equipo tiene acceso TOTAL a items individuales de sus miembros, incluyendo comentarios privados del coach.

## 💡 Casos de Uso

### Caso 1: Diagnóstico de Equipo → Plan de Acción
```
1. Coach crea diagnóstico para Equipo Ventas
2. Invita a 8 miembros del equipo
3. Todos responden (100% completitud)
4. Resultado: 
   - Puntuación general: 3.2 (Nivel 3)
   - Fortaleza: Orientación a resultados (4.5)
   - Oportunidad: Comunicación asertiva (2.1)
5. Coach crea 3 items de acción:
   - Taller de comunicación asertiva (equipo)
   - Acuerdos de comunicación (equipo)
   - Práctica semanal de feedback (equipo)
6. Equipo ejecuta durante 3 meses
7. Rediagnóstico: Comunicación sube a 3.8
```

### Caso 2: Admin Equipo Revisa Progreso Individual
```
1. Admin Equipo accede a dashboard
2. Ve lista de miembros con:
   - Puntuación última evaluación
   - Items de acción asignados
   - % progreso promedio
3. Nota que Juan tiene 3 items atrasados
4. Lee comentarios privados coach-coachee
5. Identifica bloqueador: falta de tiempo
6. Conversa con Juan y redistribuye carga
7. Progreso se desbloquea
```

### Caso 3: Check-ins de Action Items
```
Item: "Practicar delegación con 3 tareas por semana"

Check-in 1 (Semana 1):
- Estado: pendiente → en_progreso
- Progreso: 0% → 30%
- Comentario: "Delegué tarea de reportes a María"

Check-in 2 (Semana 2):
- Progreso: 30% → 60%
- Comentario: "Delegué seguimiento clientes a Pedro y análisis a Ana"

Check-in 3 (Semana 3):
- Progreso: 60% → 90%
- Comentario: "Todas las delegaciones funcionando bien. Reducí 5h mi carga."

Check-in 4 (Semana 4):
- Estado: en_progreso → completado
- Progreso: 90% → 100%
- Comentario: "Objetivo logrado. Ahora es un hábito regular."
```

## 📈 Métricas de Éxito

### A Nivel de Diagnóstico
- ✅ Tasa de respuesta (% invitados que completan)
- ✅ Tiempo promedio de completado
- ✅ Puntuación general (baseline vs follow-up)
- ✅ Evolución por dimensión

### A Nivel de Plan de Acción
- ✅ Total de items creados vs completados
- ✅ Tiempo promedio de completado por item
- ✅ Items bloqueados o cancelados (análisis de causas)
- ✅ Frecuencia de check-ins (engagement)

### A Nivel de Personas
- ✅ Evolución de competencias clave (nivel actual)
- ✅ Progreso de objetivos de desarrollo (%)
- ✅ Cantidad de items completados en periodo

---

**Para visualizar:** GitHub, GitLab, mermaid.live, VS Code + Mermaid
