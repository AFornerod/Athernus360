# Diagrama ER - Athernus360 v2.2
## Vista General del Modelo

Este diagrama muestra la estructura completa del modelo de datos con las relaciones principales entre módulos.

```mermaid
erDiagram
    %% ============================================
    %% MÓDULO: EMPRESAS Y ORGANIZACIONES
    %% ============================================
    
    EMPRESAS ||--o{ AREAS_EMPRESA : "tiene"
    EMPRESAS ||--o{ EQUIPOS_EMPRESA : "tiene"
    EMPRESAS ||--o{ PERSONAS : "emplea"
    EMPRESAS ||--o{ USUARIOS : "tiene"
    EMPRESAS ||--o{ DIAGNOSTICOS : "realiza"
    EMPRESAS ||--o{ ITEMS_ACCION : "gestiona"
    
    AREAS_EMPRESA ||--o{ AREAS_EMPRESA : "contiene (padre-hijo)"
    AREAS_EMPRESA ||--o{ EQUIPOS_EMPRESA : "organiza"
    AREAS_EMPRESA ||--o{ PERSONAS : "agrupa"
    
    EQUIPOS_EMPRESA ||--o{ PERSONAS : "tiene miembros"
    EQUIPOS_EMPRESA ||--o| PERSONAS : "liderado por"
    EQUIPOS_EMPRESA ||--o{ DIAGNOSTICOS : "evalúa"
    EQUIPOS_EMPRESA ||--o{ ITEMS_ACCION : "planifica"
    
    %% ============================================
    %% MÓDULO: PERSONAS Y USUARIOS
    %% ============================================
    
    PERSONAS ||--o| USUARIOS : "vinculado a"
    PERSONAS ||--o{ ASIGNACIONES_COACH_ORG : "coach de org"
    PERSONAS ||--o{ ASIGNACIONES_COACH_EQUIPO : "coach de equipo"
    PERSONAS ||--o{ ASIGNACIONES_COACH_INDIVIDUAL : "coach individual"
    PERSONAS ||--o{ ASIGNACIONES_COACH_INDIVIDUAL : "coachee"
    PERSONAS ||--o{ DIAGNOSTICOS : "evaluado en"
    PERSONAS ||--o{ COMPETENCIAS_PERSONA : "desarrolla"
    PERSONAS ||--o{ OBJETIVOS_DESARROLLO : "tiene"
    
    USUARIOS ||--o{ SESIONES_USUARIO : "tiene sesiones"
    USUARIOS ||--o{ INVITACIONES_USUARIO : "invita"
    USUARIOS ||--o{ ASIGNACIONES_ADMIN_EQUIPO : "administra equipos"
    
    %% ============================================
    %% MÓDULO: ASIGNACIONES DE COACHING (NUEVO - v2.2)
    %% ============================================
    
    USUARIOS ||--o{ ASIGNACIONES_ADMIN_EQUIPO : "gestiona"
    EQUIPOS_EMPRESA ||--o{ ASIGNACIONES_ADMIN_EQUIPO : "administrado por"
    ASIGNACIONES_ADMIN_EQUIPO }o--|| EMPRESAS : "en empresa"
    
    ASIGNACIONES_COACH_ORG ||--|| EMPRESAS : "para empresa"
    ASIGNACIONES_COACH_ORG ||--o{ SESIONES_COACHING : "tiene sesiones"
    ASIGNACIONES_COACH_ORG ||--o{ DIAGNOSTICOS : "incluye"
    ASIGNACIONES_COACH_ORG ||--o{ ITEMS_ACCION : "genera"
    
    ASIGNACIONES_COACH_EQUIPO ||--|| EQUIPOS_EMPRESA : "para equipo"
    ASIGNACIONES_COACH_EQUIPO ||--o{ SESIONES_COACHING : "tiene sesiones"
    ASIGNACIONES_COACH_EQUIPO ||--o{ DIAGNOSTICOS : "incluye"
    ASIGNACIONES_COACH_EQUIPO ||--o{ ITEMS_ACCION : "genera"
    
    ASIGNACIONES_COACH_INDIVIDUAL ||--|| PERSONAS : "coachee"
    ASIGNACIONES_COACH_INDIVIDUAL ||--o{ SESIONES_COACHING : "tiene sesiones"
    ASIGNACIONES_COACH_INDIVIDUAL ||--o{ DIAGNOSTICOS : "incluye"
    ASIGNACIONES_COACH_INDIVIDUAL ||--o{ ITEMS_ACCION : "genera"
    
    SESIONES_COACHING ||--o| SESIONES_COACHING : "próxima sesión"
    
    %% ============================================
    %% MÓDULO: DIAGNÓSTICOS
    %% ============================================
    
    DIAGNOSTICOS ||--o{ INVITACIONES_DIAGNOSTICO : "genera"
    DIAGNOSTICOS ||--|| RESULTADOS_DIAGNOSTICO : "produce"
    DIAGNOSTICOS ||--o{ COMPETENCIAS_PERSONA : "evalúa"
    DIAGNOSTICOS ||--o{ ITEMS_ACCION : "genera acciones"
    
    INVITACIONES_DIAGNOSTICO ||--o{ RESPUESTAS_DIAGNOSTICO : "recibe"
    PREGUNTAS_DIAGNOSTICO ||--o{ RESPUESTAS_DIAGNOSTICO : "respondida en"
    
    %% ============================================
    %% MÓDULO: ITEMS DE ACCIÓN
    %% ============================================
    
    ITEMS_ACCION ||--o{ CHECK_INS_ITEM_ACCION : "registra progreso"
    ITEMS_ACCION ||--o{ COMENTARIOS_ITEM_ACCION : "tiene comentarios"
    PERSONAS ||--o{ ITEMS_ACCION : "asignado a"
    PERSONAS ||--o{ ITEMS_ACCION : "crea"
    
    %% ============================================
    %% ENTIDADES
    %% ============================================
    
    EMPRESAS {
        uuid id PK
        string nombre
        string slug UK
        string industria
        string rango_tamano
        string pais
        boolean esta_activa
        datetime creado_en
    }
    
    AREAS_EMPRESA {
        uuid id PK
        uuid empresa_id FK
        string nombre
        uuid area_padre_id FK
        boolean esta_activa
    }
    
    EQUIPOS_EMPRESA {
        uuid id PK
        uuid empresa_id FK
        string nombre
        uuid lider_equipo_persona_id FK
        uuid area_id FK
        boolean esta_activo
    }
    
    PERSONAS {
        uuid id PK
        uuid empresa_id FK
        uuid usuario_id FK
        string nombre
        string apellido
        string email
        string tipo_persona
        string tipo_coach
        string cargo
        uuid equipo_id FK
        boolean esta_activo
    }
    
    USUARIOS {
        uuid id PK
        string email UK
        string hash_contrasena
        string nombre
        string rol
        uuid empresa_id FK
        uuid persona_id FK
        boolean esta_activo
    }
    
    ASIGNACIONES_ADMIN_EQUIPO {
        uuid id PK
        uuid usuario_id FK
        uuid equipo_id FK
        uuid empresa_id FK
        boolean puede_ver_resultados_equipo
        boolean puede_ver_resultados_individuales_miembros
        boolean puede_ver_sesiones_coaching_miembros
        boolean esta_activa
        datetime creado_en
    }
    
    ASIGNACIONES_COACH_ORG {
        uuid id PK
        uuid coach_persona_id FK
        uuid empresa_id FK
        string objetivo_coaching
        date fecha_inicio
        date fecha_fin_planeada
        string estado
    }
    
    ASIGNACIONES_COACH_EQUIPO {
        uuid id PK
        uuid coach_persona_id FK
        uuid equipo_id FK
        uuid empresa_id FK
        string objetivo_coaching
        date fecha_inicio
        string estado
        int total_sesiones_planeadas
        int total_sesiones_realizadas
    }
    
    ASIGNACIONES_COACH_INDIVIDUAL {
        uuid id PK
        uuid coach_persona_id FK
        uuid coachee_persona_id FK
        uuid empresa_id FK
        string objetivo_coaching
        date fecha_inicio
        string estado
        int total_sesiones_planeadas
        int total_sesiones_realizadas
    }
    
    SESIONES_COACHING {
        uuid id PK
        string tipo_sesion
        uuid asignacion_organizacion_id FK
        uuid asignacion_equipo_id FK
        uuid asignacion_individual_id FK
        string titulo
        datetime fecha_programada
        int duracion_minutos
        string estado
        string notas_sesion
    }
    
    DIAGNOSTICOS {
        uuid id PK
        uuid empresa_id FK
        string nombre
        string tipo_test
        uuid equipo_id FK
        uuid persona_id FK
        string estado
        datetime completado_en
    }
    
    INVITACIONES_DIAGNOSTICO {
        uuid id PK
        uuid diagnostico_id FK
        string email
        uuid persona_id FK
        string token UK
        string estado
    }
    
    PREGUNTAS_DIAGNOSTICO {
        uuid id PK
        int numero_pregunta UK
        string texto_pregunta
        string dimension
        string subdimension
        string competencia
    }
    
    RESPUESTAS_DIAGNOSTICO {
        uuid id PK
        uuid invitacion_diagnostico_id FK
        uuid pregunta_id FK
        int puntuacion
    }
    
    RESULTADOS_DIAGNOSTICO {
        uuid id PK
        uuid diagnostico_id FK UK
        decimal puntuacion_general
        string nivel_madurez
        decimal puntuacion_cuerpo
        decimal puntuacion_mente
        decimal puntuacion_alma
    }
    
    COMPETENCIAS_PERSONA {
        uuid id PK
        uuid persona_id FK
        string competencia
        string dimension
        int nivel_actual
        int nivel_objetivo
        date fecha_evaluacion
    }
    
    OBJETIVOS_DESARROLLO {
        uuid id PK
        uuid persona_id FK
        string titulo
        string estado
        int progreso_porcentaje
        date fecha_objetivo
    }
    
    ITEMS_ACCION {
        uuid id PK
        uuid diagnostico_id FK
        uuid empresa_id FK
        string titulo
        string dimension
        string competencia
        string tipo_item
        uuid asignado_a_persona_id FK
        string estado
        string prioridad
        int progreso_porcentaje
    }
    
    CHECK_INS_ITEM_ACCION {
        uuid id PK
        uuid item_accion_id FK
        string estado_nuevo
        int progreso_nuevo
        string comentario
        datetime creado_en
    }
    
    COMENTARIOS_ITEM_ACCION {
        uuid id PK
        uuid item_accion_id FK
        string comentario
        boolean es_privado
        datetime creado_en
    }
    
    SESIONES_USUARIO {
        uuid id PK
        uuid usuario_id FK
        string token UK
        datetime expira_en
    }
    
    INVITACIONES_USUARIO {
        uuid id PK
        string email
        uuid empresa_id FK
        string token UK
        string estado
    }
    
    PERMISOS {
        uuid id PK
        string rol
        string recurso
        string accion
        string alcance
        string tipo_entidad
    }
```

## 🎯 Leyenda de Relaciones

| Símbolo | Significado |
|---------|-------------|
| `||--o{` | Uno a Muchos |
| `||--||` | Uno a Uno |
| `}o--||` | Muchos a Uno |
| `||--o|` | Uno a Uno (opcional) |

## 📊 Cardinalidades Clave

### Rol Admin Equipo (NUEVO v2.2)
- Un **Usuario** puede gestionar **múltiples Equipos** (AsignacionAdminEquipo)
- Un **Equipo** puede tener **múltiples Admins** (AsignacionAdminEquipo)
- Admin tiene **acceso total** a resultados, planes y sesiones de sus miembros

### Coaching Multi-Nivel
- Un **Coach** puede tener múltiples asignaciones:
  - Organizacionales (1 empresa completa)
  - Equipos (múltiples equipos)
  - Individuales (múltiples coachees)
- Cada asignación tiene sus propias **Sesiones de Coaching**

### Diagnósticos
- Un **Diagnóstico** puede ser:
  - Organizacional (toda la empresa)
  - Equipo (un equipo específico)
  - Individual (una persona)
- Genera un único **Resultado** con puntuaciones por dimensión
- Alimenta **Items de Acción** del plan

### Items de Acción
- Pueden ser de tipo:
  - Organizacional
  - Equipo
  - Individual
- Tienen **Check-ins** para seguimiento
- Tienen **Comentarios** (públicos o privados)

## 🔗 Relaciones Circulares Importantes

1. **EquipoEmpresa ↔ Persona**
   - Un equipo tiene múltiples personas (miembros)
   - Una persona puede ser líder de un equipo

2. **SesionCoaching ↔ SesionCoaching**
   - Una sesión puede referenciar la próxima sesión (planificación)

3. **AreaEmpresa ↔ AreaEmpresa**
   - Jerarquía de áreas (padre-hijos)

---

**Para visualizar:** Copiar el código Mermaid en:
- GitHub/GitLab (render automático)
- https://mermaid.live (editor online)
- VS Code con extensión "Markdown Preview Mermaid Support"
