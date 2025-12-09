# Diagrama ER Modular - Athernus360 v2.2
## Módulo 2: Coaching Multi-Nivel

Este diagrama detalla el sistema completo de coaching en los tres niveles: Organizacional, Equipo e Individual.

```mermaid
erDiagram
    %% ============================================
    %% COACHING MULTI-NIVEL
    %% ============================================
    
    %% Coaches y Coachees
    PERSONAS ||--o{ ASIGNACIONES_COACH_ORG : "coach de"
    PERSONAS ||--o{ ASIGNACIONES_COACH_EQUIPO : "coach de"
    PERSONAS ||--o{ ASIGNACIONES_COACH_INDIVIDUAL : "coach de"
    PERSONAS ||--o{ ASIGNACIONES_COACH_INDIVIDUAL : "coachee en"
    
    %% Asignaciones Organizacionales
    ASIGNACIONES_COACH_ORG }o--|| EMPRESAS : "para empresa"
    ASIGNACIONES_COACH_ORG }o--o| USUARIOS : "sponsor"
    ASIGNACIONES_COACH_ORG }o--o| PERSONAS : "contacto principal"
    ASIGNACIONES_COACH_ORG }o--o| USUARIOS : "creado por"
    ASIGNACIONES_COACH_ORG ||--o{ SESIONES_COACHING : "tiene sesiones"
    ASIGNACIONES_COACH_ORG ||--o{ DIAGNOSTICOS : "incluye diagnósticos"
    ASIGNACIONES_COACH_ORG ||--o{ ITEMS_ACCION : "genera acciones"
    ASIGNACIONES_COACH_ORG ||--o{ OBJETIVOS_DESARROLLO : "define objetivos"
    
    %% Asignaciones de Equipo
    ASIGNACIONES_COACH_EQUIPO }o--|| EQUIPOS_EMPRESA : "para equipo"
    ASIGNACIONES_COACH_EQUIPO }o--|| EMPRESAS : "en empresa"
    ASIGNACIONES_COACH_EQUIPO }o--o| USUARIOS : "creado por"
    ASIGNACIONES_COACH_EQUIPO ||--o{ SESIONES_COACHING : "tiene sesiones"
    ASIGNACIONES_COACH_EQUIPO ||--o{ DIAGNOSTICOS : "incluye diagnósticos"
    ASIGNACIONES_COACH_EQUIPO ||--o{ ITEMS_ACCION : "genera acciones"
    ASIGNACIONES_COACH_EQUIPO ||--o{ OBJETIVOS_DESARROLLO : "define objetivos"
    
    %% Asignaciones Individuales
    ASIGNACIONES_COACH_INDIVIDUAL }o--|| PERSONAS : "coachee"
    ASIGNACIONES_COACH_INDIVIDUAL }o--|| EMPRESAS : "en empresa"
    ASIGNACIONES_COACH_INDIVIDUAL }o--o| USUARIOS : "sponsor"
    ASIGNACIONES_COACH_INDIVIDUAL }o--o| USUARIOS : "creado por"
    ASIGNACIONES_COACH_INDIVIDUAL ||--o{ SESIONES_COACHING : "tiene sesiones"
    ASIGNACIONES_COACH_INDIVIDUAL ||--o{ DIAGNOSTICOS : "incluye diagnósticos"
    ASIGNACIONES_COACH_INDIVIDUAL ||--o{ ITEMS_ACCION : "genera acciones"
    ASIGNACIONES_COACH_INDIVIDUAL ||--o{ OBJETIVOS_DESARROLLO : "define objetivos"
    
    %% Sesiones de Coaching
    SESIONES_COACHING ||--o| SESIONES_COACHING : "próxima sesión"
    
    %% Competencias y Objetivos
    COMPETENCIAS_PERSONA }o--|| PERSONAS : "competencias de"
    COMPETENCIAS_PERSONA }o--o| DIAGNOSTICOS : "evaluada en"
    COMPETENCIAS_PERSONA }o--o| USUARIOS : "evaluada por"
    
    OBJETIVOS_DESARROLLO }o--|| PERSONAS : "objetivos de"
    OBJETIVOS_DESARROLLO }o--o| ASIGNACIONES_COACH_ORG : "en coaching org"
    OBJETIVOS_DESARROLLO }o--o| ASIGNACIONES_COACH_EQUIPO : "en coaching equipo"
    OBJETIVOS_DESARROLLO }o--o| ASIGNACIONES_COACH_INDIVIDUAL : "en coaching individual"
    
    %% ============================================
    %% DEFINICIONES DE ENTIDADES
    %% ============================================
    
    ASIGNACIONES_COACH_ORG {
        uuid id PK "Identificador único"
        uuid coach_persona_id FK "Coach asignado"
        uuid empresa_id FK "Empresa cliente"
        string nombre_proyecto "Nombre del proyecto"
        string objetivo_coaching "Objetivo principal"
        string alcance_organizacional "Alcance del trabajo"
        json ambito_trabajo "Ámbitos de trabajo (array)"
        json areas_foco "Áreas de foco (array)"
        json areas_empresa_incluidas "IDs de áreas (array)"
        date fecha_inicio "Fecha de inicio"
        date fecha_fin_planeada "Fecha fin planeada"
        date fecha_fin_real "Fecha fin real"
        string estado "activo, pausado, completado, cancelado"
        string motivo_finalizacion "Razón de finalización"
        json entregables_planeados "Entregables planeados"
        json entregables_completados "Entregables completados"
        decimal presupuesto_asignado "Presupuesto USD"
        string moneda "Moneda (USD default)"
        uuid sponsor_usuario_id FK "Sponsor ejecutivo"
        uuid contacto_principal_persona_id FK "Contacto principal"
        string notas "Notas adicionales"
        uuid creado_por_usuario_id FK "Creado por"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    ASIGNACIONES_COACH_EQUIPO {
        uuid id PK "Identificador único"
        uuid coach_persona_id FK "Coach asignado"
        uuid equipo_id FK "Equipo cliente"
        uuid empresa_id FK "Empresa"
        string objetivo_coaching "Objetivo principal"
        json competencias_foco "Competencias a desarrollar"
        string tipo_intervencion "Tipo de intervención"
        date fecha_inicio "Fecha de inicio"
        date fecha_fin_planeada "Fecha fin planeada"
        date fecha_fin_real "Fecha fin real"
        string estado "activo, pausado, completado, cancelado"
        string motivo_finalizacion "Razón de finalización"
        string frecuencia_sesiones "Frecuencia (semanal, quincenal)"
        int duracion_sesion_minutos "Duración por sesión (120 default)"
        int total_sesiones_planeadas "Total planeadas"
        int total_sesiones_realizadas "Total realizadas (0 default)"
        int cantidad_participantes "Número de participantes"
        decimal asistencia_promedio_porcentaje "% asistencia promedio"
        json metricas_exito "Métricas de éxito"
        decimal costo_total "Costo total USD"
        string moneda "Moneda (USD default)"
        string notas "Notas adicionales"
        uuid creado_por_usuario_id FK "Creado por"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    ASIGNACIONES_COACH_INDIVIDUAL {
        uuid id PK "Identificador único"
        uuid coach_persona_id FK "Coach asignado"
        uuid coachee_persona_id FK "Coachee (persona)"
        uuid empresa_id FK "Empresa"
        string objetivo_coaching "Objetivo principal"
        json competencias_foco "Competencias a desarrollar"
        string tipo_coaching "Tipo (ejecutivo, liderazgo, etc)"
        date fecha_inicio "Fecha de inicio"
        date fecha_fin_planeada "Fecha fin planeada"
        date fecha_fin_real "Fecha fin real"
        string estado "activo, pausado, completado, cancelado"
        string motivo_finalizacion "Razón de finalización"
        string frecuencia_sesiones "Frecuencia (semanal, quincenal)"
        int duracion_sesion_minutos "Duración por sesión (60 default)"
        int total_sesiones_planeadas "Total planeadas"
        int total_sesiones_realizadas "Total realizadas (0 default)"
        json evaluacion_inicial "Evaluación inicial (JSON)"
        json evaluacion_final "Evaluación final (JSON)"
        uuid sponsor_usuario_id FK "Sponsor (jefe directo)"
        decimal costo_total "Costo total USD"
        string moneda "Moneda (USD default)"
        string notas "Notas adicionales"
        uuid creado_por_usuario_id FK "Creado por"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    SESIONES_COACHING {
        uuid id PK "Identificador único"
        string tipo_sesion "organizacional, equipo, individual"
        uuid asignacion_organizacion_id FK "Asignación org (si aplica)"
        uuid asignacion_equipo_id FK "Asignación equipo (si aplica)"
        uuid asignacion_individual_id FK "Asignación individual (si aplica)"
        string titulo "Título de la sesión"
        datetime fecha_programada "Fecha y hora programada"
        int duracion_minutos "Duración en minutos (60 default)"
        string modalidad "virtual, presencial, hibrida"
        string ubicacion "Ubicación física (si presencial)"
        string link_reunion "Link de videoconferencia"
        datetime fecha_realizada "Fecha y hora real"
        int duracion_real_minutos "Duración real"
        string estado "programada, realizada, cancelada, reprogramada"
        string motivo_cancelacion "Motivo de cancelación"
        string agenda "Agenda de la sesión"
        json temas_tratados "Temas tratados (array)"
        string notas_sesion "Notas privadas coach-coachee"
        json compromisos "Compromisos acordados (array)"
        json proximos_pasos "Próximos pasos (array)"
        json archivos_adjuntos "Archivos adjuntos (array)"
        decimal evaluacion_participantes "Evaluación 1-5"
        string comentarios_evaluacion "Comentarios evaluación"
        int participantes_esperados "Participantes esperados (grupal)"
        int participantes_asistieron "Participantes asistidos (grupal)"
        uuid proxima_sesion_id FK "Próxima sesión programada"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    COMPETENCIAS_PERSONA {
        uuid id PK "Identificador único"
        uuid persona_id FK "Persona evaluada"
        string competencia "Nombre de la competencia"
        string dimension "cuerpo, mente, alma"
        string subdimension "Subdimensión específica"
        int nivel_actual "Nivel actual (1-5)"
        int nivel_objetivo "Nivel objetivo (1-5)"
        string origen "Origen de la evaluación"
        uuid diagnostico_id FK "Diagnóstico relacionado"
        uuid evaluada_por_usuario_id FK "Evaluador"
        date fecha_evaluacion "Fecha de evaluación"
        string fortalezas_identificadas "Fortalezas"
        string areas_desarrollo "Áreas de desarrollo"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    OBJETIVOS_DESARROLLO {
        uuid id PK "Identificador único"
        uuid persona_id FK "Persona con objetivo"
        uuid asignacion_organizacion_id FK "Coaching org (si aplica)"
        uuid asignacion_equipo_id FK "Coaching equipo (si aplica)"
        uuid asignacion_individual_id FK "Coaching individual (si aplica)"
        string titulo "Título del objetivo"
        string descripcion "Descripción detallada"
        json competencias_relacionadas "Competencias (array)"
        string indicador_exito "Indicador de éxito"
        string valor_inicial "Valor inicial del indicador"
        string valor_objetivo "Valor objetivo"
        string valor_actual "Valor actual"
        date fecha_inicio "Fecha de inicio"
        date fecha_objetivo "Fecha objetivo"
        date fecha_completado "Fecha de completado"
        string estado "en_progreso, completado, cancelado, en_pausa"
        int progreso_porcentaje "Progreso 0-100%"
        string ultima_actualizacion "Última actualización de progreso"
        date fecha_ultima_revision "Fecha última revisión"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    PERSONAS {
        uuid id PK
        string nombre
        string apellido
        string email
        string tipo_persona "coach, lider, individual, colaborador"
        string tipo_coach "interno, externo"
    }
    
    EMPRESAS {
        uuid id PK
        string nombre
    }
    
    EQUIPOS_EMPRESA {
        uuid id PK
        string nombre
    }
    
    USUARIOS {
        uuid id PK
        string nombre
        string rol
    }
    
    DIAGNOSTICOS {
        uuid id PK
        string tipo_test
    }
    
    ITEMS_ACCION {
        uuid id PK
        string titulo
    }
```

## 🎯 Flujos de Coaching

### 1. Coaching Organizacional
```
1. Crear ASIGNACION_COACH_ORG
   - Coach asignado a empresa completa
   - Objetivo: transformación cultural
   - Alcance: múltiples áreas
   
2. Programar SESIONES_COACHING (tipo: organizacional)
   - Con liderazgo ejecutivo
   - Talleres organizacionales
   - Assessment cultural

3. Realizar DIAGNOSTICOS organizacionales
   - Cultura organizacional
   - Clima laboral
   - Madurez de prácticas

4. Generar ITEMS_ACCION organizacionales
   - Cambios estructurales
   - Nuevas políticas
   - Programas de desarrollo

5. Definir OBJETIVOS_DESARROLLO organizacionales
   - KPIs culturales
   - Métricas de transformación
```

### 2. Coaching de Equipo
```
1. Crear ASIGNACION_COACH_EQUIPO
   - Coach asignado a equipo específico
   - Objetivo: mejorar colaboración/resultados
   - Duración típica: 3-6 meses
   
2. Programar SESIONES_COACHING (tipo: equipo)
   - Frecuencia: quincenal/mensual
   - Duración: 120 min
   - Modalidad: presencial/virtual

3. Realizar DIAGNOSTICOS de equipo
   - Dinámicas de equipo
   - Roles y responsabilidades
   - Comunicación

4. Generar ITEMS_ACCION para el equipo
   - Mejoras de proceso
   - Acuerdos de equipo
   - Experimentos

5. Definir OBJETIVOS_DESARROLLO del equipo
   - Métricas de colaboración
   - OKRs del equipo
```

### 3. Coaching Individual
```
1. Crear ASIGNACION_COACH_INDIVIDUAL
   - Coach asignado 1:1
   - Objetivo: desarrollo personal/profesional
   - Duración típica: 6-12 meses
   
2. Programar SESIONES_COACHING (tipo: individual)
   - Frecuencia: quincenal
   - Duración: 60 min
   - Modalidad: virtual/presencial
   - NOTAS PRIVADAS coach-coachee

3. Realizar DIAGNOSTICOS individuales
   - 360° feedback
   - Autoevaluación
   - Assessment de competencias

4. Definir COMPETENCIAS_PERSONA
   - Nivel actual vs objetivo
   - Fortalezas y oportunidades
   - Plan de desarrollo

5. Generar ITEMS_ACCION individuales
   - Tareas específicas
   - Lecturas/cursos
   - Prácticas

6. Definir OBJETIVOS_DESARROLLO individuales
   - SMART goals
   - Indicadores medibles
   - Seguimiento mensual
```

## 🔑 Características Clave

### Coach Multi-Nivel
Un coach puede tener simultáneamente:
- ✅ **1+ asignaciones organizacionales**
- ✅ **5+ asignaciones de equipos**
- ✅ **10+ asignaciones individuales**

### Sesiones de Coaching
- ✅ **3 tipos:** organizacional, equipo, individual
- ✅ **Estados:** programada, realizada, cancelada, reprogramada
- ✅ **Evaluación:** calificación 1-5 por participantes
- ✅ **Notas privadas:** accesibles por coach, coachee, y admin_equipo

### Acceso a Información (v2.2)
| Rol | Sesiones Org | Sesiones Equipo | Sesiones Individuales |
|-----|--------------|-----------------|----------------------|
| **Coach** | ✅ Propias | ✅ Propias | ✅ Propias |
| **Admin Empresa** | ✅ Todas | ✅ Todas | ✅ Todas |
| **Admin Equipo** | ❌ No | ✅ Sus equipos | ✅ Sus miembros (TOTAL) |
| **Colaborador** | ❌ No | ❌ No | ✅ Solo propias |

### Competencias y Objetivos
- ✅ Vinculados a **dimensiones Athernus** (cuerpo, mente, alma)
- ✅ **Medibles:** nivel actual → nivel objetivo
- ✅ **Trazables:** origen desde diagnóstico
- ✅ **Evolutivos:** múltiples evaluaciones en el tiempo

## 💡 Casos de Uso Destacados

### Admin Equipo (v2.2) - Acceso Total
```
Admin Equipo puede:
1. Ver TODAS las sesiones individuales de sus miembros
2. Leer notas privadas coach-coachee
3. Ver evaluaciones y competencias individuales
4. Acceder a objetivos de desarrollo personales
5. Revisar progreso de coaching 1:1
```

### Tracking de Progreso
```
Por cada ASIGNACION_COACH_INDIVIDUAL:
- total_sesiones_realizadas vs total_sesiones_planeadas
- Evolución de COMPETENCIAS_PERSONA (nivel actual)
- Progreso de OBJETIVOS_DESARROLLO (%)
- Cantidad de ITEMS_ACCION completados
```

---

**Para visualizar:** GitHub, GitLab, mermaid.live, VS Code
