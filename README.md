<div align="center">
  
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0051C3&height=220&section=header&text=🌐%20Estrategia%20SSE&fontSize=50&fontAlignY=35&desc=Policy%20as%20Code%20con%20Zscaler&descAlignY=55&descAlign=50" alt="Banner" width="100%" />

  <br/>

  <p>
    <a href="https://www.zscaler.com/"><img src="https://img.shields.io/badge/Zscaler-0051C3?style=for-the-badge&logo=zscaler&logoColor=white" alt="Zscaler" /></a>
    <a href="https://www.terraform.io/"><img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" /></a>
    <img src="https://img.shields.io/badge/Security-NIS2_&_PCI--DSS-00b8d9?style=for-the-badge&logo=security&logoColor=white" alt="Security Norms" />
  </p>

  <p><strong>Avalamos Zscaler por sus >150 PoPs, garantizando baja latencia global sin vendor lock-in. Operaremos nativamente en la nube y todo se desplegará como código.</strong></p>
  
  <p>
    <a href="#arquitectura">🏛 Arquitectura de la Solución</a> •
    <a href="#automatizacion">🛠 Automatización y Políticas de Seguridad</a> •
    <a href="#monitorizacion">📊 Monitorización SRE y Cumplimiento Normativo</a>
  </p>
</div>

---

<h2 id="arquitectura">🏛 Arquitectura de la Solución</h2>

El siguiente diagrama detalla la orquestación e infraestructura como código empleada con Terraform para Zscaler, gestionando de forma unificada y segura todos los bordes normativos.

```mermaid
flowchart LR
    %% -- Definición de Estilos Modernos --
    classDef gitlab fill:#fca326,stroke:#e24329,stroke-width:2px,color:#fff;
    classDef terraform fill:#7B42BC,stroke:#5c328e,stroke-width:2px,color:#fff;
    classDef zscaler fill:#0051c3,stroke:#003b8e,stroke-width:2px,color:#fff;
    classDef zpop fill:#e0ebfa,stroke:#0051c3,stroke-width:2px,color:#0051c3;
    classDef branch fill:#005697,stroke:#003c6b,stroke-width:2px,color:#fff;
    classDef devices fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:#01579b,stroke-dasharray: 5 5;
    classDef cloud fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#e65100;
    classDef siem fill:#333333,stroke:#111,stroke-width:2px,color:#fff;

    %% -- Bloque IaC: Gestión y Despliegue --
    subgraph Admin ["🛠️ Gestión y Despliegue (Policy as Code)"]
        direction LR
        GitLab("🦊 GitLab CI/CD"):::gitlab
        TF{"🟪 Terraform"}:::terraform
        ZAPI("⚙️ Zscaler Central API"):::zscaler
        
        GitLab == "Pipeline" ==> TF
        TF == "Autenticacion y DSL" ==> ZAPI
    end

    %% -- Orígenes de Tráfico --
    subgraph Origenes ["🏢 Redes y Entornos Aéreos"]
        direction TB
        Mostradores("🎟️ Mostradores (Check-in)"):::devices
        Mecanicos("📱 Personal Rampa (Tablets)"):::devices
        Sedes("🛡️ Sucursales (FortiGate)"):::branch
        
        Mostradores -.-> Sedes
        Mecanicos -. "Wi-Fi / 5G" .-> Sedes
    end

    %% -- Nube de Seguridad (SSE) --
    subgraph ZscalerCloud ["☁️ Zscaler Global Cloud (>150 PoPs)"]
        direction TB
        PoP(("🌍 Points of Presence (PoPs)")):::zpop
        ZAPI -. "Distribuye Políticas Globales" .-> PoP

        subgraph PoP_Servicios ["Servicios Activos SSE"]
            direction TB
            ZIA["🛡️ Zscaler Internet Access (ZIA)<br>Filtrado, DLP, IPS"]:::zscaler
            ZPA["🔐 Zscaler Private Access (ZPA)<br>Microtúneles (ZTNA)"]:::zscaler
        end
        PoP --> ZIA
        PoP --> ZPA
    end

    %% -- Destinos --
    subgraph Destinos ["☁️ Destinos Finales"]
        direction TB
        Internet("🌐 Internet Público"):::cloud
        SaaS("☁️ SaaS (O365, Dropbox)"):::cloud
        PrivateCloud[("🏢 Data Center (Reservas DCS)")]:::cloud
    end

    %% -- Configuración SIEM --
    SIEM("🚨 SIEM / SOAR<br>(Gestión Incidentes)"):::siem

    %% -- Enrutamiento de Tráfico --
    Sedes == "Tunel IPSec/GRE Centralizado" ==> PoP
    
    ZIA == "Reglas URL y Control Web" ==> Internet
    ZIA == "Auditoria In-Line (DLP)" ==> SaaS
    ZPA == "Broker de Acceso Restringido" ==> PrivateCloud

    %% -- Alertas SOC --
    ZAPI -. "Webhooks (Trazabilidad NIS2 < 24h)" .-> SIEM
```

---

<details open>
<summary><h2 id="automatizacion">🛠 Automatización y Políticas de Seguridad</h2></summary>

### 1️⃣ Despliegue IaC (API)

Antes de crear políticas, debemos inicializar el proveedor. En un entorno profesional, nunca escribimos las contraseñas en el código, sino que las pasamos dinámicamente desde el pipeline (GitLab CI/CD) usando variables.

```terraform
terraform {
  required_providers {
    # Usamos el provider oficial de Zscaler Internet Access (ZIA)
    zia = {
      source  = "zscaler/zia"
      version = "~> 2.7" # Versión recomendada para estabilidad
    }
  }
}

# Definimos las variables que Terraform esperará recibir de GitLab
variable "zia_api_key" { type = string, sensitive = true }
variable "zia_username" { type = string, sensitive = true }
variable "zia_password" { type = string, sensitive = true }
variable "zia_cloud" { default = "zscaler.net" }

# Autenticación contra el portal central de Zscaler
provider "zia" {
  api_key  = var.zia_api_key
  username = var.zia_username
  password = var.zia_password
  zscaler_cloud = var.zia_cloud
}
```

### 2️⃣ Políticas de Filtrado URL (ZIA)

Aquí configuramos los tres escenarios exigidos por la aerolínea: Bloqueo de Alto Riesgo, Zero Trust para mecánicos y Bloqueo de Ocio.

```terraform
# A) BLOQUEO ALTO RIESGO (Mostradores)
resource "zia_url_filtering_rules" "bloqueo_mostradores" {
  name           = "SEC-URL-Mostradores-BloqueoRiesgo"
  description    = "Bloqueo estricto de Phishing, Dominios Recientes y C&C"
  state          = "ENABLED"
  action         = "BLOCK"
  order          = 1 # Prioridad alta
  protocols      = ["ANY_RULE"]
  
  # Categorías nativas de Zscaler a bloquear
  url_categories = ["NEWLY_REGISTERED_DOMAINS", "PHISHING", "BOTNET"]
  
  # Faltaría el ID del grupo o departamento "Mostradores"
  # departments { id = [data.zia_department_management.mostradores.id] }
}

# B) ZERO TRUST / LISTA BLANCA (Mecánicos y Rampa)
# 1º Creamos la categoría personalizada (Whitelist)
resource "zia_url_categories" "manuales_aviacion" {
  configured_name = "Manuales-Boeing-Airbus"
  urls            = ["*.boeing.com", "*.airbus.com", "mantenimiento.aerolinea.internal"]
  type            = "URL_CATEGORY"
}

# 2º Regla que PERMITE solo la categoría anterior
resource "zia_url_filtering_rules" "allow_manuales_rampa" {
  name           = "SEC-URL-Rampa-PermitirManuales"
  state          = "ENABLED"
  action         = "ALLOW"
  order          = 2
  url_categories = [zia_url_categories.manuales_aviacion.id]
}

# 3º Regla Catch-All que BLOQUEA el resto de Internet a este grupo
resource "zia_url_filtering_rules" "block_all_rampa" {
  name           = "SEC-URL-Rampa-BloquearResto"
  state          = "ENABLED"
  action         = "BLOCK"
  order          = 3 # Actúa si no hizo match la regla 2
  protocols      = ["ANY_RULE"]
  url_categories = ["ANY"]
}

# C) BLOQUEO DE OCIO CON PÁGINA CAUTIVA (Redes Aeropuertos)
resource "zia_url_filtering_rules" "bloqueo_ocio" {
  name           = "SEC-URL-Ocio-Aeropuertos"
  state          = "ENABLED"
  action         = "BLOCK"
  order          = 4
  
  url_categories = ["STREAMING_MEDIA", "ENTERTAINMENT", "SOCIAL_MEDIA"]
  
  # Al bloquear, Zscaler mostrará automáticamente su página de notificación
  # Esta página se customiza en la consola de Zscaler con el mensaje corporativo
}
```

### 3️⃣ Inspección TLS/HTTPS en Entornos SaaS

Para que Zscaler pueda "leer" el tráfico cifrado y aplicar el DLP o detectar Shadow IT, debemos obligar a que se descifre el tráfico de los empleados de gestión mediante una regla de Inspección SSL.

```terraform
resource "zia_ssl_inspection_rules" "inspeccion_empleados_gestion" {
  name        = "SEC-SSL-Inspeccion-Gestion"
  description = "Descifrar trafico SaaS para empleados de gestion"
  state       = "ENABLED"
  action      = "DECRYPT" # Fuerza el Man-in-the-Middle seguro
  
  # Se aplica a tráfico web y SaaS
  ssl_traffic = ["HTTPS", "FTPS", "SMTPS"]
  
  # Aquí se omiten categorías legales que no se deben descifrar 
  # (Banca, Salud) para cumplir con el RGPD y políticas de privacidad.
  url_categories_bypass = ["FINANCE", "HEALTHCARE"]
}
```

### 4️⃣ Prevención de Pérdida de Datos (DLP) y PCI-DSS

Este es el código más crítico. Vamos a definir qué consideramos información confidencial (Diccionario DLP), agruparlo (Engine) y crear la regla de bloqueo.

```terraform
# 1º Creamos un diccionario para buscar la Etiqueta "CONFIDENTIAL" y PII
resource "zia_dlp_dictionaries" "pii_pci_dss" {
  name            = "DLP-Dict-DatosPasajeros"
  dictionary_type = "PATTERNS_AND_PHRASES"
  description     = "Diccionario para buscar tarjetas de crédito y etiqueta CONFIDENTIAL"

  # Definimos qué estamos buscando en el tráfico
  phrases {
    action = "PATTERN_MATCH_ALL"
    phrase = "CONFIDENTIAL"
  }
  
  # Expresión regular simulada para pasaportes o tarjetas
  patterns {
    action  = "PATTERN_MATCH_ALL"
    pattern = "^4[0-9]{12}(?:[0-9]{3})?$" # Ejemplo Regex de Visa (PCI-DSS)
  }
}

# 2º Creamos el Motor DLP (Agrupa diccionarios y define lógicas)
resource "zia_dlp_engines" "motor_pci_dss" {
  name             = "DLP-Motor-PCIDSS"
  engine_expression = "(${zia_dlp_dictionaries.pii_pci_dss.id})"
}

# 3º Creamos la Regla Web DLP para bloquear la subida a nubes personales
resource "zia_dlp_web_rules" "bloqueo_nubes_personales" {
  name               = "SEC-DLP-Bloqueo-WeTransfer"
  description        = "Bloquea exfiltración de PII a nubes de almacenamiento"
  action             = "BLOCK"
  state              = "ENABLED"
  order              = 1
  
  # Asociamos el motor DLP creado arriba
  dlp_engines        = [zia_dlp_engines.motor_pci_dss.id]
  
  # La regla exige que haya más de 5 coincidencias (ej: 5 tarjetas o pasaportes)
  match_only         = false
  min_match_count    = 6 

  # Aplicamos esto SOLO cuando el destino es almacenamiento en la nube
  cloud_applications = ["DROPBOX", "WETRANSFER", "GOOGLE_DRIVE"]
}
```

</details>

<details open>
<summary><h2 id="monitorizacion">📊 Monitorización SRE y Cumplimiento Normativo</h2></summary>

### 5️⃣ Trazabilidad, Alertas y Cumplimiento NIS2

Para cumplir con la directiva europea NIS2, la aerolínea necesita tener trazabilidad en tiempo real de estas alertas. Usamos un Webhook para inyectar estos logs directamente en el SIEM corporativo.

```terraform
resource "zia_webhook_subscription" "alerta_siem_nis2" {
  name     = "Integracion-SIEM-SOC-NIS2"
  status   = "ENABLED"
  
  # Endpoint de la aerolínea que recibe las alertas
  url      = "https://siem-soc.aerolinea.com/api/v1/zscaler-webhook"
  
  # En producción, se utiliza un token Bearer para asegurar el webhook
  headers {
    key   = "Authorization"
    value = "Bearer ${var.webhook_secret_token}"
  }

  # Indicamos qué información queremos enviar al SIEM
  # En este caso, incidentes del DLP y auditoría de cambios de administrador
  subscription_types = ["DLP_VIOLATION", "AUDIT_LOG"]
  
  # Plantilla JSON para formatear el reporte que llegará al SIEM
  payload_template = <<EOF
  {
    "timestamp": "${TIME}",
    "incident_type": "${TYPE}",
    "user": "${USER}",
    "action_taken": "${ACTION}",
    "severity": "CRITICAL"
  }
  EOF
}
```

### 6️⃣ Aspectos Operativos: SRE de Redes

Aunque Terraform se encarga del despliegue en la nube, el rol del SRE de Redes debe asegurar que estas políticas (especialmente la de Inspección SSL, que consume muchos recursos) no disparen la latencia.
En el informe técnico, acompañaríamos este código indicando que, a nivel de endpoint, se utilizarán scripts de `bcc-tools` (basados en eBPF) para monitorizar el overhead de cifrado/descifrado en el kernel, garantizando que el KPI de eficacia DLP no penalice la velocidad de las operativas aéreas.

> [!TIP]
> El éxito de estas políticas automatizadas se demostrará en el cuadro de mandos ejecutivo mediante el siguiente KPI:

$$ KPI = \left( \frac{\text{Cargas PII Bloqueadas}}{\text{Intentos Totales de Exfiltración}} \right) \times 100 $$

</details>

<br/>

---

<div align="center">
  <img src="https://simpleicons.org/icons/github.svg" width="20" height="20" alt="GitHub" />
  <br/>
  <sub>Estrategia, Configuración y Código diseñados para <b>Seguridad Operacional Aérea • CAI-5</b> ✈️🛡️</sub>
</div>