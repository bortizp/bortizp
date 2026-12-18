<!--
  ===================== GUÍA RÁPIDA PARA PERSONALIZAR =====================
  Paleta actual:  verde neón = 00ff9c  ·  verde oscuro = 0b3d2c  ·  fondo = 0d1117
  - Para cambiar colores: busca esos códigos en este archivo y reemplázalos.
  - Banner (capsule-render): cambia "type=waving" por rect, venom, shark, slice o egg.
  - Texto animado: edita las frases después de "lines=" (separadas por ";", espacios = "+").
  - Íconos del stack: agrega o quita ids en "skillicons.dev/icons?i=..."
  Este bloque es un comentario: NO se ve en tu perfil.
  =========================================================================
-->

<!-- BANNER -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0d1117,60:0b3d2c,100:00ff9c&section=header&text=Basti%C3%A1n%20Ortiz&fontColor=e6edf3&fontSize=48&fontAlignY=36&desc=Ciberseguridad%20%C2%B7%20Blue%20Team&descSize=18&descAlignY=56&animation=fadeIn" alt="Bastián Ortiz" />
</p>

<!-- TEXTO ANIMADO -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=00FF9C&center=true&vCenter=true&width=620&lines=Blue+Team+%C2%B7+An%C3%A1lisis+de+malware;Reglas+YARA+%C2%B7+Sysmon+%C2%B7+MITRE+ATT%26CK;Buscando+pr%C3%A1ctica+profesional+2027" alt="Blue Team · Análisis de malware · Buscando práctica 2027" />
</p>

<!-- CONTACTO -->
<p align="center">
  <a href="https://www.linkedin.com/in/bastian-ortiz-pizarro"><img src="https://img.shields.io/badge/LinkedIn-bastian--ortiz--pizarro-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:bortizp@utem.cl"><img src="https://img.shields.io/badge/Correo-bortizp%40utem.cl-00ff9c?style=for-the-badge&labelColor=0d1117" alt="Correo" /></a>
</p>

---

## `> whoami`

```console
bastian@utem:~$ whoami
Bastián Ortiz · Estudiante de Ingeniería en Informática @ UTEM (egreso 2027)

bastian@utem:~$ cat enfoque.txt
Ciberseguridad defensiva: análisis de malware, reglas de detección y MITRE ATT&CK

bastian@utem:~$ cat origen.txt
Crecí descargando juegos y archivos sin saber si venían infectados.
Hoy estudio justamente eso: cómo entra el malware, qué hace y cómo detectarlo.

bastian@utem:~$ cat buscando.txt
Práctica profesional en ciberseguridad (SOC · análisis de malware · detección)
Desde el primer semestre de 2027 · Santiago, Chile
```

---

## `> ls ./proyectos`

| Proyecto | Qué hice | Herramientas | Evidencia |
|---|---|---|---|
| 🧪 **Trabajo de Título:** ransomware reescrito con IA vs. detección | En un laboratorio aislado generé 14 variantes de Hidden Tear con la API de Claude y medí tres capas de detección. Una regla YARA basada en nombres de variables fue evadida por las 14; las reglas basadas en llamadas a la API y la telemetría de Sysmon las detectaron todas. | Python · YARA · Sysmon · MITRE ATT&CK | En curso (Trabajo de Título II) |
| 🦠 **Análisis estático de WannaCry** | Detectamos packing (sección .rsrc con entropía 8.0) y un timestamp falsificado, extrajimos IOCs de 45.038 strings, escribimos una regla YARA y mapeamos 9 técnicas a MITRE ATT&CK. | Kali Linux · DIE · PE-bear · YARA · VirusTotal | [Presentación en LinkedIn](https://www.linkedin.com/in/bastian-ortiz-pizarro) |
| 🛡️ **Plataforma de evaluación de vulnerabilidades con IA** (proyecto con empresa) | Líder del proyecto y desarrollador en un equipo de 3: planificación, revisión de pull requests, backend, frontend y despliegue. | Python · FastAPI · React · TypeScript · Docker | Código privado |
| 🚨 **Sistema de Alertas en Tiempo Real** | Desarrollador en un equipo de 4: app móvil, panel web, API REST y geolocalización para el personal de seguridad. | Flutter · PHP · MySQL · Google Maps API | [Repositorio](https://github.com/bortizp/sistema_alertas) |

---

## `> cat stack.txt`

**Ciberseguridad**

<p>
  <img src="https://img.shields.io/badge/YARA-reglas%20de%20detecci%C3%B3n-00ff9c?style=for-the-badge&labelColor=0d1117" alt="YARA" />
  <img src="https://img.shields.io/badge/Sysmon-telemetr%C3%ADa-00ff9c?style=for-the-badge&labelColor=0d1117" alt="Sysmon" />
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-mapeo%20de%20t%C3%A9cnicas-00ff9c?style=for-the-badge&labelColor=0d1117" alt="MITRE ATT&CK" />
  <img src="https://img.shields.io/badge/VirusTotal-triage-00ff9c?style=for-the-badge&labelColor=0d1117&logo=virustotal&logoColor=00ff9c" alt="VirusTotal" />
  <img src="https://img.shields.io/badge/Nmap-escaneo-00ff9c?style=for-the-badge&labelColor=0d1117" alt="Nmap" />
  <img src="https://img.shields.io/badge/DIE%20%C2%B7%20PE--bear-an%C3%A1lisis%20PE-00ff9c?style=for-the-badge&labelColor=0d1117" alt="DIE y PE-bear" />
</p>

**Lenguajes, herramientas y desarrollo**

<p>
  <img src="https://skillicons.dev/icons?i=py,bash,git,github,linux,kali,docker,fastapi,react,ts,flutter,dart,php,mysql&perline=14&theme=dark" alt="Stack" />
</p>

---

## `> cat formacion.txt`

- 🎓 Ingeniería en Informática · Universidad Tecnológica Metropolitana (2023 – 2027)
- 🔐 Introduction to Cybersecurity · Cisco Networking Academy
- 🐧 Red Hat System Administration I (RH124) · Red Hat Academy
- 🌐 Inglés A2 (CEFR) · Instituto Chileno Norteamericano

## `> cat ahora.txt`

- 🔬 Terminando mi Trabajo de Título
- 🎯 A futuro: pentesting y un magíster en ciberseguridad

---

## `> tail -f contribuciones.log`

<!-- La serpiente se genera con el workflow .github/workflows/snake.yml -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bortizp/bortizp/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bortizp/bortizp/output/github-snake.svg" />
  <img alt="Serpiente comiéndose mis contribuciones" src="https://raw.githubusercontent.com/bortizp/bortizp/output/github-snake.svg" />
</picture>

<!-- PIE -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:00ff9c,40:0b3d2c,100:0d1117&section=footer" alt="" />
</p>
