## 1 Introducción

---
**1.1 Propósito**

El sistema **CenVote** es una plataforma de votación electrónica diseñada para garantizar procesos electorales seguros, transparentes y descentralizados utilizando la tecnología blockchain. Su principal objetivo es permitir que los usuarios emitan sus votos de manera confiable, almacenándolos como transacciones inmutables en una blockchain para garantizar la integridad y trazabilidad de los resultados. 

Entre sus características principales, **CenVote** asegura la privacidad de los votantes. Además, emplea contratos inteligentes para automatizar el conteo de votos y la auditoría de los resultados, reduciendo riesgos de manipulación. El sistema es accesible desde cualquier ubicación, siendo accesible y adaptable a diversas escalas, desde elecciones internas en empresas o universidades hasta comicios nacionales.


**1.2 Alcance**

Este documento cubre los elementos clave del sistema, incluyendo diagramas de clases, secuencia, componentes y una interfaz pública centrada en la interacción con blockchain y wallets.

El sistema **CenVote** tiene como alcance ofrecer una solución para la gestión de procesos de votación, permitiendo el registro de votantes mediante autenticación segura, la emisión de votos desde cualquier dispositivo conectado a internet y el almacenamiento descentralizado de los mismos en una blockchain para garantizar su seguridad. Además, automatiza el conteo y auditoría de los votos mediante contratos inteligentes, minimizando errores humanos. Es adaptable a distintos niveles de participación, desde consultas locales o institucionales hasta elecciones nacionales de gran escala. También permite generar resultados verificables en tiempo real, respetando la privacidad de los votantes y cumpliendo con las regulaciones locales, mientras proporciona herramientas para la visualización y análisis de resultados en formatos comprensibles para autoridades electorales y usuarios finales.

**1.3 Audencia**

**Organismos electorales y gubernamentales**: Encargados de gestionar y supervisar procesos de votación nacionales, regionales o locales, interesados en soluciones modernas y seguras para elecciones.

**Empresas privadas y organizaciones**: Para la gestión de votaciones internas, como elecciones de juntas directivas, consultas laborales o toma de decisiones estratégicas.

**Ciudadanos y votantes**: Usuarios finales que interactúan directamente con la plataforma para emitir sus votos, beneficiándose de su accesibilidad y seguridad.

**Universidades y entidades educativas**: Que requieran sistemas para elecciones estudiantiles o votaciones académicas.

**Desarrolladores y arquitectos de blockchain**: Interesados en colaborar en la implementación y personalización del sistema o aprender de su diseño.

**Equipos de ciberseguridad**: Responsables de verificar la integridad del sistema, revisando contratos inteligentes y mecanismos de protección de datos.

## 2 Vista General del Sistema

**2.1 Descripción General**

El sistema CenVote utiliza una arquitectura descentralizada basada en tecnología blockchain pública, como [nombre de la blockchain, e.g., Ethereum, ICP, Solana], para garantizar la seguridad, transparencia e inmutabilidad de los votos emitidos. Los usuarios interactúan con el sistema a través de wallets digitales compatibles, lo que permite realizar transacciones seguras y garantizar la autenticación bajo estándares Web 3.0.

Los módulos principales del sistema incluyen:

Autenticación Web 3.0: Proporciona una conexión segura mediante wallets de usuario, garantizando la identidad y autorización de los votantes.
Gestión de Transacciones: Maneja el envío, recepción y validación de votos como transacciones en la blockchain, asegurando su correcta ejecución.
Interacción con Contratos Inteligentes: Permite la ejecución de lógica empresarial predefinida en la blockchain, como el registro de votos, el conteo automatizado y la verificación de resultados.

**2.2 Objetivos del Diseño**

- Transparencia y trazabilidad.
- Seguridad mediante contratos inteligentes auditados.
- Escalabilidad para manejar múltiples transacciones concurrentes.

## 3. Diagrama de clases

![{7E1E2A92-3812-4351-8712-895786195014}](https://github.com/user-attachments/assets/9ffe936a-4bd9-42f4-8616-2d9c379d6481)

## 4. Diagrama de Secuencia

CU01 - Alta de un Usuario

![{36B9C2EC-E2F3-4816-9FA5-32548FC04CCA}](https://github.com/user-attachments/assets/af5ff2a2-450a-4f85-b2b2-c009115baf07)
---
CU02 - Registro de Votante

![{36BDDA8C-D838-4744-9634-5908D797BDE6}](https://github.com/user-attachments/assets/681f8949-a518-494a-a655-0c7f1c70942e)
---
CU03 - Alta del Administrador

![{1B572764-ACBE-42FD-B238-25A67B37B3D2}](https://github.com/user-attachments/assets/2ae6c369-698f-4d92-b3bd-032fc8760fe9)
--

## 5. Diagrama de Componentes

![{396D1641-7883-4966-9E5E-35F0BBB2C1B2}](https://github.com/user-attachments/assets/11c8b6c8-692a-48a9-b557-12350fa8dda0)

## 6. Consideraciones Técnicas

**6.1 Tecnologías**

**Blockchain**  
- Blockchain pública: [e.g., Ethereum, ICP, Solana].  
- Proporciona la base descentralizada para el registro inmutable de votos y la ejecución de contratos inteligentes.  

**Lenguaje de Programación**  
- **C#**: Utilizado como lenguaje principal para el backend del sistema, proporcionando escalabilidad y capacidad para integrarse con APIs y bibliotecas blockchain.  

**Interacción con Blockchain**  
- Bibliotecas y herramientas como **Web3**: Para interactuar con redes blockchain desde C#, gestionar transacciones, y conectar contratos inteligentes.  
- Soporte para la ejecución y comunicación con contratos inteligentes desarrollados en **Solidity**.  


**6.2 Restricciones**

- Latencia de la red blockchain.
- Costos por transacción (gas fees).
- Auditorías de contratos inteligentes para mitigar vulnerabilidades.

