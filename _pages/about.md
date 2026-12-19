---
permalink: /
title: ""
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
 
<div style="display: flex; width: 100%; justify-content: center; align-items: center; gap: 80px; flex-wrap: wrap; transform: translateX(-40px);">
  <!-- 左侧图片 -->
  <div style="padding: 10px; display: flex; justify-content: center; align-items: center;">
    <img src="https://mengtong0110.github.io/images/profile_2.jpg" class="author__avatar" alt="Meng Tong's Avatar" style="width: 200px;" id="profile-img">
    <script>
      const img = document.getElementById('profile-img');
      img.style.height = img.offsetWidth * 0.98 + 'px';
    </script>
  </div>

  <!-- 右侧文本内容 -->
  <div style="padding: 10px; display: flex; flex-direction: column; justify-content: center;">
    <!-- 原来的 author__content 和 author__urls-wrapper 保持不变 -->
    <div class="author__content">
      <div class="author__name" style="font-family: 'Times New Roman', serif; font-size: 28px; font-weight: bold; margin-bottom: 10px;">
        Meng Tong
      </div>
      <div class="author__name" style="font-family: 'SimSun', serif; font-size: 36px; font-weight: bold; margin-bottom: 10px;">
        童 蒙
      </div>
      <p class="author__bio" style="font-size: 14px; line-height: 1.6; margin-bottom: 20px;">
        Privacy Enhancement <br> & Trustworthy Machine Learning
      </p>
    </div>
    <!-- 个人链接 -->
    <div class="author__urls-wrapper">
      <!-- <button class="btn btn--inverse" style="margin-bottom: 5px; padding: 10px 20px; font-size: 14px; border-radius: 5px; background-color: #1f4b99; color: white;">
        Follow
      </button> -->
      <ul class="author__urls social-icons" style="list-style: none; padding-left: 0;">
        <!-- <li style="display: inline-block; margin-right: 10px;">
          <a href="https://mengtong0110.github.io/wechat.jpg" style="text-decoration: none; font-size: 14px; color: #333333;">
            <i class="fab fa-fw fa-weixin" aria-hidden="true"></i> Wechat
          </a>
        </li> -->
        <li style="display: inline-block; margin-right: 10px;">
          <a href="mailto:mtong@mail.ustc.edu.cn" style="text-decoration: none; font-size: 14px; color: #333333;">
            <i class="fas fa-fw fa-envelope" aria-hidden="true"></i> mtong@mail.ustc.edu.cn
          </a>
        </li><br>
        <li style="display: inline-block; margin-right: 10px;">
          <a href="https://twitter.com/mengtong0110" style="text-decoration: none; font-size: 14px; color: #333333;">
            <i class="fab fa-fw fa-twitter-square" aria-hidden="true"></i> Twitter
          </a>
        </li>
        <li style="display: inline-block; margin-right: 10px;">
          <a href="https://scholar.google.com/citations?hl=en-US&user=55CMF4sAAAAJ" style="text-decoration: none; font-size: 14px; color: #333333;">
            <i class="fas fa-fw fa-graduation-cap"></i> Google Scholar
          </a>
        </li>
      </ul>
    </div>
    
  </div>
</div>



<a name="About Me"></a>
<div style="font-size: 0.9em; width: 92%; text-align: left;">
  <p>I am an incoming PhD student at <a href="https://hkust.edu.hk/" target="_blank" style="text-decoration: none; color: #1f4b99;">HKUST</a>, advised by Prof. <a href="https://cse.hkust.edu.hk/~dongdong/" target="_blank" style="text-decoration: none; color: #1f4b99;">Dongdong She</a>. Currently, I am a full-time research intern at <a href="https://z.ai/chat" target="_blank" style="text-decoration: none; color: #1f4b99;">Z.ai</a>, where I work on RL post-training for the cyber capabilities of GLM, and a final-year Master's candidate at <a href="https://en.wikipedia.org/wiki/University_of_Science_and_Technology_of_China" target="_blank" style="text-decoration: none; color: #1f4b99;">USTC</a>, co-advised by Prof. <a href="http://home.ustc.edu.cn/~chenkj/" target="_blank" style="text-decoration: none; color: #1f4b99;">Kejiang Chen</a> and Prof. <a href="https://scholar.google.com/citations?user=eTCfl6cAAAAJ&hl=en" target="_blank" style="text-decoration: none; color: #1f4b99;">Weiming Zhang</a>. I worked with Prof. <a href="https://www.cs.purdue.edu/homes/ninghui/" target="_blank" style="text-decoration: none; color: #1f4b99;">Ninghui Li</a> at <a href="https://www.purdue.edu/" target="_blank" style="text-decoration: none; color: #1f4b99;">Purdue University</a>. I received my bachelor's degree from the Talent Program at USTC, where I had the privilege of studying alongside a cohort of <a href="https://en.scgy.ustc.edu.cn/main.htm" target="_blank" style="text-decoration: none; color: #1f4b99;">Gifted Young</a>. I enjoyed being a CTF player in Web and was the team captain of <a href="https://ctftime.org/team/168863" target="_blank" style="text-decoration: none; color: #1f4b99;">NEBULA</a>.</p>
  <p style="font-style: italic; color: #555555; margin-top: 12px;">
    As I dream and as I grow, I still hope my work helps and makes a difference.
  </p>
</div>




<!-- <h3 style="font-size: 1.2em;"> Education</h3><a name="Education"></a> -->
<style>
  body {
    font-family: 'Arial', sans-serif;
    color: #333;
    line-height: 1.6;
  }
.title-banner {
    width: 10px;              /* 固定长度，可自行调整 */
    box-sizing: border-box;    /* padding 包含在 width 内 */
    background-color: #e25a43;
    color: #ffffff;
    font-size: 0.9em;
    font-weight: 300;
    padding: 32px 32px;
    font-family: "Segoe UI", Arial, sans-serif;
}
  .cv-section {
    margin-bottom: 15px;
    padding-left: 20px; /* Add padding to align with bullet */
  }
  .parent {
        font-weight: 400; /* 普通字体 */
    }
  .cv-date {
    margin-bottom: 0px;
    font-size: 0.9em;
    position: relative;
  }
  .cv-date:before {
    content: "• ";
    position: absolute;
    left: -20px; /* Adjust left position to align bullet */
    color: #000;
     top: 50%; /* 定位到父元素的垂直中间 */
  transform: translateY(-50%); /* 通过位移让圆点居中 */
    font-size: 20px;
  }
  .cv-title {
    font-size: 0.9em;
    margin-bottom: 5px;
  }
  .cv-institution {
        font-size: 0.9em;
    margin-bottom: 5px;
  }
  .cv-supervisor {
        font-size: 0.9em;
        margin-bottom: 5px;
  }
</style>
<style>
  body {
    font-family: 'Arial', sans-serif;
    color: #333;
    line-height: 1.6;
  }
  .publication-entry {
    margin-bottom: 10px;
    font-size: 0.9em;
  }
  .publication-bullet {
    color: #FF5733; /* Adjust the color to match the emoji */
    font-size: 0.9em; /* Adjust size as needed */
  }
  .publication-title {
    color: #333333; /* Standard link color #0000EE */
    text-decoration: none; /* No underline */
    font-weight: bold;
     font-size: 1.2em;
  }
  .authors {
    font-weight: bold;
     font-size: 0.9em;
  }
  .publication-year {
    font-style: italic;
     font-size: 0.95em;
  }
ul {
  list-style-position: outside;
  padding-left: 19px
}
</style>

<!-- 
<div class="cv-section">
  <div class="cv-date"><em>2025.02&nbsp;-&nbsp;Now</em>, Research Intern, Purdue</div>
  <div class="cv-supervisor">Supervisors: <a href="https://www.cs.purdue.edu/homes/ninghui/" target="_blank" style="text-decoration: none; color: #1f4b99;">Prof. Ninghui Li</a> and <a href="https://zealscott.com/" target="_blank" style="text-decoration: none; color: #1f4b99;">Yuntao Du</a></div>
</div>

<div class="cv-section">
  <div class="cv-date"><em>2024.09&nbsp;-&nbsp;Now</em>, Master of Cyberscience, USTC</div>
  <div class="cv-supervisor">Supervisors: <a href="https://scholar.google.com/citations?user=eTCfl6cAAAAJ&hl=en" target="_blank" style="text-decoration: none; color: #1f4b99;">Prof. Weiming Zhang</a> and <a href="http://home.ustc.edu.cn/~chenkj/" target="_blank" style="text-decoration: none; color: #1f4b99;">Prof. Kejiang Chen</a></div>
</div>

<div class="cv-section">
  <div class="cv-date"><em>2020.09&nbsp;-&nbsp;2024.06</em>, Bachelor of Cyberscience, USTC</div>
  <div class="cv-supervisor">Supervisor: <a href="https://scholar.google.com/citations?user=7620QAMAAAAJ&hl=zh-CN&oi=ao" target="_blank" style="text-decoration: none; color: #1f4b99;">Prof. Nenghai Yu</a></div>
</div> -->


<h3 style="font-size: 1.1em;">Selected Publications </h3>

<div class="publication-entry">
  <div class="parent" style="font-weight: bolder;">
      <p style="color: #8c1515; display: inline;">
      [Security’26]
      </p>
      &nbsp;Membership Inference Attacks on Tokenizers of Large Language Models
      </div>
      <div class="parent"><u style="text-decoration: none; color: black ;">Meng Tong</u>, <a href="https://zealscott.com/" style="text-decoration: none;color: #333333;">Yuntao Du</a>, <a href="http://home.ustc.edu.cn/~chenkj" style="text-decoration: none;color: #333333;">Kejiang Chen</a>, <a href="https://scholar.google.com/citations?user=eTCfl6cAAAAJ" style="text-decoration: none;color: #333333;">Weiming Zhang</a>, <a href="https://www.cs.purdue.edu/homes/ninghui/" style="text-decoration: none;color: #333333;">Ninghui Li</a></div>
      <div class="publication-year">USENIX Security Symposium, 2026</div>
      <div style="font-size: 90%;">
      <a href="https://arxiv.org/pdf/2510.05699" target="_blank" style="text-decoration: none; color: #1f4b99">[Paper]</a>&nbsp;<a href="https://github.com/mengtong0110/Tokenizer-MIA" target="_blank" style="text-decoration: none; color: #1f4b99">[Code]</a>
      <p style="color: #8c1515; display: inline;">
      [TL;DR: The first revelation of membership leakage from tokenizers of LLMs]
      </p>
 <div style="font-size: 100%; color: #444444; margin-top: 2px;">
    <strong style="color: #333333;">Impact:</strong> 
    Threat featured in <a href="https://github.com/OWASP/AISVS/blob/main/1.0/research/chapters/C11-Adversarial-Robustness/C11-02-Membership-Inference-Model-Inversion-Mitigation.md" target="_blank" style="text-decoration: none; color: #1f4b99">OWASP AISVS</a>; privacy guidelines adopted by <a href="https://github.com/google/sentencepiece" target="_blank" style="text-decoration: none; color: #1f4b99">Gemini</a> and <a href="https://github.com/huggingface/tokenizers" target="_blank" style="text-decoration: none; color: #1f4b99">Hugging Face</a> tokenizer.
 </div>
 </div>
</div>

<div class="publication-entry">
  <div class="parent" style="font-weight: bolder;">
      <p style="color: #8c1515; display: inline;">
      [MM’26, Outstanding Paper Award]
      </p>
      &nbsp;Fingerprinting Multimodal Large Language Models
      </div>
      <div class="parent"><a href="https://bddk520.github.io/" style="text-decoration: none;color: #333333;">Chao Huang (mentored student)</a>, <u style="text-decoration: none; color: black ;">Meng Tong</u>, <a href="http://home.ustc.edu.cn/~chenkj" style="text-decoration: none;color: #333333;">Kejiang Chen</a></div>
      <div class="publication-year">ACM International Conference on Multimedia, 2026</div>
      <div style="font-size: 90%;">
      <a href="https://arxiv.org/pdf/2609.20457" target="_blank" style="text-decoration: none; color: #1f4b99">[Paper]</a>&nbsp;<a href="" target="_blank" style="text-decoration: none; color: #1f4b99">[Code]</a>
      <p style="color: #8c1515; display: inline;">
      [TL;DR: The first provenance method for MLLMs against illicit derivation and distillation]
      </p>
      </div>
</div>
<div class="publication-entry">
      <div class="parent" style="font-weight: bolder;">
      <p style="color: #8c1515; display: inline;">
      [NAACL’25, Oral]
      </p>
      &nbsp;On the Vulnerability of Text Sanitization
      </div>
      <div class="parent"><u style="text-decoration: none; color: black ;">Meng Tong</u>, <a href="http://home.ustc.edu.cn/~chenkj" style="text-decoration: none;color: #333333;">Kejiang Chen</a>, <a href="http://home.ustc.edu.cn/~xjyuan/" style="text-decoration: none;color: #333333;">Xiaojian Yuan</a>, <a href="https://scholar.google.com/citations?user=4DTnkkkAAAAJ" style="text-decoration: none;color: #333333;">Jiayang Liu</a>,<a href="https://scholar.google.com/citations?user=eTCfl6cAAAAJ" style="text-decoration: none;color: #333333;">Weiming Zhang</a>, <a href="https://scholar.google.com/citations?user=7620QAMAAAAJ" style="text-decoration: none;color: #333333;">Nenghai Yu</a>, <a href="https://zjzac.github.io/" style="text-decoration: none;color: #333333;">Jie Zhang</a> </div>
      <div class="publication-year">North American Chapter of the Association for Computational Linguistics, 2025 </div>
      <div style="font-size: 90%;">
      <a href="https://arxiv.org/pdf/2410.17052" target="_blank" style="text-decoration: none; color: #1f4b99">[Paper]</a>&nbsp;<a href="https://github.com/mengtong0110/On-the-Vulnerability-of-Text-Sanitization" target="_blank" style="text-decoration: none; color: #1f4b99">[Code]</a>
      <p style="color: #8c1515; display: inline;">
      [TL;DR: Establish optimal reconstruction attacks against text sanitization]
      </p>
      </div>
  </div>
<div class="publication-entry">
      <div class="parent" style="font-weight: bolder;">
        <p style="color: #8c1515; display: inline;">
        [TDSC’25]</p>
        &nbsp;InferDPT: Privacy-Preserving Inference for Black-box Large Language Models
      </div>
      <div class="parent"><u style="text-decoration: none; color: black ;">Meng Tong</u>, <a href="http://home.ustc.edu.cn/~chenkj" style="text-decoration: none;color: #333333;">Kejiang Chen</a>, <a href="https://zjzac.github.io/" style="text-decoration: none;color: #333333;">Jie Zhang</a>, <a href="https://scholar.google.com/citations?user=5DPb-wcAAAAJ&hl=zh-CN&oi=ao" style="text-decoration: none;color: #333333;">Yuang Qi</a>, <a href="https://scholar.google.com/citations?user=eTCfl6cAAAAJ" style="text-decoration: none;color: #333333;">Weiming Zhang</a>, <a href="https://personal.ntu.edu.sg/tianwei.zhang/" style="text-decoration: none;color: #333333;">Tianwei Zhang</a>, <a href="http://zhangzhk.com/" style="text-decoration: none;color: #333333;">Zhikun Zhang</a>
      </div>
      <div class="publication-year">IEEE Transactions on Dependable and Secure Computing, 2025</div>
      <div style="font-size: 90%;">
      <a href="https://arxiv.org/pdf/2310.12214" target="_blank" style="text-decoration: none; color: #1f4b99">[Paper]</a>&nbsp;<a href="https://github.com/mengtong0110/InferDPT" target="_blank" style="text-decoration: none; color: #1f4b99">[Code]</a>
      <p style="color: #8c1515; display: inline;">
      [TL;DR: The first implementation of differential privacy in text generation of LLMs]
      </p>
      </div>
</div>


<h3 style="font-size: 1.1em;"> Selected Honors & Awards</h3>
<div class="publication-entry">
  <ul>  
  <li>
    ACM MM Outstanding Paper Award, <em>2026</em>
    </li>
    <li>
    ACM MM Oral Presentation, <em>2026</em>
    </li>
    <li>
    NAACL Oral Presentation, <em>2025</em>
    </li>
    <li>
    National Scholarship, <em>China</em>, <em>2025</em>
    </li>
    <li>
    Outstanding Graduates, <em>USTC</em>, <em>2024</em>
    </li>
    <li>
    Honors Bachelor from Gifted Student Program, <em>USTC</em>, <em>2024</em>
    </li>
    <li>
    2nd Prize in National University CTF Competition, <em>2023</em>
    </li>
    <li>
    2nd Prize in Strong Net CTF Competition, <i>2022</i>
    </li>
    <li>
    5th Place in Tencent International CTF Competition, <em>2022</em>
    </li>
  </ul>
</div>


<h3 style="font-size: 1.1em;"> Journal & Conference Reviewers</h3>
<div class="publication-entry">
  <ul>
    <li>
    IEEE Transactions on Image Processing (TIP)
    </li>
    <li>
    IEEE Transactions on Dependable and Secure Computing (TDSC)
    </li>
    <li>
    IEEE Transactions on Information Forensics and Security (TIFS)
    </li>
    <li>
    International Conference on Learning Representations (ICLR)
    </li>
    <li>
    IEEE Conference on Computer Vision and Pattern Recognition (CVPR)
    </li>
    <li>
    Association for Computational Linguistics (ACL)
    </li>
    <li>
    The AAAI Conference on Artificial Intelligence (AAAI)
    </li>
    <li>
    ACM Conference on Multimedia (ACM MM)
    </li>
    <li>
    AEC, ACM Conference on Computer and Communications Security (CCS) 
    </li>
  </ul>
</div>