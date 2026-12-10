---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

# About Me

<span class='anchor' id='about-me' style='text-align: justify;'></span>
I am currently a Lecturer at the School of Computing Technologies (SCT), RMIT University, Melbourne, Australia. I received my PhD from the University of Queensland. My research focuses on tackling real-world security & privacy issues, especially on building trustworthy AI and designing privacy-preserving systems.

<div style="background-color: #fdf3f3; border-left: 5px solid #e04848; border-radius: 6px; padding: 16px 20px; margin: 16px 0;">
<strong style="color: #e04848;">I am looking for self-motivated PhD students to join my research in trustworthy and responsible AI at RMIT University through the CSC–RMIT Joint Funding Program. Other co-supervised funding schemes are also available, though these are highly competitive.</strong> If you are interested, please <a href="mailto:shuofeng.liu@rmit.edu.au">email me</a> with your CV and transcripts.
</div>

# Research Interests

<ul>
  <li>
    <strong>AI Security and Safety</strong>
    <ul>
      <li>Evaluation of Safety Behavior Inconsistencies on T2I Model: SafeMT@ICSE'27</li>
      <li>Modifier-based Jailbreaking on T2I Models: ModX@SP'25</li>
      <li>Client-Side Detection against Poisoning Attacks: ClieND@AsiaCCS'26</li>
      <li>Robustness Formalization for Language Model@ICFEM'23</li>
    </ul>
  </li>
  <li>
    <strong>Privacy-Preserving ML</strong>
    <ul>
      <li>Reconstruction Attack on Machine Unlearning: ReTrace@ICLR'26</li>
      <li>Purpose-Limited Data Protection: AlgoSpec@USENIX Security'24; PurLock@IEEE TIFS; NTEs@NeurIPS'26</li>
      <li>IP Vulnerabilities: MoEx@CIKM'24</li>
    </ul>
  </li>
</ul>

# News
- [Dec. 2026] Our paper on metamorphic testing of text-to-image model safety behavior is accepted by ICSE'27.
- [Dec. 2026] Our paper on purpose-limited neural network training is accepted by IEEE TIFS.
- [Oct. 2026] I was invited to give a talk: "Are Promises Enough? Making Trustworthy AI Enforceable and Verifiable" at University of Melbourne.
- [Sep. 2026] Our paper on purpose-limited data protection is accepted by NeurIPS'26 (Oral, Top 0.4%)!
- [Sep. 2026] Our NTE work won the Best Paper Award (Runner-Up) at ECCV’26 LifeGenIP!
- [Aug. 2026] I was invited to give a talk: "Beyond Promises: Trustworthy AI Across Data Use, Model Behavior, and Memory" at Swinburne University of Technology.
- [Jan. 2026] Our paper on RL-guided reconstruction attack against machine unlearning is accepted by ICLR'26.
- [Dec. 2025] Our paper on client-side detection against poisoning attacks is accepted by AsiaCCS'26.
- [Sep. 2025] I serve as a reviewer for AAAI 2025.
- [May. 2025] I present our work on Unveiling vulnerability of text-to-image models at SP’25 in San Francisco.
- [Mar. 2025] Our paper on modifier-based jailbreaking on text-to-image models is accepted by Oakland'25.
- [Nov. 2024] I serve as a programme committee for USENIX Security Symposium artifact evaluation (AE).
- [Sep. 2024] I am invited to become a reviewer of IEEE TDSC, TIFS, TSC, and Neural Network.
- [Aug. 2024] I present our work on algorithmic purpose limitation at USENIX Security’24 in Philadelphia.
- [Jul. 2024] Our paper on unveiling IP vulnerabilities of GAN-based distributed ML is accepted by CIKM'24.
- [Jun. 2024] I am the winner of the Richard Jago Memorial Prize 2024! 
- [Feb. 2024] Our paper on algorithmic purpose limitation is accepted by USENIX Security’24.
- [Aug. 2023] Our paper on formalizing neural network perturbation is accepted by ICFEM’23.
  
<p><a href="#news" id="news-toggle" style="display: none; text-decoration: underline;">Show more news</a></p>

<script>
  (function () {
    var limit = 10;
    var items = document.getElementById('news').nextElementSibling.children;
    var toggle = document.getElementById('news-toggle');
    if (items.length <= limit) return;
    var expanded = false;
    function render() {
      for (var i = limit; i < items.length; i++) {
        items[i].style.display = expanded ? '' : 'none';
      }
      toggle.textContent = expanded ? 'Show less' : 'Show more news';
    }
    toggle.style.display = '';
    toggle.addEventListener('click', function (e) {
      e.preventDefault();
      expanded = !expanded;
      render();
    });
    render();
  })();
</script>

# Selected Publications 
<a href="" style="color:#000080;">**Detecting Safety Behavior Inconsistencies in Text-to-Image Generation via Metamorphic Testing**</a>  
Mengyao Ma, **Shuofeng Liu**, Valerio Terragni, Hammond Pearce, Yulei Sui. *ICSE 2027* <br>
<a href="" role="button" target="_blank">PDF</a> <a href="" role="button" target="_blank">BibTex</a>

<a href="https://arxiv.org/abs/2510.10982" style="color:#000080;">**Enforcing Purpose Limitation for Neural Network Training**</a>  
**Shuofeng Liu**, Mengyao Ma, Zihan Wang, Minhui Xue, Guangdong Bai. *IEEE TIFS* <br>
<a href="https://arxiv.org/pdf/2510.10982" role="button" target="_blank">PDF</a> <a href="" role="button" target="_blank">BibTex</a>

<a href="https://arxiv.org/abs/2510.10982" style="color:#000080;">**Catch-Only-One: Non-Transferable Examples for Model-Specific Authorization**</a>  
Zihan Wang, Zhiyong Ma, Zhongkui Ma, **Shuofeng Liu**, Akide Liu, Derui Wang, Minhui Xue, Guangdong Bai. *NeurIPS 2026* <br>
<a href="https://arxiv.org/pdf/2510.10982" role="button" target="_blank">PDF</a> <a href="" role="button" target="_blank">BibTex</a>

<a href="https://openreview.net/forum?id=wKi4Jeqqrb" style="color:#000080;">**ReTrace: Reinforcement Learning-Guided Reconstruction Attacks on Machine Unlearning**</a>  
Mengyao Ma, **Shuofeng Liu**, Minhui Xue, Surya Nepal, Guangdong Bai. *ICLR 2026* <br>
<a href="https://openreview.net/pdf?id=wKi4Jeqqrb" role="button" target="_blank">PDF</a> <a href="" role="button" target="_blank">BibTex</a>

<a href="" style="color:#000080;">**ClieND: Client-Side Neuron-Level Detection against Poisoning Attacks on Cross-Silo Federated Learning**</a>  
Mengyao Ma, **Shuofeng Liu**, Viet Vo, Minghong Fang, Surya Nepal, Guangdong Bai. *AsiaCCS 2026* <br>
<a href="" role="button" target="_blank">PDF</a> <a href="" role="button" target="_blank">BibTex</a>

<a href="https://ieeexplore.ieee.org/abstract/document/11023413" style="color:#000080;">**Modifier Unlocked: Jailbreaking Text-to-Image Models Through Prompts**</a>  
**Shuofeng Liu**, Mengyao Ma, Minhui Xue, Guangdong Bai. *IEEE SP 2025* <br>
<a href="https://shuofeng-uq.github.io/assets/pdf/Oakland'25_ModX.pdf" role="button" target="_blank">PDF</a> <a href="" role="button" target="_blank">BibTex</a>

<a href="https://www.usenix.org/conference/usenixsecurity24/presentation/liu-shuofeng" style="color:#000080;">**Being Transparent is Merely the Beginning: Enforcing Purpose Limitation with Polynomial Approximation**</a>  
**Shuofeng Liu**, Zihan Wang, Minhui Xue, Long Wang, Yuanchao Zhang, Guangdong Bai. *USENIX Security 2024* <br>
<a href="https://www.usenix.org/system/files/usenixsecurity24-liu-shuofeng.pdf" role="button" target="_blank">PDF</a> <a href="" role="button" target="_blank">BibTex</a>

<a href="https://dl.acm.org/doi/abs/10.1145/3627673.3679850?casa_token=2OCq1diRyL0AAAAA:WUSPzq-DdLCE9hZEYh_psUq-j0j5-vS_hS0gSNXXWDly4cb52Wjn-Nz80fYVVZYKl6zGWGJzGcSU2IY" style="color:#000080;">**Unveiling Intellectual Property Vulnerabilities of GAN-Based Distributed Machine Learning through Model Extraction Attacks**</a>  
Mengyao Ma, **Shuofeng Liu**, M.A.P. Chamikara, Mohan Baruwal Chhetri, Guangdong Bai. *CIKM 2024* <br>
<a href="https://shuofeng-uq.github.io/assets/pdf/CIKM'24_MoEx.pdf" role="button" target="_blank">PDF</a> <a href="" role="button" target="_blank">BibTex</a>

<a href="https://link.springer.com/chapter/10.1007/978-981-99-7584-6_7" style="color:#000080;">**Formalizing Robustness Against Character-Level Perturbations for Neural Network Language Models**</a>  
Zhongkui Ma, Xinguo Feng, Zihan Wang, **Shuofeng Liu**, Mengyao Ma, Hao Guan, Mark Huasong Meng. *ICFEM 2023* <br>
<a href="https://mark-h-meng.github.io/publications/attachments/ma2023formalizing.pdf" role="button" target="_blank">PDF</a> <a href="https://scholar.googleusercontent.com/scholar.bib?q=info:475yQTf-pLcJ:scholar.google.com/&output=citation&scisdr=ClEyD-t4ENeZgpBLWtE:AFWwaeYAAAAAZjBNQtGodwMlX6-j_PnQwxZJEUM&scisig=AFWwaeYAAAAAZjBNQgdeLLYvpQ5M1TEP18dotug&scisf=4&ct=citation&cd=-1&hl=en" role="button" target="_blank">BibTex</a>

<a href="https://www.jstage.jst.go.jp/article/jasse/8/1/8_40/_article/-char/en" style="color:#000080;">**LSTM Based Hybrid Method for Basin Water Level Prediction by Using Precipitation Data**</a>  
**Shuofeng Liu**, Puwen Lei, Koji Koyamada. *JASSE 2021* <br>
<a href="https://www.jstage.jst.go.jp/article/jasse/8/1/8_40/_pdf" role="button" target="_blank">PDF</a> <a href="https://scholar.googleusercontent.com/scholar.bib?q=info:oJErFaRqPfwJ:scholar.google.com/&output=citation&scisdr=ClEyD-t4ENeZgpBLCHk:AFWwaeYAAAAAZjBNEHknvSetKZUt0HrVqbhnxME&scisig=AFWwaeYAAAAAZjBNEI3YZOPjaWoF4p8L-L7pQ4s&scisf=4&ct=citation&cd=-1&hl=en" role="button" target="_blank">BibTex</a>

