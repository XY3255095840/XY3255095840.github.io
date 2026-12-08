---
title: "Home"
summary: ""
date: "2023-10-24"
type: "landing"
sections:
  - block: "biography"
    id: "about"
    content:
      username: "me"
      # button:
      #   text: "Download Résumé"
      #   url: "uploads/resume.pdf"
    design:
      show_status: false
      spacing:
        padding:
          - "0"
          - "0"
          - "3.5rem"
          - "0"
      banner:
        filename: "kalen-emsley-Bkci_8qcdvQ-unsplash.jpg"
      biography:
        style: "text-align: justify; font-size: 0.95rem; line-height: 1.75;"
      avatar:
        size: "large"
        shape: "rounded"

  - block: markdown
    id: "news"
    content:
      title: Recent Activities
      subtitle: ''
      text: |-
        - **2026.09** Joined the **[LLM Lab](https://freedomintelligence.github.io/)** at **CUHKSZ**, exploring new possibilities and frontiers of Large Language Models.
        - **2026.07** Represented the **XAI Lab** by invitation at **AUMOVIO Innovation Day**, exploring practical **edge AI deployment**.
        - **2026.07** Started an internship at the **XAI Lab, Tongji University**, responsible for large language model fine-tuning, quantization compression, and edge deployment.
        - **2026.05** Attended the **Alibaba Guangzhou Foreign Trade Summit** at the Alibaba Center in Pazhou.
        - **2026.01** Participated as a visiting student in the Winter School on Artificial Intelligence and Quantum Technology at **Shenzhen Loop Area Institute & Shenzhen International Quantum Academy**.
    design:
      columns: '1'
      spacing:
        padding: ['2.5rem', '0', '2.5rem', '0']

  - block: "experience"
    id: "experience"
    content:
      username: "me"
    design:
      date_format: "January 2006"
      is_education_first: false
      spacing:
        padding: ['2.5rem', '0', '2.5rem', '0']

  - block: "awards"
    id: "awards"
    content:
      title: "Awards"
      username: "me"
    design:
      spacing:
        padding: ['2.5rem', '0', '2.5rem', '0']

  - block: collection
    id: "publications"
    content:
      title: Publications
      filters:
        folders:
          - publications
    design:
      view: citation
      spacing:
        padding: ['2.5rem', '0', '4rem', '0']
---
