<img width="825" height="490" alt="image" src="https://github.com/user-attachments/assets/556bc7a4-15be-4165-8e90-39997e2cbaae" />
# T1110-003-Lab 
# 🧪 CyberDefenders Lab: Investigación de Password Spraying

## 📌 Escenario

En este laboratorio se analizan logs de autenticación de Windows para investigar un ataque de fuerza bruta del tipo **password spraying**. El objetivo es identificar el comportamiento del atacante, las cuentas comprometidas y las debilidades de seguridad a partir de los registros del sistema.

---

## 🎯 Objetivos

* Identificar intentos de inicio de sesión fallidos y exitosos
* Determinar el método y protocolo del ataque
* Extraer indicadores clave de los logs de Windows
* Analizar el comportamiento del atacante tras el acceso

---

## 🛠 Herramientas utilizadas

* Visor de eventos de Windows
* Técnicas de análisis de logs
* Framework MITRE ATT&CK

---

## 🔍 Análisis

### 🔹 Último usuario autenticado

El último inicio de sesión exitoso registrado corresponde a:

➡️ **administrator**

---

### 🔹 Tipo de logon en los intentos fallidos

Los intentos fallidos presentan:

➡️ **Logon Type 3**

Esto indica:

* Autenticación de red
* Típico en ataques remotos

---

### 🔹 Protocolo utilizado en el ataque

El atacante intentó autenticarse mediante:

➡️ **RDP (Remote Desktop Protocol)**

Esto sugiere:

* Intento de acceso remoto
* Posible puerta de entrada o movimiento lateral

---

### 🔹 Cuentas comprometidas

El atacante logró acceder a:

➡️ **6 cuentas de usuario**

Esto indica:

* Contraseñas débiles o reutilizadas
* Éxito del ataque de spraying

---

### 🔹 Evento 4625 – Sub Status

Según Microsoft, el código Sub Status indica:

➡️ **Inicio de sesión con contraseña incorrecta o mal escrita**

Esto es coherente con:

* Ataques de fuerza bruta o password spraying

---

### 🔹 Duración del ataque

El ataque de fuerza bruta tuvo una duración de:

➡️ **05:48 (MM:SS)**

Esto indica:

* Ataque automatizado
* Ejecución rápida

---

### 🔹 Tiempo hasta nuevo acceso

El atacante volvió a iniciar sesión tras:

➡️ **11 minutos**

Esto sugiere:

* Actividad manual posterior
* Validación de accesos obtenidos

---

### 🔹 Política de bloqueo de cuentas

El sistema utiliza la política:

➡️ **Account Lockout**

Esta política:

* Bloquea cuentas tras múltiples intentos fallidos
* Mitiga ataques de fuerza bruta

---

## 🚨 Hallazgos

### Indicadores de Compromiso (IOCs)

* Eventos **4625** (fallos de autenticación)
* Eventos **4624** (accesos exitosos)
* Logon Type **3 (red)**
* Uso de **RDP** para autenticación

---

## 🧠 Mapeo MITRE ATT&CK

* **T1110.003 – Password Spraying**
* **T1078 – Valid Accounts**
* **T1021.001 – Servicios Remotos (RDP)**

---

## 📊 Conclusión

El análisis revela un ataque de tipo password spraying, donde el atacante utilizó una misma contraseña (o un pequeño conjunto) contra múltiples cuentas a través de RDP. A pesar de existir una política de bloqueo de cuentas, el atacante logró evitarla distribuyendo los intentos entre varios usuarios, consiguiendo comprometer 6 cuentas.

🔐 Recomendaciones

- Implementar contraseñas robustas y únicas

- Activar autenticación multifactor (MFA)

- Restringir el acceso RDP

- Monitorizar eventos 4625 y 4624

- Detectar patrones de intentos distribuidos

💡 Detección

Picos de fallos de login en múltiples usuarios

Múltiples accesos desde una misma IP

Secuencia: fallos → acceso exitoso

Actividad RDP sospechosa
