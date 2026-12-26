# 💼 Professional Experience

<style>
#work-section details {
  margin-bottom: 1em;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
  border: 1px solid #e8e8e8;
  transition: box-shadow 0.3s;
}
#work-section details:hover {
  box-shadow: 0 4px 16px rgba(0,0,0,0.10);
}
#work-section details[open] {
  box-shadow: 0 4px 16px rgba(0,0,0,0.10);
}

#work-section summary {
  padding: 0.9em 1.2em;
  cursor: pointer;
  font-size: 1.1em;
  font-weight: 600;
  color: #1a1a1a;
  background: linear-gradient(135deg, #fff8f0 0%, #fff3e6 100%);
  user-select: none;
  display: flex;
  align-items: center;
  gap: 0.5em;
  list-style: none;
  transition: background 0.2s;
}
#work-section summary::-webkit-details-marker { display: none; }
#work-section summary::before {
  content: "▶";
  font-size: 0.7em;
  color: #FF9800;
  transition: transform 0.25s;
  display: inline-block;
}
#work-section details[open] > summary::before {
  transform: rotate(90deg);
}
#work-section summary:hover {
  background: linear-gradient(135deg, #fff3e6 0%, #ffe8cc 100%);
}

#work-section .badge-count {
  font-size: 0.75em;
  font-weight: 500;
  color: #fff;
  background: #FF9800;
  padding: 2px 9px;
  border-radius: 12px;
  margin-left: auto;
}

#work-section .exp-item {
  padding: 1.2em 1.5em;
  border-bottom: 1px solid #f0f0f0;
  transition: background 0.15s;
}
#work-section .exp-item:last-child { border-bottom: none; }
#work-section .exp-item:hover { background: #fffcf8; }

#work-section .company-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 0.5em;
}
#work-section .company-header img {
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}
#work-section .company-name {
  font-size: 1.1em;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0;
}
#work-section .position-info {
  color: #555;
  font-size: 0.95em;
  margin: 0.3em 0;
  font-style: italic;
}
#work-section .location {
  color: #666;
  font-size: 0.9em;
  margin: 0;
}

#work-section .exp-details {
  margin-top: 0.8em;
  padding-left: 0;
  list-style-type: none;
}
#work-section .exp-details > li {
  margin-bottom: 0.5em;
  line-height: 1.7;
  color: #444;
  padding-left: 1.2em;
  position: relative;
}
#work-section .exp-details > li::before {
  content: "•";
  color: #FF9800;
  font-weight: bold;
  position: absolute;
  left: 0;
}

#work-section a {
  color: #2196F3;
  text-decoration: none;
  transition: color 0.2s;
}
#work-section a:hover {
  color: #1976D2;
  text-decoration: underline;
}
</style>

<div id="work-section">

<details open>
<summary>🎓 Academic Experience <span class="badge-count">2</span></summary>

<div class="exp-item">
<div class="company-header">
  <img src="/images/xmu_logo.jpeg" alt="Xiamen University logo" width="60" loading="lazy"/>
  <div>
    <p class="company-name"><a href="/docs/wiserclub.png">Xiamen University WISER Club</a></p>
    <p class="position-info">Academic Community Member, Data Mining Group</p>
    <p class="location">📍 Xiamen · Aug 2021 - July 2022</p>
  </div>
</div>
<ul class="exp-details">
  <li>Designed and delivered data mining courses on clustering and Transformers, and mentored undergraduate machine learning projects. <a href="https://mp.weixin.qq.com/s/sqF3p69kdTF8KmdRhfEEMw">Campus feature</a>.</li>
</ul>
</div>

<div class="exp-item">
<div class="company-header">
  <img src="/images/xmu_logo.jpeg" alt="Xiamen University logo" width="60" loading="lazy"/>
  <div>
    <p class="company-name"><a href="/docs/wise研助.png">Wang Yanan Institute for Studies in Economics, Xiamen University</a></p>
    <p class="position-info">Research Assistant, Econometrics</p>
    <p class="location">📍 Xiamen · Aug 2020 - Dec 2021</p>
  </div>
</div>
<ul class="exp-details">
  <li>Assisted Jiong Zhu with land economic statistics research, using satellite imagery and visual features to study homesteads and land-use change.</li>
</ul>
</div>

</details>

</div>
