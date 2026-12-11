# Journal Articles
{% for member in site.data.myPublicationsJournal %}
## {{member.title}}
- Authors: {{member.authors}}
- Journal: {{member.publication}}
- Year: {{member.year}}
- DOI: {{ member.doi }}
- Publisher Website: [https://doi.org/{{ member.doi }}](https://doi.org/{{ member.doi }})
- Alternative Full-text PDF: [https://ricardomar.github.io{{ member.link }}](https://ricardomar.github.io{{ member.link }})
- Abstract: {{ member.abstract }}

{% endfor %}