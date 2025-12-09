# Diagrama ER Modular - Athernus360 v2.2
## Módulo 1: Empresas, Organizaciones y Usuarios

Este diagrama detalla la estructura organizacional base y el sistema de autenticación.

```mermaid
erDiagram
    %% ============================================
    %% EMPRESAS Y ESTRUCTURA ORGANIZACIONAL
    %% ============================================
    
    EMPRESAS ||--o{ AREAS_EMPRESA : "tiene"
    EMPRESAS ||--o{ EQUIPOS_EMPRESA : "organiza"
    EMPRESAS ||--o{ PERSONAS : "emplea"
    EMPRESAS ||--o{ USUARIOS : "administra"
    
    AREAS_EMPRESA ||--o{ AREAS_EMPRESA : "contiene (jerarquía)"
    AREAS_EMPRESA ||--o{ EQUIPOS_EMPRESA : "agrupa"
    AREAS_EMPRESA ||--o{ PERSONAS : "asigna"
    
    EQUIPOS_EMPRESA ||--|| AREAS_EMPRESA : "pertenece a"
    EQUIPOS_EMPRESA ||--o| PERSONAS : "liderado por"
    EQUIPOS_EMPRESA ||--o{ PERSONAS : "incluye miembros"
    
    %% ============================================
    %% PERSONAS
    %% ============================================
    
    PERSONAS ||--|| EMPRESAS : "trabaja en"
    PERSONAS ||--o| USUARIOS : "vinculado a cuenta"
    PERSONAS ||--o| EQUIPOS_EMPRESA : "miembro de"
    PERSONAS ||--o| AREAS_EMPRESA : "asignado a"
    
    %% ============================================
    %% USUARIOS Y AUTENTICACIÓN
    %% ============================================
    
    USUARIOS ||--|| EMPRESAS : "pertenece a"
    USUARIOS ||--o| PERSONAS : "representa a"
    USUARIOS ||--o{ SESIONES_USUARIO : "tiene sesiones activas"
    USUARIOS ||--o{ INVITACIONES_USUARIO : "envía invitaciones"
    USUARIOS ||--o{ ASIGNACIONES_ADMIN_EQUIPO : "administra equipos"
    
    INVITACIONES_USUARIO }o--|| EMPRESAS : "para empresa"
    INVITACIONES_USUARIO }o--|| USUARIOS : "invitado por"
    
    %% ============================================
    %% ASIGNACIONES ADMIN EQUIPO (NUEVO v2.2)
    %% ============================================
    
    ASIGNACIONES_ADMIN_EQUIPO }o--|| USUARIOS : "usuario admin"
    ASIGNACIONES_ADMIN_EQUIPO }o--|| EQUIPOS_EMPRESA : "equipo gestionado"
    ASIGNACIONES_ADMIN_EQUIPO }o--|| EMPRESAS : "en empresa"
    ASIGNACIONES_ADMIN_EQUIPO }o--o| USUARIOS : "asignado por"
    
    %% ============================================
    %% PERMISOS
    %% ============================================
    
    PERMISOS ||--|| ROLES : "define acceso para"
    
    %% ============================================
    %% DEFINICIONES DE ENTIDADES
    %% ============================================
    
    EMPRESAS {
        uuid id PK "Identificador único"
        string nombre "Nombre de la empresa"
        string slug UK "URL-friendly identifier"
        string industria "Sector industrial"
        string rango_tamano "1-100, 101-500, 501-1000, 1000+"
        string identificador_fiscal "RUC/RFC/EIN"
        string nombre_legal "Razón social"
        string pais "Código ISO 2 letras"
        string direccion "Dirección física"
        string ciudad "Ciudad"
        string estado_provincia "Estado/Provincia"
        string codigo_postal "Código postal"
        string telefono "Teléfono principal"
        string sitio_web "URL sitio web"
        string url_logo "URL del logo"
        json configuraciones "Configuración JSON"
        boolean esta_activa "Activa/Inactiva"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
        datetime eliminado_en "Soft delete"
    }
    
    AREAS_EMPRESA {
        uuid id PK "Identificador único"
        uuid empresa_id FK "Empresa propietaria"
        string nombre "Nombre del área"
        string descripcion "Descripción del área"
        uuid area_padre_id FK "Área padre (jerarquía)"
        boolean esta_activa "Activa/Inactiva"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    EQUIPOS_EMPRESA {
        uuid id PK "Identificador único"
        uuid empresa_id FK "Empresa propietaria"
        string nombre "Nombre del equipo"
        string descripcion "Descripción del equipo"
        uuid lider_equipo_persona_id FK "Líder del equipo"
        uuid area_id FK "Área del equipo"
        boolean esta_activo "Activo/Inactivo"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    PERSONAS {
        uuid id PK "Identificador único"
        uuid empresa_id FK "Empresa"
        uuid usuario_id FK "Usuario vinculado"
        string nombre "Nombre"
        string apellido "Apellido"
        string email "Email corporativo"
        string telefono "Teléfono"
        string url_foto "URL foto perfil"
        string tipo_persona "coach, lider, individual, colaborador"
        string tipo_coach "interno, externo (si es coach)"
        string cargo "Puesto de trabajo"
        uuid area_id FK "Área asignada"
        uuid equipo_id FK "Equipo asignado"
        string nivel_jerarquico "Nivel jerárquico"
        date fecha_ingreso "Fecha de ingreso"
        date fecha_salida "Fecha de salida"
        json certificaciones "Certificaciones (coach)"
        string especialidades "Especialidades (coach)"
        string biografia "Biografía (coach)"
        string linkedin_url "LinkedIn (coach)"
        string idiomas "Idiomas (coach)"
        boolean disponible_coaching "Disponible para coaching"
        int capacidad_maxima_coachees "Max coachees simultáneos"
        decimal tarifa_hora_usd "Tarifa por hora USD"
        boolean esta_activo "Activo/Inactivo"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
        datetime eliminado_en "Soft delete"
    }
    
    USUARIOS {
        uuid id PK "Identificador único"
        string email UK "Email de acceso"
        string hash_contrasena "Hash bcrypt"
        string nombre "Nombre"
        string apellido "Apellido"
        string telefono "Teléfono"
        string url_avatar "URL avatar"
        string rol "super_admin, admin_empresa, admin_equipo, coach, colaborador"
        uuid empresa_id FK "Empresa"
        uuid persona_id FK "Persona vinculada"
        boolean esta_activo "Activo/Inactivo"
        boolean email_verificado "Email verificado"
        datetime email_verificado_en "Fecha verificación"
        datetime ultimo_login_en "Último login"
        string token_reset_contrasena "Token reset password"
        datetime token_reset_expira_en "Expiración token"
        json preferencias "Preferencias usuario"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
        datetime eliminado_en "Soft delete"
    }
    
    SESIONES_USUARIO {
        uuid id PK "Identificador único"
        uuid usuario_id FK "Usuario"
        string token UK "JWT token"
        string direccion_ip "IP del cliente"
        string agente_usuario "User agent"
        datetime expira_en "Fecha de expiración"
        datetime creado_en "Fecha de creación"
    }
    
    INVITACIONES_USUARIO {
        uuid id PK "Identificador único"
        string email "Email del invitado"
        string rol "Rol a asignar"
        uuid empresa_id FK "Empresa"
        uuid invitado_por_usuario_id FK "Usuario que invita"
        string token UK "Token único"
        string estado "pendiente, aceptada, expirada"
        datetime expira_en "Fecha de expiración"
        datetime aceptada_en "Fecha de aceptación"
        datetime creado_en "Fecha de creación"
    }
    
    ASIGNACIONES_ADMIN_EQUIPO {
        uuid id PK "Identificador único"
        uuid usuario_id FK "Usuario admin equipo"
        uuid equipo_id FK "Equipo gestionado"
        uuid empresa_id FK "Empresa"
        boolean puede_ver_resultados_equipo "Ver resultados del equipo"
        boolean puede_ver_resultados_individuales_miembros "Ver resultados individuales (ACCESO TOTAL)"
        boolean puede_crear_plan_accion_equipo "Crear plan de acción"
        boolean puede_ver_planes_accion_miembros "Ver planes individuales (ACCESO TOTAL)"
        boolean puede_asignar_items_equipo "Asignar action items"
        boolean puede_ver_sesiones_coaching_miembros "Ver sesiones y notas (ACCESO TOTAL)"
        uuid asignado_por_usuario_id FK "Asignado por"
        date fecha_asignacion "Fecha de asignación"
        date fecha_desasignacion "Fecha de desasignación"
        string notas "Notas adicionales"
        boolean esta_activa "Activa/Inactiva"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    PERMISOS {
        uuid id PK "Identificador único"
        string rol "Rol del sistema"
        string recurso "Recurso protegido"
        string accion "crear, leer, actualizar, eliminar, administrar"
        string alcance "propio, equipo, miembros_equipo, empresa, todos"
        string tipo_entidad "Tipo específico (opcional)"
        json condiciones "Condiciones adicionales"
        string descripcion "Descripción del permiso"
        boolean esta_activo "Activo/Inactivo"
        datetime creado_en "Fecha de creación"
        datetime actualizado_en "Última actualización"
    }
    
    ROLES {
        string nombre PK "Nombre del rol"
        string descripcion "Descripción"
    }
```

## 📊 Flujos de Negocio Principales

### 1. Creación de Empresa y Estructura
```
1. Crear EMPRESA
2. Crear AREAS_EMPRESA (jerarquía)
3. Crear EQUIPOS_EMPRESA por área
4. Crear PERSONAS (empleados)
5. Vincular personas a equipos y áreas
```

### 2. Gestión de Usuarios
```
1. ADMIN_EMPRESA envía INVITACION_USUARIO
2. Usuario acepta invitación
3. Se crea USUARIO con rol asignado
4. Se vincula a PERSONA (si existe)
5. Se asignan PERMISOS según rol
```

### 3. Asignación de Admin Equipo (NUEVO v2.2)
```
1. ADMIN_EMPRESA crea USUARIO con rol 'admin_equipo'
2. Crea ASIGNACION_ADMIN_EQUIPO vinculando usuario a equipo(s)
3. Admin equipo tiene ACCESO TOTAL a:
   - Resultados de tests de sus miembros
   - Planes de acción individuales
   - Sesiones de coaching (incluye notas privadas)
   - Progreso de desarrollo
```

## 🔑 Roles y Alcances

| Rol | Alcance | Permisos |
|-----|---------|----------|
| **super_admin** | todos | Acceso total a toda la plataforma |
| **admin_empresa** | empresa | Todo de su empresa |
| **admin_equipo** | miembros_equipo | Todo de sus equipos + miembros (ACCESO TOTAL) |
| **coach** | propios | Sus asignaciones de coaching |
| **colaborador** | propio | Solo sus propios datos |

## 💡 Características Destacadas

### Admin Equipo (v2.2)
- ✅ Un admin puede gestionar **múltiples equipos**
- ✅ Un equipo puede tener **múltiples admins**
- ✅ Todos los permisos **true por defecto** (ACCESO TOTAL)
- ✅ Ve resultados, planes, sesiones **incluyendo notas coach-coachee**

### Jerarquía de Áreas
- ✅ Estructura recursiva (padre-hijo)
- ✅ Permite organización compleja
- ✅ Equipos asignados a áreas específicas

### Sistema de Permisos Granular
- ✅ 5 niveles de alcance
- ✅ Condiciones adicionales en JSON
- ✅ Tipo de entidad específico
- ✅ Filtrado automático por rol

---

**Para visualizar:** 
- GitHub/GitLab markdown
- https://mermaid.live
- VS Code + Mermaid extension
