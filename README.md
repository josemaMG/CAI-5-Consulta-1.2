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
    <a href="#1️⃣-despliegue-iac-api">Despliegue IaC</a> •
    <a href="#2️⃣-filtrado-url-zia">Filtrado URL</a> •
    <a href="#3️⃣-inspección-tlssaas-y-control-de-aplicaciones">Inspección TLS</a> •
    <a href="#4️⃣-prevención-dlp-y-pci-dss">Prevention DLP</a> •
    <a href="#5️⃣-trazabilidad-y-alertas-nis2">Alertas NIS2</a> •
    <a href="#6️⃣-operatividad-sre-y-mantenimiento">SRE & Mantenimiento</a>
  </p>
</div>

---

## 🏛 Arquitectura de la Solución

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
<summary><h2>🛠 Automatización y Políticas de Seguridad</h2></summary>

### 1️⃣ Despliegue IaC (API)

Terraform orquestará las políticas centralizadamente a través de la API de Zscaler, evitando configurar individualmente los 386 edges. La autenticación se inyecta de forma segura mediante variables de entorno en el pipeline CI/CD.

```terraform
terraform {
  required_providers {
    zia = {
      source  = "zscaler/zia"
      version = "~> 2.0"
    }
  }
}

# La API KEY y credenciales se leen desde el entorno (ZIA_API_KEY, etc.)
provider "zia" {} 
```

### 2️⃣ Filtrado URL (ZIA)

Segmentaremos la navegación creando reglas específicas. Por ejemplo, para los **Mostradores**, bloqueamos las categorías de alto riesgo exigidas:

```terraform
resource "zia_url_filtering_rules" "bloqueo_mostradores" {
  name           = "Bloqueo Alto Riesgo - Mostradores"
  action         = "BLOCK"
  state          = "ENABLED"
  protocols      = ["ANY_RULE"]
  url_categories = ["NEWLY_REGISTERED_DOMAINS", "PHISHING", "BOTNET"]
  # Se aplicaría al "Location" o grupo correspondiente a los mostradores
}
```

> [!NOTE]
> Para los **aeropuertos**, se haría una regla similar bloqueando `STREAMING_MEDIA` y `SOCIAL_MEDIA`, vinculándola a una página de bloqueo corporativa.

### 3️⃣ Inspección TLS/SaaS y Control de Aplicaciones

Para identificar **Shadow IT** y malware en el tráfico cifrado de gestión, se habilita la inspección SSL y se aplican reglas de Cloud App Control que detectan y bloquean usos no autorizados de SaaS.

```terraform
resource "zia_cloud_app_control_rule" "bloqueo_shadow_it" {
  name  = "Auditoria y Bloqueo SaaS No Autorizado"
  state = "ENABLED"
  type  = "CLOUD_APP_CONTROL"
  # Se interviene el tráfico SSL para identificar aplicaciones SaaS de riesgo
}
```

### 4️⃣ Prevención DLP y PCI-DSS

Creamos un diccionario para identificar la PII (pasaportes/tarjetas) y una regla web que bloquee su exfiltración hacia nubes personales si supera las 5 coincidencias.

```terraform
# 1. Diccionario DLP para detectar Tarjetas/Pasaportes
resource "zia_dlp_dictionaries" "pci_dss_pii" {
  name            = "Proteccion PII y PCI-DSS"
  dictionary_type = "PATTERNS_AND_PHRASES"
  # Se configuran internamente los patrones Regex para pasaportes
}

# 2. Regla DLP para bloquear subidas a nubes personales
resource "zia_dlp_web_rules" "bloquear_nube_personal" {
  name               = "Bloqueo Subida a Dropbox/WeTransfer"
  action             = "BLOCK"
  dlp_engines        = [zia_dlp_dictionaries.pci_dss_pii.id]
  cloud_applications = ["DROPBOX", "WETRANSFER"]
  # Si el match_count es > 5, la regla bloquea la carga HTTP/HTTPS
}
```

</details>

<details open>
<summary><h2>📊 Monitorización SRE y Cumplimiento Normativo</h2></summary>

### 5️⃣ Trazabilidad y Alertas (NIS2)

Para cumplir con la directiva **NIS2** (reporte < 24h), auditamos "quién cambia qué" y automatizamos la respuesta a incidentes configurando una suscripción de Webhook que dispare las alertas de DLP directamente al SIEM/SOAR de la aerolínea.

```terraform
resource "zia_webhook_subscription" "soc_alerting" {
  name     = "Integracion SIEM - Incidentes NIS2"
  url      = "https://siem.aerolinea.com/api/webhook"
  status   = "ENABLED"
  # Zscaler enviará un payload JSON automático al SIEM cada vez que salte el DLP
}
```

### 6️⃣ Operatividad SRE y Mantenimiento

Para cumplir las normativas (**NIS2**, **PCI-DSS**, **EASA Part-IS**) sin impactar el negocio, actuaremos como SRE de Redes. 

Dado que Terraform orquesta la nube, el equipo operativo local optimizará el balance seguridad/eficiencia usando `bcc-tools` (**eBPF**) para obtener observabilidad directa en el kernel de los sistemas de rampa y mostradores, evitando cuellos de botella en la inspección de paquetes.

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