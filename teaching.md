---
layout: page
title: Teaching
---

<style>
/* Abstract Link Styling */
.abstract-link {
    color: #007BFF;
    cursor: pointer;
    text-decoration: none;
    font-size: 0.9em;
    display: flex;
    align-items: center;
}

.abstract-link:hover {
    color: #0056b3;
}

/* Triangle Icon Styling */
.triangle {
    margin-right: 5px;
    transition: transform 0.3s ease;
}

/* Abstract Content Styling */
.abstract-content {
    display: none;
    margin-top: 10px;
    padding: 10px;
    border-left: 3px solid #007BFF;
    background-color: #f9f9f9;
    font-size: 0.9em;
    border-radius: 5px;
}
</style>

I am teaching a Generative AI in Business and Social Science (MIS/BAX 372T, Undergrad) class in 2027 Spring at the University of Texas at Austin. 
<span class="abstract-link" onclick="toggleAbstract('abstract2', this)">
    <span class="triangle">▼</span> Course Description
</span>
<div id="abstract2" class="abstract-content">
  <p>This course teaches students to design and evaluate business systems built on large language models. We start with how LLMs and Transformers work, what they do well, and where they struggle. Students then learn to choose the right approach for a given problem: prompting, retrieval-augmented generation, agents, or post-training.</p>
  <p>The course is hands-on. Students build small end-to-end workflows with LLM APIs, test them, and explain the results and risks to a managerial audience. In a team project, they design, implement, and evaluate a GenAI solution for a concrete business or social-science problem.</p>
  <p>We also study the economics around the models: token costs and budgeting for LLM-based products, and how the global AI supply chain is structured. Each class opens with "AI in the Wild," a short student briefing on recent developments in AI.</p>
  <p><em>Topics:</em> LLM and Transformer foundations; prompt engineering and in-context learning; evaluation and audit; retrieval-augmented generation; fine-tuning and preference alignment; AI agents; limitations and risks; token economics and the AI supply chain.</p>
  <p><em>Prerequisite:</em> MIS 304, BAX 304, or an equivalent programming course.</p>
  <p>Check out the [Course Syllabus] (https://docs.google.com/document/d/1jsQWVI8FIAswRFqmIL5i5CvHDQpI6lRtXFUkJceYgxU/edit?usp=sharing){: .btn}  </p>
</div>

I have taught or supported a range of courses while at NYU, that span data science and machine learning, undergraduate core education, and platforms. I enjoy both enabling students to understand AI, business and economic concepts, and helping them, hands-on, to become better programmers and data scientists. 

- Instructor, Information Technology in Business and Society (Undergrad), 2024 Summer, New York University 
(*Student Rating: 5.0/5.0*)
<span class="abstract-link" onclick="toggleAbstract('abstract1', this)">
    <span class="triangle">▼</span> Student Reviews
</span>
<div id="abstract1" class="abstract-content">
  <p>"Thank you for wanting us to do our best/thrive."</p>
  <p>"This class was really great, I enjoyed the material and classwork."</p>
  <p>"Instructor is very helpful in connecting students to outside resources, very flexible on course materials, very nice person and the course was articulated very well."</p>
  <p>"Nice professor, quick email replies, good flexible course materials, very nice experience."</p>
  <p>"Truly enjoyed taking this course and Rubing was amazing at making sure that we understood everything. The flexibility the course offered especially within the course project was great for being able to add our own touch to the course."</p>
  <p>"I thoroughly enjoyed taking the class and would definitely recommend it to those who are interested in the topic. Professor Rubing Li was amazing at explaining very complex topics, and I learned so much in a short amount of time, as the class was an accelerated summer course. I hope to continue learning more about the topics we discussed and continue to progress in my academics in topics regarding AI."</p>
  <p>"Quite encouraging and helpful, patient with the students."</p>
</div>
- Teaching Fellow, Network Analytics (MBA), 2023, 2024, New York University 
- Teaching Fellow, Platform Strategy in Fintech (MBA), 2023, 2024, New York University 
- Teaching Fellow, Data Science for Business (MBA), 2023, New York University 
[Course Github Repo](https://github.com/RubingLi123/foster_2023spring){: .btn} 
- Teaching Fellow, Digital Marketing Analytics (EMBA), 2023, New York University 
- Secondary Lecturer for STAT 5201 Statistical Analysis (Grad), University of Minnesota - Twin Cities (*Student rating: 4.8/5.0*) 
- Certified Math Tutor 


<script>
function toggleAbstract(id) {
    var abstract = document.getElementById(id);
    if (abstract.style.display === "none" || abstract.style.display === "") {
        abstract.style.display = "block";
    } else {
        abstract.style.display = "none";
    }
}
</script>