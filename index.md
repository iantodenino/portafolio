---
layout: home
title: ""
---

# Ian Morales
### Dirección en Automatización Industrial Avanzada, Ciencia de Datos e Inteligencia Artificial Aplicada
*Transformando operaciones industriales y modelos de negocio mediante arquitecturas IIoT, analítica predictiva y simulación estratégica.*

---

### Propuesta de Valor
Combino más de dos décadas de trayectoria fundando y dirigiendo empresas de ingeniería y control industrial con especialización avanzada en Ciencia de Datos e IA. Mi enfoque conecta el piso de producción (OT) con la toma de decisiones ejecutivas (IT/Analítica): diseño soluciones que no solo capturan datos en tiempo real desde maquinaria e infraestructura crítica, sino que los convierten en modelos predictivos, optimización de procesos y crecimiento comercial medible.

### Sobre Mí
Ingeniero y empresario con amplia experiencia liderando proyectos tecnológicos de misión crítica en México. Como fundador y director de firmas especializadas en automatización e integración MES/ERP (como SIB Ingeniería y Track & Trace de México), he dirigido equipos multidisciplinarios de hasta 100 especialistas para líderes globales de manufactura como DANA, Valeo y Nexteer, además de administrar la red estatal de telemetría hidráulica y radar meteorológico de Querétaro.

Actualmente represento la operación comercial y estratégica de **MURABEI Data Science** en México, impulsando alianzas con corporativos tecnológicos (IBM México, PRAXIS Group) e instituciones académicas de primer nivel, mientras consolido **ZYVON** para integrar Industria 4.0 e IA aplicada. Complemento mi perfil directivo con estudios de Maestría en Ciencia de Datos para Negocios (UTEL), certificaciones profesionales en IBM Data Science y formación especializada en bioestadística y modelos lineales avanzados.

---

## Casos de Uso Implementados
{% assign implementados = site.casos_uso | where: "estatus", "Implementado" %}
<ul>
{% for caso in implementados %}
  <li>
    <strong><a href="{{ caso.url | relative_url }}">{{ caso.title }}</a></strong> ({{ caso.periodo }})<br>
    <em>{{ caso.categoria }}</em> — {{ caso.rol }}
  </li>
{% endfor %}
</ul>

## Iniciativas y Casos en Curso
{% assign en_curso = site.casos_uso | where: "estatus", "En curso" %}
<ul>
{% for caso in en_curso %}
  <li>
    <strong><a href="{{ caso.url | relative_url }}">{{ caso.title }}</a></strong> ({{ caso.periodo }})<br>
    <em>{{ caso.categoria }}</em> — {{ caso.rol }}
  </li>
{% endfor %}
</ul>