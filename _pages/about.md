---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
  dl {
    margin-top: 1px;
    margin-bottom: 5px;
    clear: both;
  }

  img {
    display: block;
    margin: 0px 10px 10px 0px;
    max-width: 100%;

    box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2);

    transition: box-shadow 0.3s ease-in-out;
  }

  hr {
    border: 1px solid #ebebeb;
    margin: 30px 0; 
    clear: both; 
  }


  dl dd {
  color: #; 
  margin-top: 1px; 
  margin-bottom: 1px;
}

  dl dd strong {
  font-weight: bold;
  }


  .publication-title {
    font-weight: bold;
  }

  .image-container {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin: 20px 0;
  }

  .image-container img {
    max-width: 150px;
    height: auto;
    margin: 0; 
  }

  .co-first {
    color: #B02418;
  }

  .spotlight {
    color: #B02418;
  }


  .publication {
    display: flex;
    align-items: center;
    gap: 20px;
    margin: 1px 0 5px;
  }
  .publication-image {
    flex: 0 0 40%;
    max-width: 400px;
    min-width: 0;
  }
  .publication-text {
    flex: 1;
    min-width: 0;
  }
  .publication-detail {
    margin: 1px 0;
    font-size: 1em;
  }
  @media (max-width: 600px) {
    .publication {
      flex-direction: column;
      align-items: stretch;
    }
    .publication-image {
      flex: auto;
      width: 100%;
      align-self: center;
    }
  }
  .pub-img-wrapper {
    position: relative;
    float: none;
    margin: 0;
  }
  

  .pub-img-wrapper img {
    margin: 0; 
  }

 
  .pub-badge {
    position: absolute;
    top: 0;
    left: 0;
    background-color: #B02418;
    color: white;
    padding: 3px 8px;
    font-size: 13px;
    font-weight: bold;
    z-index: 10;
    border-bottom-right-radius: 6px; 
  }

  .cn-kaiti {
  font-family: "Kaiti SC", "STKaiti", "KaiTi", "KaiTi_GB2312", "楷体", serif;
  font-style: normal;
}
  

</style>

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>


# Short Bio
My name is Hongbin Chen (<span class="cn-kaiti">陈宏斌</span> in Chinese). I am a first-year Ph.D. student in Clinical Medical Engineering at the [School of Biomedical Engineering and Informatics, Nanjing Medical University](https://english.njmu.edu.cn/), supervised by Prof. [Jianqing Li](https://bmei.njmu.edu.cn/2018/1120/c19988a262557/page.htm) and Assoc. Prof. [Wentao Xiang](https://scholar.google.com/citations?hl=zh-CN&user=-foPGxYAAAAJ&view_op=list_works&sortby=pubdate). Before starting my Ph.D. study, I was a Master’s student in Biotechnology and Engineering at the same school. I am affiliated with the Jiangsu Province Engineering Research Center for Smart Wearable and Rehabilitation Devices. I am also a member of [CARELab](https://emolab-ai.github.io/), where our research focuses on cognitive and affective computing for rehabilitation and embodied intelligence. You are welcome to explore our research.

My research interests lie in **Affective Computing**, with a particular focus on multimodal emotion recognition for older adults. 

Let's collaborate! I promise to reply to your email much faster than my deepest neural networks converge.



# 🔥 News
<div style="max-height: 200px; overflow-y: auto;">
<ul>
  <li><em>2026.12:</em> 🎉🎉 One paper was accepted by <strong>TMI</strong>. </li>
</ul>

<ul>
  <li><em>2026.12:</em> 🎉🎉 I will attend the Jiangsu Postgraduate Academic Innovation Forum on Medical and Engineering Intersection and give an Oral and Poster presentation in Nanjing.</li>
</ul>

<ul>
  <li><em>2026.10:</em> 🎉🎉 One paper was accepted by <strong>TAFFC</strong>.</li>
</ul>

<ul>
  <li><em>2026.10:</em> 🎉🎉 Two abstracts were accepted for the <a href="https://www.cei2026.com/en" target="_blank">4th CSIG Conference on Affective Intelligence (CEI 2026)</a>. Attended CEI 2026 in Zhenjiang.</li>
</ul>

<ul>
  <li><em>2026.07:</em> 🎉🎉 Attended CCAC 2026 in Wuhan, and the National Biomedical Engineering Innovation Design Competition in Hainan, achieving First Prize (top 5% of participants).</li>
</ul>
<ul>
  <li><em>2026.06:</em> 🎉🎉 Completed my master’s midterm thesis defense (which also doubles as my graduation defense—perks of the integrated master’s–Ph.D. track)!</li>
</ul>
<ul>
  <li><em>2026.05:</em> 🎉🎉 Attended BME2026 in Suzhou, and gave an Oral presentation!</li>
</ul>
<ul>
  <li><em>2026.04:</em> 🎉🎉 DiVA was accepted by JBHI!</li>
</ul>
<ul>
  <li><em>2026.03:</em> 🎉🎉 ES-DPNet was accepted by TAFFC!</li>
</ul>
<ul>
  <li><em>2025.08:</em> 🎉🎉 MOFA was accepted by PRCV 2025!</li>
</ul>

</div>







# 📝 Publications 
&dagger;: equal contribution, * : corresponding author

<hr>

<div class="publication">
  <div class="publication-image">
    <div class="pub-img-wrapper">
      <span class="pub-badge">TMI 2027</span>
      <img width="400" src="../images/paper/PDGGIF.png" alt="PDGGIF">
    </div>
  </div>
  <div class="publication-text">
    <div class="publication-detail">
      <a href="https://doi.org/10.1109/TMI.2026.3760561" class="publication-title">Progressive Dose-Gradient Guided Image Fusion Network for Standard-Dose CE-MRI Synthesis from 5% Gadolinium Dose</a>
    </div>
    <div class="publication-detail">Xiaokun Zhou&dagger;, Yue Xu&dagger;, <strong>Hongbin Chen</strong>, Wei Jiang, Da Cao, Jie Li, Wentao Xiang, Bin Liu, Xiuhan Li, Chuanbing Wang*, Wei Wang*, Giancarlo Fortino</div>
    <div class="publication-detail">IEEE Trans. on Medical Imaging <strong>(TMI)</strong>, 2027</div>
    <div class="publication-detail">
      <a href="XXX" target="_blank" style="text-decoration: none; color: #181717; font-weight: bold;">
        <i class="fab fa-github" style="font-size: 1.2em; margin-right: 5px;"></i>[Code]
      </a>
    </div>
  </div>
</div>

<hr>


<div class="publication">
  <div class="publication-image">
    <div class="pub-img-wrapper">
      <span class="pub-badge">TAFFC 2026</span>
      <img width="400" src="../images/paper/MOFA-PLUS.png" alt="MOFA-PLUS">
    </div>
  </div>
  <div class="publication-text">
  <div class="publication-detail">
    <a href="https://doi.org/10.1109/TAFFC.2026.3745611" class="publication-title">Modality Orthogonal Fusion with Alignment Framework for Multimodal Emotion Recognition
    </a>
  </div>
  <div class="publication-detail"><strong>Hongbin Chen</strong>, Rui Feng, Shuai Shi, Jinhui Wu, Jie Li, Wei Wang, Chunfeng Yang, Giancarlo Fortino, Raffaele Gravina, Jianqing Li*, Wentao Xiang*</div>
  <div class="publication-detail">IEEE Trans. on Affective Computing <strong>(TAFFC)</strong>, 2026</div>
  <div class="publication-detail">
    <a href="https://github.com/MaitreChen/MOFA" target="_blank" style="text-decoration: none; color: #181717; font-weight: bold;">
      <i class="fab fa-github" style="font-size: 1.2em; margin-right: 5px;"></i>[Code & Project]
    </a>
  </div>
  </div>
</div>

<hr>

<div class="publication">
  <div class="publication-image">
    <div class="pub-img-wrapper">
      <span class="pub-badge">Preprint 2026</span>
      <img width="400" src="../images/paper/MECO.png" alt="MECO">
    </div>
  </div>
  <div class="publication-text">
  <div class="publication-detail">
    <a href="https://arxiv.org/abs/2604.03050" class="publication-title">MECO: A Multimodal Dataset for Emotion and Cognitive Understanding in Older Adults
    </a>
  </div>
  <div class="publication-detail"><strong>Hongbin Chen</strong>, Jie Li, Wei Wang, Siyang Song, Xiao Gu, Jianqing Li*, Wentao Xiang*</div>
  <div class="publication-detail">Preprint</div>
  <div class="publication-detail">
    <a href="https://maitrechen.github.io/meco-page/" target="_blank" style="text-decoration: none; color: #181717; font-weight: bold;">
      <i class="fab fa-github" style="font-size: 1.2em; margin-right: 5px;"></i>[Code & Project]
    </a>
  </div>
  </div>
</div>


<hr>

<div class="publication">
  <div class="publication-image">
    <div class="pub-img-wrapper">
      <span class="pub-badge">JBHI 2026</span>
      <img width="400" src="../images/paper/DiVA.png" alt="DiVA">
    </div>
  </div>
  <div class="publication-text">
  <div class="publication-detail">
    <a href="https://doi.org/10.1109/JBHI.2026.3679693" class="publication-title">Towards Cognitive Impairment Screening in Elderly Communities with Audio-Visual Modal Disentangled Representation Learning
    </a>
  </div>
  <div class="publication-detail">Rui Feng, <strong>Hongbin Chen</strong>, Yihao Yao, Liuyu Wu, Tao Liang, Wentao Xiang, Jie Li, Chu Kiong Loo, Junxiao Yu*, Wei Wang*, Jianqing Li*</div>
  <div class="publication-detail">Journal of Biomedical and Health Informatics <strong>(JBHI)</strong>, 2026</div>
  <div class="publication-detail">
    <a href="https://github.com/FengRui1998/DiVA" target="_blank" style="text-decoration: none; color: #181717; font-weight: bold;">
      <i class="fab fa-github" style="font-size: 1.2em; margin-right: 5px;"></i>[Code & Project]
    </a>
  </div>
  </div>
</div>


<hr>

<div class="publication">
  <div class="publication-image">
    <div class="pub-img-wrapper">
      <span class="pub-badge">TAFFC 2026</span>
      <img width="400" src="../images/paper/ES-DPNet.jpg" alt="ES-DPNet">
    </div>
  </div>
  <div class="publication-text">
  <div class="publication-detail">
    <a href="https://doi.org/10.1109/TAFFC.2026.3679686" class="publication-title">Facial Expression Recognition for Chinese Elderly Using Edge and Semantic features Dual Path Network with Two-step Transfer Learning
    </a>
  </div>
  <div class="publication-detail">Keke Shi<sup>&dagger;</sup>, <strong>Hongbin Chen<sup>&dagger;</sup></strong>, Keshu Cai, Jinhui Wu, Wei Wang, Jie Li, Bin Liu, Liangcheng Qu, Kuiying Yin, Pasquale Molinaro, Giancarlo Fortino, Jianqing Li, Wentao Xiang*</div>
  <div class="publication-detail">IEEE Trans. on Affective Computing <strong>(TAFFC)</strong>, 2026</div>
  <div class="publication-detail">
    <a href="https://github.com/Codenewwer/feresdpnet" target="_blank" style="text-decoration: none; color: #181717; font-weight: bold;">
      <i class="fab fa-github" style="font-size: 1.2em; margin-right: 5px;"></i>[Code & Project]
    </a>
  </div>
  </div>
</div>

<hr>

<div class="publication">
  <div class="publication-image">
    <div class="pub-img-wrapper">
      <span class="pub-badge">PRCV 2025</span>
      <img width="400" src="../images/paper/MOFA.jpg" alt="MOFA">
    </div>
  </div>
  <div class="publication-text">
  <div class="publication-detail">
    <a href="https://link.springer.com/chapter/10.1007/978-981-95-5567-3_29" class="publication-title">MOFA: Modality-Orthogonalized Fusion Architecture for Multimodal Emotion Recognition
    </a>
  </div>
  <div class="publication-detail"><strong>Hongbin Chen</strong>, Rui Feng, Jie Li, Wei Wang, Jianqing Li*, Wentao Xiang*</div>
  <div class="publication-detail">Chinese Conference on Pattern Recognition and Computer Vision <strong>(PRCV)</strong>, 2025</div>
    <div class="publication-detail">
    <a href="https://github.com/MaitreChen/MOFA" target="_blank" style="text-decoration: none; color: #181717; font-weight: bold;">
      <i class="fab fa-github" style="font-size: 1.2em; margin-right: 5px;"></i>[Code & Project]
    </a>
  </div>
  </div>
</div>
<hr>


# 🎤 Talks
- *2026.12* Jiangsu Postgraduate Academic Innovation Forum on Medical and Engineering Intersection, Nanjing. **Oral Presentation**.
- *2026.05* Chinese Biomedical Engineering Conference, Suzhou. **Oral Presentation**.
- *2026.04* Sharing on "My Research Journey", Future Society. **Invited Talk**.
- *2025.06* Chinese Biomedical Engineering Conference, Suzhou. **Oral Presentation**.
- *2025.03* Forum on Biological Health and Smart Healthcare Development, Shenzhen. **Oral Presentation**.
- *2025.01* Jiangsu Postgraduate Academic Innovation Forum on Medical and Engineering Intersection, Nanjing. **Oral Presentation**.
- *2024.11* Sharing on "My Graduate Study and Research Experience", Sisyphus Vision Laboratory. **Invited Talk**.


# 🎖 Honors and Awards

## 🏆 Academic Awards
- *2026.07* National Biomedical Engineering Innovation Design Competition, **First Prize (Top 5% of participating teams)**.
- *2026.05* The Intelligent Human-Machine-Environment Engineering Conference, **Excellent Paper Award**.
- *2025.12* Jiangsu Graduate Academic Innovation Forum on Medical-Engineering Integration, **Excellent Poster Award**.
- *2025.01* Jiangsu Graduate Academic Innovation Forum on Medical-Engineering Interdisciplinary Research, **Excellent Paper Award**.

## 🎓 Scholarships and Honors
- *2026.09* First-Class Entrance Scholarship (Ph.D. Student)
- *2026.04* Merit Student of Nanjing Medical University
- *2025.11* National Graduate Scholarship (Top 2%, Master's Student)
- *2025.10* First-Class Graduate Scholarship (Master's Student)
- *2024.08* Excellent Undergraduate Thesis Award, Jiangsu Province (only recipient from the School of Software Engineering)
- *2024.06* Outstanding Undergraduate Graduate


# 💬 Professional Services
- Journal Reviewer: IEEE Internet of Things Journal.
- Conference Reviewer: PRCV (2025, 2026).

## Memberships
- Student Member, Chinese Information Processing Society of China (CIPS)
- Student Member, Chinese Association for Artificial Intelligence (CAAI)
- Student Member, Chinese Society of Biomedical Engineering (CSBME)
- Student Member, China Society of Image and Graphics (CSIG)
- Student Member, JiangSu Association of Artificial Intelligence (JSAI)
