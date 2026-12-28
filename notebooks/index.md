---
layout: default
title: Prácticas
---

[Inicio]({{ '/' | relative_url }}) / Prácticas

# Prácticas independientes

Cada notebook permite empezar desde cero y obtener un resultado interpretable. Abre Google Colab, guarda una copia en Drive y ejecuta las celdas de arriba abajo. No necesitas completar una práctica anterior.

{% for p in site.data.practicas %}
<section class="practice-card" id="{{ p.id }}">
<span class="eyebrow">PRÁCTICA · PYTHON</span><h2>{{ p.titulo }}</h2>
<p>{{ p.pregunta }}</p>
<p><strong>Resultado:</strong> {{ p.resultado }}</p>
<div class="actions"><a class="button primary" href="https://colab.research.google.com/github/juliopez/Mineria-Datos/blob/main/notebooks/{{ p.archivo }}">Abrir en Google Colab ↗</a><a class="button secondary" href="https://github.com/juliopez/Mineria-Datos/blob/main/notebooks/{{ p.archivo }}">Notebook original ↗</a>{% if p.video %}<a class="button secondary" href="{{ p.video }}">Ver cápsula práctica ↗</a>{% endif %}</div>
<p><a href="https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/{{ p.dataset }}">Descargar CSV: {{ p.dataset }}</a> · <a href="{{ '/datasets/' | relative_url }}{{ p.diccionario }}.html">Diccionario web</a> · <a href="https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/{{ p.diccionario }}.csv">Diccionario CSV</a></p>
{% for d in p.datos_adicionales %}<p><a href="https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/{{ d.dataset }}">Descargar CSV: {{ d.dataset }}</a> · <a href="{{ '/datasets/' | relative_url }}{{ d.diccionario }}.html">Diccionario web</a> · <a href="https://raw.githubusercontent.com/juliopez/Mineria-Datos/refs/heads/main/datasets/{{ d.diccionario }}.csv">Diccionario CSV</a></p>{% endfor %}
{% if p.video_nota %}<p>{{ p.video_nota }}</p>{% endif %}
<p>Lecturas relacionadas: {% for nr in p.apuntes %}{% assign n = site.data.apuntes | where: 'numero', nr | first %}<a href="{{ n.url | relative_url }}">{{ n.numero }}. {{ n.titulo }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
</section>
{% endfor %}
