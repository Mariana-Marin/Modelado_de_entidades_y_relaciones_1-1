# 🏥 Sistema de Gestión de Clínica - Spring Boot

## 📋 Descripción del Proyecto

Sistema de gestión clínica desarrollado con **Spring Boot** que permite administrar médicos, pacientes, tarjetas profesionales e historias clínicas. Utiliza **H2 Database** como base de datos embebida con persistencia en archivo.

---

## 🛠️ Tecnologías Utilizadas

- **Java 17+**
- **Spring Boot 3.x**
- **Spring Data JPA** - Persistencia de datos
- **Hibernate** - ORM (Object-Relational Mapping)
- **H2 Database** - Base de datos embebida
- **Lombok** - Reducción de código boilerplate
- **Maven** - Gestión de dependencias

---

## 📁 Estructura del Proyecto

```
ClinicaSpringBootMarinVanegas/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ClinicaSpringBootMarinVanegas/
│   │   │       ├── ClinicaSpringBootMarinVanegasApplication.java  # Clase principal
│   │   │       └── models/                                         # Entidades JPA
│   │   │           ├── Medico.java
│   │   │           ├── Paciente.java
│   │   │           ├── TarjetaProfesional.java
│   │   │           └── HistoriaClinica.java
│   │   │
│   │   └── resources/
│   │       └── application.properties                              # Configuración
│   │
│   └── test/
│
├── data/                                                            # Archivos de BD H2
│   └── clinica_db.mv.db
│
├── pom.xml                                                          # Dependencias Maven
└── README.md
```

---

## 📦 Entidades del Sistema

### 1️⃣ **Médico** (`Medico.java`)

Almacena información de los médicos registrados.

**Campos:**
- `id` (Integer, PK, auto-generado)
- `name` (String, obligatorio)
- `birthDate` (LocalDate, obligatorio)
- `tipoDocumento` (String, único, obligatorio)
- `documento` (String, obligatorio)
- `especialidad` (String, obligatorio)
- `hospital` (String, opcional)
- `telefono` (String, obligatorio)
- `email` (String, único, obligatorio)
- `tarifaConsulta` (Double, obligatorio)

**Relaciones:**
- **1:1** con `TarjetaProfesional` (un médico tiene una tarjeta profesional)

---

### 2️⃣ **Paciente** (`Paciente.java`)

Gestiona la información de los pacientes.

**Campos:**
- `id` (Integer, PK, auto-generado)
- `name` (String, obligatorio)
- `birthDate` (LocalDate, obligatorio)
- `tipoDocumento` (String, único, obligatorio)
- `documento` (String, obligatorio)
- `telefono` (String, obligatorio)
- `email` (String, único, obligatorio)

**Relaciones:**
- **1:1** con `HistoriaClinica` (un paciente tiene una historia clínica)

---

### 3️⃣ **Tarjeta Profesional** (`TarjetaProfesional.java`)

Documenta la acreditación profesional del médico.

**Campos:**
- `idTarjeta` (Integer, PK, auto-generado)
- `medico_id` (FK, único, obligatorio)
- `numeroTarjeta` (String, único, obligatorio)
- `entidadEmisora` (String, obligatorio)
- `fechaExpedicion` (LocalDate, obligatorio)
- `fechaVencimiento` (LocalDate, obligatorio)
- `lugarExpedicion` (String, opcional)
- `fotoFrontal` (String, opcional - ruta)
- `fotoTrasera` (String, opcional - ruta)
- `fotoMedico` (String, opcional - ruta)

**Relaciones:**
- **1:1** con `Medico`

---

### 4️⃣ **Historia Clínica** (`HistoriaClinica.java`)

Registra el historial médico completo del paciente.

**Campos:**
- `id` (Integer, PK, auto-generado)
- `paciente_id` (FK, único, obligatorio)
- `fechaCreacion` (LocalDate, obligatorio)
- `tipoSangre` (String, opcional)
- `factorRh` (String, opcional)
- `peso` (String, opcional)
- `altura` (String, opcional)
- `antecedentesMedicos` (String, opcional, hasta 500 caracteres)
- `alergias` (String, opcional, hasta 500 caracteres)
- `medicamentosActuales` (String, opcional, hasta 500 caracteres)
- `historialEnfermedades` (String, opcional, hasta 1000 caracteres)

**Relaciones:**
- **1:1** con `Paciente`

---

## ⚙️ Configuración (`application.properties`)

```properties
spring.application.name=ClinicaSpringBootMarinVanegas

# Base de datos H2 persistente
spring.datasource.url=jdbc:h2:file:./data/clinica_db
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# Consola H2: http://localhost:8080/h2-console
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# JPA/Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

**Parámetros clave:**
- `ddl-auto=update`: Crea/actualiza tablas automáticamente
- `show-sql=true`: Muestra consultas SQL en consola
- `format_sql=true`: Formatea las consultas para mejor legibilidad

---

## 🚀 Cómo Ejecutar el Proyecto

### Requisitos Previos

- **Java 17+** instalado
- **Maven** instalado
- IDE recomendado: **IntelliJ IDEA**

### Pasos

1. **Clonar/abrir el proyecto en IntelliJ IDEA**

2. **Compilar el proyecto:**
   ```bash
   mvn clean install
   ```

3. **Ejecutar la aplicación:**
   ```bash
   mvn spring-boot:run
   ```
   O ejecutar `ClinicaSpringBootMarinVanegasApplication.java` desde el IDE.

4. **Acceder a la consola H2:**
   - URL: `http://localhost:8080/h2-console`
   - **JDBC URL**: `jdbc:h2:file:./data/clinica_db`
   - **Username**: `sa`
   - **Password**: (dejar vacío)

---

## 📊 Modelo de Base de Datos

### Diagrama de Relaciones

```
┌─────────────┐         ┌──────────────────────┐
│   Medico    │ 1:1 ────│ TarjetaProfesional   │
└─────────────┘         └──────────────────────┘

┌─────────────┐         ┌──────────────────────┐
│  Paciente   │ 1:1 ────│  HistoriaClinica     │
└─────────────┘         └──────────────────────┘
```

### Tablas Generadas

- `Medico`
- `Paciente`
- `TarjetaProfesional`
- `HistoriaClinica`

### Estrategia de Herencia

- Utiliza `@Inheritance(strategy = InheritanceType.JOINED)` en las entidades base
- Permite extensión futura de las entidades

---

## 🔧 Funcionalidades Implementadas

### ✅ Gestión de Médicos
- Registro completo de médicos con datos personales y profesionales
- Validación de correo único y documento único
- Asociación con tarjeta profesional

### ✅ Gestión de Pacientes
- Registro de pacientes con datos de contacto
- Validación de unicidad de email y documento
- Vinculación automática con historia clínica

### ✅ Gestión de Tarjetas Profesionales
- Registro de credenciales médicas
- Almacenamiento de referencias a fotografías de documentos
- Control de vigencia (fecha de expedición y vencimiento)

### ✅ Gestión de Historias Clínicas
- Registro completo del historial médico del paciente
- Información de antecedentes, alergias y medicamentos
- Datos antropométricos (peso, altura, tipo de sangre)

---

## 📝 Anotaciones Clave Utilizadas

### JPA/Hibernate
- `@Entity` - Define la clase como entidad de BD
- `@Table(name="...")` - Especifica nombre de tabla
- `@Id` - Marca el identificador primario
- `@GeneratedValue` - Genera valores automáticamente
- `@Column` - Configura restricciones de columna
- `@OneToOne` - Define relación uno a uno
- `@JoinColumn` - Especifica columna de clave foránea
- `@Inheritance` - Define estrategia de herencia

### Lombok
- `@Data` - Genera getters, setters, toString, equals, hashCode
- `@NoArgsConstructor` - Constructor sin argumentos
- `@AllArgsConstructor` - Constructor con todos los argumentos
- `@SuperBuilder` - Patrón builder para herencia

---

## 🔍 Verificación de la Base de Datos

### Acceso a la Consola H2

1. Ejecuta la aplicación
2. Abre el navegador en: `http://localhost:8080/h2-console`
3. Usa las siguientes credenciales:
   - **JDBC URL**: `jdbc:h2:file:./data/clinica_db`
   - **Username**: `sa`
   - **Password**: (dejar vacío)

### Consultas SQL Útiles

```sql
-- Ver todas las tablas creadas
SELECT * FROM INFORMATION_SCHEMA.TABLES;

-- Ver médicos registrados
SELECT * FROM Medico;

-- Ver pacientes registrados
SELECT * FROM Paciente;

-- Ver tarjetas profesionales
SELECT * FROM TarjetaProfesional;

-- Ver historias clínicas
SELECT * FROM HistoriaClinica;

-- Consulta con JOIN: Médicos y sus tarjetas profesionales
SELECT m.name, m.especialidad, t.numeroTarjeta, t.entidadEmisora
FROM Medico m
LEFT JOIN TarjetaProfesional t ON m.id = t.medico_id;

-- Consulta con JOIN: Pacientes y sus historias clínicas
SELECT p.name, p.email, h.tipoSangre, h.factorRh
FROM Paciente p
LEFT JOIN HistoriaClinica h ON p.id = h.paciente_id;
```

---

## 🎯 Próximas Funcionalidades (Sugeridas)

- [ ] **Capa de Repositorio**: Crear interfaces que extiendan `JpaRepository`
- [ ] **Capa de Servicio**: Implementar lógica de negocio
- [ ] **Controladores REST**: Endpoints para CRUD de cada entidad
- [ ] **Validación**: Implementar Bean Validation (`@Valid`, `@NotNull`, etc.)
- [ ] **DTOs**: Crear objetos de transferencia de datos
- [ ] **Manejo de Excepciones**: Controlador global de excepciones
- [ ] **Seguridad**: Spring Security con autenticación JWT
- [ ] **Documentación API**: Integrar Swagger/OpenAPI
- [ ] **Gestión de Citas**: Nueva entidad para agendar consultas
- [ ] **Reportes**: Generar PDFs con información médica
- [ ] **Testing**: Pruebas unitarias e integración
- [ ] **Migración BD**: Soporte para PostgreSQL/MySQL en producción

---

## 🐛 Solución de Problemas Comunes

### ❌ Las tablas no aparecen en H2

**Solución:**
1. Verifica que `@EntityScan("com.example.ClinicaSpringBootMarinVanegas.models")` esté en la clase principal
2. Asegúrate de que la URL JDBC sea exactamente: `jdbc:h2:file:./data/clinica_db`
3. Revisa los logs de inicio para confirmar que las tablas se están creando
4. Verifica que el paquete de las entidades sea correcto

### ❌ Error de unicidad en documentos o emails

**Solución:**
- Verifica que no existan registros duplicados antes de insertar
- Los campos `email` y `tipoDocumento` deben ser únicos por entidad
- Usa consultas SQL para verificar duplicados antes de insertar

### ❌ Error al iniciar la aplicación

**Solución:**
1. Verifica que todas las dependencias de Maven estén correctamente descargadas
2. Ejecuta `mvn clean install` para reconstruir el proyecto
3. Revisa que Java 17+ esté instalado y configurado correctamente

### ❌ No se muestra la consola H2

**Solución:**
- Verifica que `spring.h2.console.enabled=true` esté en `application.properties`
- Accede a: `http://localhost:8080/h2-console`
- Verifica que la aplicación esté corriendo en el puerto 8080

---

## 📚 Recursos Adicionales

- [Documentación Spring Boot](https://spring.io/projects/spring-boot)
- [Documentación Spring Data JPA](https://spring.io/projects/spring-data-jpa)
- [H2 Database Documentation](https://www.h2database.com/html/main.html)
- [Project Lombok](https://projectlombok.org/)

---

## 👤 Autor

**Mariana Marín Vanegas**

Proyecto desarrollado como parte del aprendizaje de Spring Boot y JPA/Hibernate.

---

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---


**Última actualización:** Octubre 2025

