---
layout: layout.html
title: Home
summary: Hello! My name is Ash Säfsten and I am a student at NTI gymnasiet Umeå where I study TE4 with a focus on game development. You should check out my <a href="https://www.linkedin.com/in/ash-s%C3%A4fsten-054208450/">LinkedIn</a>!
summaryImage: "/img/ash.jpg"
---

## My Portfolio

<div class="projects">
    {% for project in portfolio.projects %}
        <div class="projectContainer">
            <div class="langsContainer">
                {%- for lang in project.langs -%}
                    {%- if lang == "JavaScript" -%}
                        <p class="js">{{ lang }}</p>
                    {%- elif lang == "HTML" -%}
                        <p class="html">{{ lang }}</p>
                    {%- elif lang == "CSS" -%}
                        <p class="css">{{ lang }}</p>
                    {%- elif lang == "Python" -%}
                        <p class="py">{{ lang }}</p>
                    {%- elif lang == "SQL" -%}
                        <p class="sql">{{ lang }}</p>
                    {%- endif -%}
                {%- endfor -%}
            </div>
            <h3>{{ project.name }}</h3>
            <p>{{ project.description }}</p>

            {% if project.link %}
                <span><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" height="24px" width="24px" fill="#e3e3e3"><path d="M8.1,21.21q-1.82-0.79-3.17-2.14Q3.58,17.73 2.79,15.9T2,12Q2,9.92 2.79,8.1Q3.58,6.27 4.93,4.93Q6.28,3.57 8.1,2.79Q9.93,2 12,2t3.9,0.79t3.17,2.14q1.35,1.35 2.14,3.17Q22,9.92 22,12t-0.79,3.9t-2.14,3.17q-1.35,1.35-3.17,2.14T12,22q-2.07,0-3.9-0.79ZM11,19.95V18q-0.82,0-1.41-0.59T9,16V15L4.2,10.2q-0.08,0.45-0.14,0.9T4,12q0,3.03 1.99,5.3T11,19.95Zm6.9-2.55q1.02-1.13 1.56-2.51T20,12q0-2.45-1.36-4.48Q17.28,5.5 15,4.6V5q0,0.82-0.59,1.41T13,7H11V9q0,0.42-0.29,0.71T10,10H8v2h6q0.43,0 0.71,0.29T15,13v3h1q0.65,0 1.18,0.39T17.9,17.4Z"/></svg> <a href="{{ project.link }}" target="_blank">Website</a></span>
            {% endif %}

            <span><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" height="24px" width="24px" fill="#e3e3e3"><path d="M8.81,15.86Q7.45,14.73 7.1,13H2V11H7.1Q7.45,9.27 8.81,8.14T12,7t3.19,1.14T16.9,11H22v2H16.9q-0.35,1.72-1.71,2.86T12,17q-1.82,0-3.19-1.14ZM12,15q1.25,0 2.13-0.88T15,12T14.13,9.88T12,9T9.88,9.88T9,12t0.88,2.13T12,15Z"/></svg> <a href="{{ project.repo }}" target="_blank">Repository</a></span>
        </div>
    {% endfor %}
</div>