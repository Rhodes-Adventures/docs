---
marp: true
theme: gaia
paginate: true
footer: "Peer review meeting 2025-09-15"
---

<style>
/* @theme gaia */

/* Title page */
:root.lead {
  /* --color-background: #;
  --color-foreground: #;
  --color-highlight: #;
  --color-dimmed: #; */
}

/* Regular pages */
:root {
  /* --color-background: #;
  --color-foreground: #;
  --color-highlight: #/;
  --color-dimmed: #; */
}

/* Fix footer image alignment */
footer {
  display: flex;
  justify-content: flex-start;
  align-items: center;
  gap: 0.2rem;
  line-height: 1.2;
}

/* Show total page number */
section::after {
  content: attr(data-marpit-pagination) ' / ' attr(data-marpit-pagination-total);
}

/* Hide bullets from heading lists */
ul:has(h1), ul:has(h2), ul:has(h3), ul:has(h4), ul:has(h5), ul:has(h6) {
  list-style: none;
  padding: 0;
}

/* Centre title page text */
section.lead p {
  text-align: center;
}
</style>

<!--
_class: lead
_paginate: skip
_footer: ""
-->

# Rhodes Adventures: booking & ERP

Group 1

---

* # We could explain the concept …

* # … or we could show it

---

# The past

* Initial meetings, conceptualisation
* Research of technologies (SMS, email)
* Development of proof-of-concept
* Initial routing algorithm development

---

<!--
_paginate: hold
-->

![bg contain 90%](asset/database-schema.png)

---

# The future

* Finalisation of proof-of-concept
* Discussion with client and supervisor
* Formalisation of requirements
* Confirmation of project proposal

---

<!--
_class: lead
-->

# Questions?

* ## Our question for you

* What could be useful functionality for the dashboard?
