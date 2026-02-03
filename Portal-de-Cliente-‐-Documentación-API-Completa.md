# 🚀 Portal de Cliente - Documentación API Completa

## Índice
1. [Descripción General](#descripción-general)
2. [Archivos Creados](#archivos-creados)
3. [Archivos Modificados](#archivos-modificados)
4. [Modelos de Base de Datos](#modelos-de-base-de-datos)
5. [Endpoints de la API](#endpoints-de-la-api)
6. [Páginas de Landing](#páginas-de-landing)
7. [Componentes del CRM](#componentes-del-crm)
8. [Configuración](#configuración)
9. [Flujo de Funcionamiento](#flujo-de-funcionamiento)

---

## Descripción General

El Portal de Cliente es un sistema completo que permite a los clientes de Legalistas:
- Acceder rápidamente al estado de su reclamo
- Aceptar servicios legales digitalmente
- Ver su carpeta digital con información del caso
- Completar checklists de documentación subiendo archivos
- Descargar certificados digitales
- Recibir mensajes de bienvenida personalizados
- Comunicarse con el equipo legal

---

## Archivos Creados

### Backend

#### 1. `src/controllers/client-portal.controller.ts`
**Propósito:** Controlador principal con toda la lógica del portal de cliente.

**Funciones exportadas:**

| Función | Descripción |
|---------|-------------|
| `createPortalAccess` | Crear acceso al portal para un cliente |
| `getPortalByToken` | Obtener información del portal por token (público) |
| `createServiceAcceptance` | Crear formulario de aceptación de servicios |
| `getServiceAcceptanceByToken` | Obtener formulario de aceptación por token (público) |
| `acceptService` | Aceptar servicios - crea portal completo automáticamente |
| `rejectService` | Rechazar servicios (público) |
| `createDigitalFolder` | Crear carpeta digital |
| `getDigitalFolderByToken` | Obtener carpeta digital por token (público) |
| `addDocumentToFolder` | Agregar documento a carpeta digital |
| `createDocumentChecklist` | Crear checklist de documentación |
| `getChecklistByToken` | Obtener checklist por token (público) |
| `updateChecklistItem` | Actualizar estado de item del checklist (subir documento) |
| `reviewChecklistItem` | Revisar item del checklist (admin) |
| `createDigitalCertificate` | Crear certificado digital |
| `getCertificateByToken` | Obtener certificado por token (público) |
| `createWelcomeMessage` | Crear mensaje de bienvenida |
| `getWelcomeMessages` | Obtener mensajes de un usuario |
| `markMessageAsRead` | Marcar mensaje como leído |
| `getUnreadAlerts` | Obtener alertas no leídas |
| `markAlertAsRead` | Marcar alerta como leída |
| `sendClientMessage` | Enviar mensaje desde el portal (público) |
| `uploadClientDocument` | Subir documento desde el portal (público) |

---

#### 2. `src/routes/client-portal.routes.ts`
**Propósito:** Definición de rutas del portal de cliente.

**Rutas Públicas (sin autenticación):**
```
GET  /public/portal/:token                    - Obtener portal por token
GET  /public/acceptance/:token                - Obtener formulario de aceptación
POST /public/acceptance/:token/accept         - Aceptar servicios
POST /public/acceptance/:token/reject         - Rechazar servicios
GET  /public/folder/:token                    - Obtener carpeta digital
GET  /public/checklist/:token                 - Obtener checklist
PATCH /public/checklist/:token/item/:itemId   - Actualizar item (subir documento)
GET  /public/certificate/:token               - Obtener certificado
POST /public/portal/:token/message            - Enviar mensaje
POST /public/portal/:token/document           - Subir documento
```

**Rutas Protegidas (requieren autenticación):**
```
POST   /portal/access                  - Crear acceso al portal
POST   /service-acceptance             - Crear formulario de aceptación
POST   /folder                         - Crear carpeta digital
POST   /folder/:folderId/document      - Agregar documento a carpeta
POST   /checklist                      - Crear checklist
PATCH  /checklist/item/:itemId/review  - Revisar item (admin)
POST   /certificate                    - Crear certificado
POST   /message                        - Crear mensaje de bienvenida
GET    /messages/:userId               - Obtener mensajes de usuario
PATCH  /message/:messageId/read        - Marcar mensaje como leído
GET    /alerts                         - Obtener alertas no leídas
PATCH  /alert/:alertId/read            - Marcar alerta como leída
```

---

#### 3. `src/config/multerChecklistConfig.ts`
**Propósito:** Configuración de Multer para subida de documentos del checklist.

**Características:**
- Almacenamiento: `/upload/checklist_documents/`
- Tamaño máximo: 10MB
- Tipos permitidos: JPG, JPEG, PNG, GIF, PDF, DOC, DOCX, XLS, XLSX
- Nombre de archivo: `checklist-{timestamp}-{random}.{ext}`

```typescript
import multer from 'multer'
import path from 'path'
import fs from 'fs'

const uploadDir = path.join(process.cwd(), 'upload', 'checklist_documents')

if (!fs.existsSync(uploadDir)) {
  fs.mkdirSync(uploadDir, { recursive: true })
}

const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, uploadDir)
  },
  filename: (req, file, cb) => {
    const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1e9)
    const ext = path.extname(file.originalname)
    cb(null, `checklist-${uniqueSuffix}${ext}`)
  }
})

const fileFilter = (req: any, file: Express.Multer.File, cb: multer.FileFilterCallback) => {
  const allowedTypes = [
    'image/jpeg', 'image/jpg', 'image/png', 'image/gif',
    'application/pdf',
    'application/msword',
    'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
    'application/vnd.ms-excel',
    'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
  ]
  
  if (allowedTypes.includes(file.mimetype)) {
    cb(null, true)
  } else {
    cb(new Error('Tipo de archivo no permitido'))
  }
}

const checklistUpload = multer({
  storage,
  fileFilter,
  limits: { fileSize: 10 * 1024 * 1024 } // 10MB
})

export default checklistUpload
```

---

### Landing Page (Legalistas_Landing_Page)

#### 4. `src/app/(main)/mi-caso/[token]/page.tsx`
**Propósito:** Portal principal del cliente.

**Características:**
- Vista de estado del caso
- Timeline de actividad (historial)
- Pestaña de documentación con link a subir documentos
- Pestaña de mensajes
- Pestaña de certificados
- Carpeta digital con información
- Envío de mensajes al equipo legal

**Interfaces principales:**
```typescript
interface PortalData {
  access: { token, leadId?, caseId?, userId }
  case: CaseData | null
  lead: LeadData | null
  checklist: Checklist | null
  folder: Folder | null
  certificates: Certificate[]
  messages: WelcomeMessage[]
}
```

---

#### 5. `src/app/(main)/aceptar-servicio/[token]/page.tsx`
**Propósito:** Página de aceptación de servicios legales.

**Características:**
- Muestra información del caso (nombre, fecha accidente, tipo reclamo)
- Logo institucional SRT
- Términos y condiciones
- Campo de firma digital
- Botones de aceptar/rechazar
- Redirección automática al portal tras aceptar

---

#### 6. `src/app/(main)/certificado/[token]/page.tsx`
**Propósito:** Visualización de certificados digitales.

**Características:**
- Diseño profesional tipo certificado
- Número de certificado único (formato: LEG-YYYY-XXXXXX)
- Información del cliente y caso
- Próximos pasos
- Derechos del cliente
- Canales de contacto
- Botón de descarga/impresión

---

#### 7. `src/app/(main)/mi-documentacion/[token]/page.tsx`
**Propósito:** Página para subir documentos del checklist.

**Características:**
- Lista de documentos requeridos
- Indicador de obligatorio/opcional
- Zona de drag & drop para subir archivos
- Barra de progreso de documentación
- Estados: Pendiente, Subido, Aprobado, Rechazado
- Vista del documento subido
- Integración con timeline del CRM (crea logs automáticamente)

**Interfaces:**
```typescript
interface ChecklistItem {
  id: number
  title: string
  description: string | null
  required: boolean
  status: 'PENDING' | 'UPLOADED' | 'APPROVED' | 'REJECTED'
  documentUrl: string | null
  uploadedAt: string | null
  order: number
}

interface ChecklistData {
  checklist: { id, token, title, description, createdAt }
  items: ChecklistItem[]
  lead: { id, firstName, lastName, email, phone } | null
  acceptance: { id, acceptedAt, serviceName } | null
}
```

---

### Frontend CRM

#### 8. `src/components/crm/ClientPortalButton.tsx`
**Propósito:** Botón para acceder al modal del portal desde el CRM.

```typescript
interface ClientPortalButtonProps {
  leadId: number
  leadName?: string
  className?: string
}
```

---

#### 9. `src/components/crm/ClientPortalModal.tsx`
**Propósito:** Modal completo para gestionar el portal de un lead.

**Pestañas:**
1. **Estado**: Muestra si el lead tiene portal activo, aceptación pendiente, etc.
2. **Crear Aceptación**: Formulario para enviar enlace de aceptación de servicios

**Campos del formulario:**
- Nombre del cliente
- Fecha del accidente
- Tipo de reclamo (Accidente Laboral, Enfermedad Profesional, etc.)
- Descripción del caso
- Días de expiración del enlace (default: 7)

---

## Archivos Modificados

### 1. `prisma/schema.prisma`

**Nuevos modelos agregados:**

```prisma
// ============================================================================
// PORTAL DE CLIENTE - MODELOS
// ============================================================================

// Portal de acceso al cliente
model ClientPortalAccess {
  id              Int       @id @default(autoincrement())
  token           String    @unique @default(uuid())
  leadId          Int?
  caseId          Int?
  userId          Int
  isActive        Boolean   @default(true)
  expiresAt       DateTime?
  lastAccessedAt  DateTime?
  accessCount     Int       @default(0)
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
  lead            CrmLeads? @relation(fields: [leadId], references: [id], onDelete: Cascade)

  @@index([token])
  @@index([leadId])
  @@index([caseId])
  @@index([userId])
  @@map("client_portal_access")
}

// Aceptación de servicios
model ServiceAcceptance {
  id              Int                     @id @default(autoincrement())
  token           String                  @unique @default(uuid())
  leadId          Int
  clientName      String
  accidentDate    DateTime?
  claimType       String
  initialStatus   String                  @default("evaluacion_inicial")
  description     String?                 @db.Text
  status          ServiceAcceptanceStatus @default(PENDING)
  acceptedAt      DateTime?
  rejectedAt      DateTime?
  rejectionReason String?                 @db.Text
  ipAddress       String?
  userAgent       String?                 @db.Text
  signature       String?                 @db.Text
  expiresAt       DateTime
  createdAt       DateTime                @default(now())
  updatedAt       DateTime                @updatedAt
  lead            CrmLeads                @relation(fields: [leadId], references: [id], onDelete: Cascade)

  @@index([token])
  @@index([leadId])
  @@index([status])
  @@map("service_acceptances")
}

// Carpeta digital
model DigitalFolder {
  id              Int      @id @default(autoincrement())
  token           String   @unique @default(uuid())
  leadId          Int?
  caseId          Int?
  title           String
  description     String?  @db.Text
  recommendations String?  @db.Text
  bestPractices   String?  @db.Text
  artRelation     String?  @db.Text
  treatments      String?  @db.Text
  isPublic        Boolean  @default(true)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  documents       DigitalFolderDocument[]
  items           DigitalFolderItem[]
  lead            CrmLeads? @relation(fields: [leadId], references: [id], onDelete: Cascade)

  @@index([token])
  @@index([leadId])
  @@index([caseId])
  @@map("digital_folders")
}

// Documentos de carpeta digital
model DigitalFolderDocument {
  id          Int           @id @default(autoincrement())
  folderId    Int
  title       String
  description String?
  filePath    String
  fileName    String
  fileSize    Int
  fileType    String
  isPublic    Boolean       @default(true)
  order       Int           @default(0)
  createdAt   DateTime      @default(now())
  updatedAt   DateTime      @updatedAt
  folder      DigitalFolder @relation(fields: [folderId], references: [id], onDelete: Cascade)

  @@index([folderId])
  @@map("digital_folder_documents")
}

// Items informativos de carpeta
model DigitalFolderItem {
  id          Int           @id @default(autoincrement())
  folderId    Int
  title       String
  content     String        @db.Text
  icon        String?
  isPublic    Boolean       @default(true)
  order       Int           @default(0)
  createdAt   DateTime      @default(now())
  updatedAt   DateTime      @updatedAt
  folder      DigitalFolder @relation(fields: [folderId], references: [id], onDelete: Cascade)

  @@index([folderId])
  @@map("digital_folder_items")
}

// Checklist de documentación
model DocumentChecklist {
  id          Int      @id @default(autoincrement())
  token       String   @unique @default(uuid())
  leadId      Int?
  caseId      Int?
  title       String   @default("Documentación Requerida")
  description String?  @db.Text
  isComplete  Boolean  @default(false)
  completedAt DateTime?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  items       DocumentChecklistItem[]
  lead        CrmLeads? @relation(fields: [leadId], references: [id], onDelete: Cascade)

  @@index([token])
  @@index([leadId])
  @@index([caseId])
  @@map("document_checklists")
}

// Items del checklist
model DocumentChecklistItem {
  id            Int                 @id @default(autoincrement())
  checklistId   Int
  title         String
  description   String?             @db.Text
  isRequired    Boolean             @default(true)
  status        ChecklistItemStatus @default(PENDING)
  order         Int                 @default(0)
  uploadedFile  String?
  uploadedAt    DateTime?
  reviewedAt    DateTime?
  reviewedBy    Int?
  rejectionNote String?
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt
  checklist     DocumentChecklist   @relation(fields: [checklistId], references: [id], onDelete: Cascade)

  @@index([checklistId])
  @@index([status])
  @@map("document_checklist_items")
}

// Certificados digitales
model DigitalCertificate {
  id                 Int             @id @default(autoincrement())
  token              String          @unique @default(uuid())
  leadId             Int?
  caseId             Int?
  type               CertificateType @default(INICIO_GESTION)
  certificateNumber  String          @unique
  title              String
  clientName         String
  clientDocument     String?
  issueDate          DateTime        @default(now())
  caseDescription    String?         @db.Text
  nextSteps          String?         @db.Text
  clientRights       String?         @db.Text
  contactChannels    String?         @db.Text
  lawyerName         String?
  lawyerRegistration String?
  pdfPath            String?
  issuedBy           Int?
  createdAt          DateTime        @default(now())
  updatedAt          DateTime        @updatedAt
  lead               CrmLeads?       @relation(fields: [leadId], references: [id], onDelete: Cascade)

  @@index([token])
  @@index([leadId])
  @@index([caseId])
  @@index([certificateNumber])
  @@map("digital_certificates")
}

// Mensajes de bienvenida
model WelcomeMessage {
  id              Int                @id @default(autoincrement())
  leadId          Int?
  caseId          Int?
  userId          Int
  type            WelcomeMessageType @default(BIENVENIDA_INICIAL)
  subject         String
  content         String             @db.Text
  sentAt          DateTime?
  readAt          DateTime?
  sentViaEmail    Boolean            @default(false)
  sentViaSms      Boolean            @default(false)
  sentViaWhatsapp Boolean            @default(false)
  sentViaPush     Boolean            @default(false)
  isRead          Boolean            @default(false)
  createdAt       DateTime           @default(now())
  updatedAt       DateTime           @updatedAt
  lead            CrmLeads?          @relation(fields: [leadId], references: [id], onDelete: Cascade)

  @@index([leadId])
  @@index([caseId])
  @@index([userId])
  @@index([type])
  @@map("welcome_messages")
}

// Alertas internas
model ClientAlert {
  id          Int      @id @default(autoincrement())
  leadId      Int?
  caseId      Int?
  userId      Int
  alertType   String
  title       String
  description String?  @db.Text
  isRead      Boolean  @default(false)
  readAt      DateTime?
  readBy      Int?
  priority    String   @default("normal")
  metadata    Json?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  lead        CrmLeads? @relation(fields: [leadId], references: [id], onDelete: Cascade)

  @@index([leadId])
  @@index([caseId])
  @@index([userId])
  @@index([isRead])
  @@index([alertType])
  @@map("client_alerts")
}
```

**Nuevos enums:**

```prisma
enum ServiceAcceptanceStatus {
  PENDING
  ACCEPTED
  REJECTED
  EXPIRED
}

enum ChecklistItemStatus {
  PENDING
  UPLOADED
  APPROVED
  REJECTED
}

enum CertificateType {
  INICIO_GESTION
  RECEPCION_PODER
  AVANCE_CASO
  CIERRE_CASO
}

enum WelcomeMessageType {
  BIENVENIDA_INICIAL
  CONTENCION_LESION
  SEGUIMIENTO
  RECORDATORIO
}
```

**Enum LogType actualizado:**

```prisma
enum LogType {
  CREATED
  EMAIL
  CALL
  MEETING
  NOTE
  TASK
  STATUS_CHANGE
  OTHER
  FILES
  DOCUMENT  // ✅ NUEVO - Para registrar documentos subidos
}
```

**Modelo CrmLeads actualizado con nuevas relaciones:**

```prisma
model CrmLeads {
  // ... campos existentes ...
  
  // Nuevos campos agregados
  firstName             String?
  lastName              String?
  email                 String?
  phone                 String?
  
  // Nuevas relaciones para Portal de Cliente
  documentChecklists    DocumentChecklist[]
  clientPortalAccess    ClientPortalAccess[]
  serviceAcceptances    ServiceAcceptance[]
  digitalFolders        DigitalFolder[]
  digitalCertificates   DigitalCertificate[]
  clientAlerts          ClientAlert[]
  welcomeMessages       WelcomeMessage[]
}
```

---

### 2. `src/routes/index.ts`
**Cambio:** Importación y uso de las rutas del portal de cliente.

```typescript
import clientPortalRouter from './client-portal.routes'

// Agregar las rutas
router.use('/client-portal', clientPortalRouter)
```

---

### 3. `backend/.env`
**Nueva variable agregada:**

```env
LANDING_URL="http://localhost:3001"  # En desarrollo
# LANDING_URL="https://legalistas.com.ar"  # En producción
```

---

### 4. `Legalistas_Landing_Page/.env.local`
**Archivo creado con:**

```env
NEXT_PUBLIC_API_URL="http://localhost:5000"
```

---

### 5. `frontend/.env.local`
**Archivo creado/actualizado con:**

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

## Modelos de Base de Datos

### Diagrama de Relaciones

```
                                    CrmLeads
                                       │
          ┌────────────────────────────┼────────────────────────────┐
          │                            │                            │
          │                            │                            │
          ▼                            ▼                            ▼
  ClientPortalAccess          ServiceAcceptance            DigitalFolder
                                                                   │
                                                    ┌──────────────┴──────────────┐
                                                    │                             │
                                                    ▼                             ▼
                                         DigitalFolderDocument          DigitalFolderItem
          │                            │                            │
          ▼                            ▼                            ▼
  DocumentChecklist           DigitalCertificate            WelcomeMessage
          │
          ▼
  DocumentChecklistItem
          │
          ▼
     ClientAlert
```

### Tablas Creadas

| Tabla | Descripción |
|-------|-------------|
| `client_portal_access` | Tokens de acceso al portal |
| `service_acceptances` | Formularios de aceptación de servicios |
| `digital_folders` | Carpetas digitales |
| `digital_folder_documents` | Documentos de carpetas |
| `digital_folder_items` | Items informativos de carpetas |
| `document_checklists` | Checklists de documentación |
| `document_checklist_items` | Items individuales del checklist |
| `digital_certificates` | Certificados digitales |
| `welcome_messages` | Mensajes de bienvenida |
| `client_alerts` | Alertas internas del sistema |

---

## Endpoints de la API

### Endpoints Públicos (sin autenticación)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/client-portal/public/portal/:token` | Obtener datos del portal |
| `GET` | `/api/client-portal/public/acceptance/:token` | Obtener formulario de aceptación |
| `POST` | `/api/client-portal/public/acceptance/:token/accept` | Aceptar servicios |
| `POST` | `/api/client-portal/public/acceptance/:token/reject` | Rechazar servicios |
| `GET` | `/api/client-portal/public/folder/:token` | Obtener carpeta digital |
| `GET` | `/api/client-portal/public/checklist/:token` | Obtener checklist |
| `PATCH` | `/api/client-portal/public/checklist/:token/item/:itemId` | Subir documento (multipart) |
| `GET` | `/api/client-portal/public/certificate/:token` | Obtener certificado |
| `POST` | `/api/client-portal/public/portal/:token/message` | Enviar mensaje |

### Endpoints Protegidos (requieren autenticación)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/api/client-portal/portal/access` | Crear acceso al portal |
| `POST` | `/api/client-portal/service-acceptance` | Crear formulario de aceptación |
| `POST` | `/api/client-portal/folder` | Crear carpeta digital |
| `POST` | `/api/client-portal/checklist` | Crear checklist |
| `POST` | `/api/client-portal/certificate` | Crear certificado |
| `POST` | `/api/client-portal/message` | Crear mensaje |
| `GET` | `/api/client-portal/alerts` | Obtener alertas |

---

## Páginas de Landing

| Ruta | Archivo | Descripción |
|------|---------|-------------|
| `/mi-caso/[token]` | `src/app/(main)/mi-caso/[token]/page.tsx` | Portal principal del cliente |
| `/aceptar-servicio/[token]` | `src/app/(main)/aceptar-servicio/[token]/page.tsx` | Aceptación de servicios |
| `/certificado/[token]` | `src/app/(main)/certificado/[token]/page.tsx` | Ver certificado digital |
| `/mi-documentacion/[token]` | `src/app/(main)/mi-documentacion/[token]/page.tsx` | Subir documentación |

---

## Componentes del CRM

| Componente | Archivo | Descripción |
|------------|---------|-------------|
| `ClientPortalButton` | `src/components/crm/ClientPortalButton.tsx` | Botón para abrir modal |
| `ClientPortalModal` | `src/components/crm/ClientPortalModal.tsx` | Modal de gestión del portal |

---

## Configuración

### Variables de Entorno Requeridas

**Backend (.env):**
```env
DATABASE_URL="mysql://user:password@localhost:3306/legalistas"
LANDING_URL="https://legalistas.com.ar"  # URL de la landing page
```

**Landing Page (.env.local):**
```env
NEXT_PUBLIC_API_URL="https://api.legalistas.com.ar"  # URL del backend
```

**Frontend CRM (.env.local):**
```env
NEXT_PUBLIC_API_URL="https://api.legalistas.com.ar"  # URL del backend
```

---

## Flujo de Funcionamiento

### 1. Creación de Aceptación de Servicios (desde CRM)

```
┌──────────────────────────────────────────────────────────────────┐
│ 1. Usuario CRM abre modal del portal para un lead                │
│ 2. Completa formulario (nombre, fecha accidente, tipo reclamo)   │
│ 3. Sistema crea ServiceAcceptance con token único                │
│ 4. Se genera URL: /aceptar-servicio/{token}                      │
│ 5. Se crea ClientAlert para el equipo                            │
│ 6. URL se envía al cliente (WhatsApp, email, etc.)               │
└──────────────────────────────────────────────────────────────────┘
```

### 2. Cliente Acepta Servicios

```
┌──────────────────────────────────────────────────────────────────┐
│ 1. Cliente accede a /aceptar-servicio/{token}                    │
│ 2. Ve información del caso y términos                            │
│ 3. Firma digitalmente y acepta                                   │
│ 4. Sistema automáticamente crea:                                 │
│    ├─ ClientPortalAccess (acceso al portal)                      │
│    ├─ DigitalFolder (carpeta digital + 3 items informativos)     │
│    ├─ DocumentChecklist (checklist + 6 items por defecto)        │
│    ├─ DigitalCertificate (certificado de inicio)                 │
│    ├─ WelcomeMessage (mensaje de bienvenida con enlaces)         │
│    ├─ ClientAlert (alerta urgente para el equipo)                │
│    └─ CrmLeadLog (registro en timeline)                          │
│ 5. Lead se actualiza a estado "WON"                              │
│ 6. Cliente ve página de confirmación con enlaces                 │
└──────────────────────────────────────────────────────────────────┘
```

### 3. Cliente Sube Documentación

```
┌──────────────────────────────────────────────────────────────────┐
│ 1. Cliente accede a /mi-documentacion/{token}                    │
│ 2. Ve lista de documentos requeridos con estado                  │
│ 3. Sube archivo para un item (drag & drop o click)               │
│ 4. Sistema:                                                       │
│    ├─ Guarda archivo en /upload/checklist_documents/             │
│    ├─ Actualiza item a estado "UPLOADED"                         │
│    ├─ Crea CrmLeadLog (aparece en timeline del CRM)              │
│    └─ Crea ClientAlert para notificar al equipo                  │
│ 5. Si completa todos los documentos requeridos:                  │
│    ├─ Checklist se marca como isComplete = true                  │
│    ├─ Se crea log especial "Documentación completa"              │
│    └─ Se crea alerta de prioridad alta                           │
└──────────────────────────────────────────────────────────────────┘
```

### 4. Revisión de Documentos (desde CRM)

```
┌──────────────────────────────────────────────────────────────────┐
│ 1. Usuario CRM ve alerta de documento subido                     │
│ 2. Accede al lead y ve el documento                              │
│ 3. Puede aprobar (APPROVED) o rechazar (REJECTED) con nota       │
│ 4. Cliente ve el estado actualizado en su checklist              │
│ 5. Si rechazado, cliente puede subir nuevo documento             │
└──────────────────────────────────────────────────────────────────┘
```

---

## Items por Defecto

### Checklist de Documentación (6 items)

| # | Título | Descripción | Requerido |
|---|--------|-------------|-----------|
| 1 | DNI (frente y dorso) | Documento Nacional de Identidad actualizado, ambas caras | ✅ Sí |
| 2 | Recibos de sueldo | Últimos 3 recibos de sueldo | ✅ Sí |
| 3 | Certificado médico | Certificado médico con diagnóstico y descripción de la lesión | ✅ Sí |
| 4 | Denuncia ante ART | Copia de la denuncia realizada ante la ART (si la tiene) | ❌ No |
| 5 | Estudios médicos | Radiografías, resonancias, tomografías u otros estudios | ❌ No |
| 6 | Historia clínica | Historia clínica del tratamiento recibido | ❌ No |

### Carpeta Digital (3 items informativos)

| # | Título | Contenido |
|---|--------|-----------|
| 1 | ¿Qué es una ART? | La Aseguradora de Riesgos del Trabajo (ART) es una entidad privada contratada por su empleador... |
| 2 | Sus derechos como trabajador | Tiene derecho a: atención médica inmediata, tratamientos necesarios, medicamentos... |
| 3 | Próximos pasos | Nuestro equipo analizará su caso y lo contactará para solicitar la documentación necesaria... |

---

## Notas de Desarrollo

### Consideraciones de Seguridad

- Todos los tokens son UUID v4 únicos generados por defecto en Prisma
- Las rutas públicas solo exponen datos necesarios para el cliente
- Los archivos se guardan en carpeta `/upload/` que no es pública por defecto
- Se registra IP y user-agent en aceptaciones para auditoría
- Las rutas protegidas requieren autenticación JWT

### Límites de Archivos

- Tamaño máximo: 10MB por archivo
- Tipos permitidos: JPG, JPEG, PNG, GIF, PDF, DOC, DOCX, XLS, XLSX

### Mejoras Futuras Sugeridas

1. Integración con servicios de email (SendGrid, AWS SES)
2. Notificaciones push (Firebase Cloud Messaging)
3. Firma digital con validación legal (DocuSign, SignaturIT)
4. Generación de PDF para certificados (PDFKit, Puppeteer)
5. Integración con WhatsApp Business API
6. Dashboard de métricas del portal
7. Expiración automática de accesos inactivos
8. Compresión de imágenes subidas
9. OCR para validar documentos (DNI, recibos)

---

## Comandos Útiles

```bash
# Sincronizar base de datos con schema
cd backend
npx prisma db push

# Generar cliente Prisma después de cambios
npx prisma generate

# Ver estado de migraciones
npx prisma migrate status

# Iniciar backend en desarrollo
npx ts-node src/index.ts

# Iniciar landing page
cd Legalistas_Landing_Page
npm run dev

# Iniciar frontend CRM
cd frontend
npm run dev
```

---

## Resumen de Archivos

### Archivos Creados (9)

| # | Archivo | Ubicación |
|---|---------|-----------|
| 1 | `client-portal.controller.ts` | `backend/src/controllers/` |
| 2 | `client-portal.routes.ts` | `backend/src/routes/` |
| 3 | `multerChecklistConfig.ts` | `backend/src/config/` |
| 4 | `page.tsx` (mi-caso) | `Legalistas_Landing_Page/src/app/(main)/mi-caso/[token]/` |
| 5 | `page.tsx` (aceptar-servicio) | `Legalistas_Landing_Page/src/app/(main)/aceptar-servicio/[token]/` |
| 6 | `page.tsx` (certificado) | `Legalistas_Landing_Page/src/app/(main)/certificado/[token]/` |
| 7 | `page.tsx` (mi-documentacion) | `Legalistas_Landing_Page/src/app/(main)/mi-documentacion/[token]/` |
| 8 | `ClientPortalButton.tsx` | `frontend/src/components/crm/` |
| 9 | `ClientPortalModal.tsx` | `frontend/src/components/crm/` |

### Archivos Modificados (5)

| # | Archivo | Cambios |
|---|---------|---------|
| 1 | `schema.prisma` | +10 modelos, +4 enums, relaciones en CrmLeads |
| 2 | `routes/index.ts` | Importación de client-portal.routes |
| 3 | `backend/.env` | +LANDING_URL |
| 4 | `Legalistas_Landing_Page/.env.local` | +NEXT_PUBLIC_API_URL |
| 5 | `frontend/.env.local` | Variables para desarrollo local |

---

*Documentación generada el 3 de febrero de 2026*  
*Versión: 1.0.0*  
*Autor: GitHub Copilot*

