<div align="center">

# 王兆星 · Zhaoxing Wang

### 星地融合网络 · 高铁通信 · 图强化学习调度

[![星地融合网络](https://img.shields.io/badge/%E6%98%9F%E5%9C%B0%E8%9E%8D%E5%90%88%E7%BD%91%E7%BB%9C-1d2bd8?style=for-the-badge)](https://www.zhaoxingwang.cn/#route) 
[![高铁通信](https://img.shields.io/badge/%E9%AB%98%E9%93%81%E9%80%9A%E4%BF%A1-111827?style=for-the-badge)](https://www.zhaoxingwang.cn/#route) 
[![图神经网络](https://img.shields.io/badge/%E5%9B%BE%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C-1f2937?style=for-the-badge)](https://www.zhaoxingwang.cn/#jsmto) 
[![深度强化学习](https://img.shields.io/badge/%E6%B7%B1%E5%BA%A6%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0-374151?style=for-the-badge)](https://www.zhaoxingwang.cn/#prob)

> 西安科技大学计算机科学与技术硕士研究生，导师为张婧老师（西安科技大学）与张尧老师（西北工业大学）。  
> 研究卫星辅助高铁网络的上行混合业务调度：哪些业务可以等、等多久，以及在信息不完整时如何联合决策。

**学术主页：[www.zhaoxingwang.cn](https://www.zhaoxingwang.cn)**　页面上的问答框可以直接提问论文内容

</div>

---

## ✦ 研究工作

高铁上行同时承载需要即时送达的实时业务，以及可在容忍窗口内推迟的 HVFT 业务。在统一建模的基础上，研究分为三个并列的子问题，并延伸到后续计划。

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://www.zhaoxingwang.cn/#prob">WIPPO</a></h3>
      <p><img src="https://img.shields.io/badge/IEEE_TMC-%E5%9C%A8%E5%AE%A1-1d2bd8?style=flat-square" alt="IEEE TMC 在审" /></p>
      <p>面向卫星辅助高铁网络混合业务调度的 Whittle 启发式近端策略优化（重点工作）。</p>
      <ul>
        <li>为可推迟的大流量柔性时限（HVFT）业务引入基于 Whittle 指数思想的<b>释放紧迫度先验</b>，决定“现在发还是再等等”</li>
        <li>与图强化学习结合，联合决定路径选择、功率分配与业务释放</li>
        <li>总体平均服务时延 <b>0.0966 s</b>，P95 服务时延 <b>0.2264 s</b>，较 NCMGNN–PPO 分别降低 <b>36.4%</b> 和 <b>58.9%</b></li>
        <li>20–80 用户的跨规模测试中，平均时延比全部基线低 <b>25.7%</b> 以上</li>
      </ul>
      <p><code>Whittle Index</code> <code>PPO</code> <code>GNN</code> <code>混合业务</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://www.zhaoxingwang.cn/#jsmto">JSMTO</a></h3>
      <p><img src="https://img.shields.io/badge/China_Communications-%E5%BD%95%E7%94%A8-0f766e?style=flat-square" alt="China Communications 录用" /></p>
      <p><i>Robust PPO Scheduling with Gain Aware Graph Attention Networks for Mixed Traffic Offloading in Satellite Assisted HSR Systems</i></p>
      <ul>
        <li>刻画每个用户<b>当下的传输机会</b>：车地链路之间的干扰与链路增益</li>
        <li>以干扰感知的图表示作为共享 PPO 调度器的输入</li>
        <li>面向实时业务与 HVFT 业务混合的上行流量卸载</li>
      </ul>
      <p><code>Graph Attention</code> <code>PPO</code> <code>流量卸载</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://www.zhaoxingwang.cn/#tappo">TAPPO</a></h3>
      <p><img src="https://img.shields.io/badge/Timeliness--Aware_PPO-%E5%9C%A8%E7%A0%94-6b7280?style=flat-square" alt="在研" /></p>
      <p>决策时刻的信道信息会过时：调度要管未来一整秒，而信道在这一秒内会变。</p>
      <ul>
        <li>结合列车自身的历史观测与前方中继在同一位置留下的记录</li>
        <li>学会在不同情况下各自该信多少</li>
        <li>核心问题：下一秒谁占用有限的卫星子信道</li>
      </ul>
      <p><code>信息时效</code> <code>PPO</code> <code>卫星子信道</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://www.zhaoxingwang.cn/#plan">后续计划</a></h3>
      <p><img src="https://img.shields.io/badge/%E6%9E%84%E6%80%9D%E4%B8%AD-9ca3af?style=flat-square" alt="构思中" /></p>
      <p>把“可推迟业务的释放紧迫度”和“不完整信息下的联合决策”带到更大尺度的星地融合网络。</p>
      <ul>
        <li>低轨星座中星上计算与遥感任务数据的联合调度</li>
        <li>源卫星分布式决策，借助沿路径的少量信令进行协调</li>
        <li>高铁场景的延伸：卫星切换、多星链路与正交接入</li>
      </ul>
      <p><code>LEO</code> <code>星上计算</code> <code>分布式调度</code></p>
    </td>
  </tr>
</table>

---

## ✦ 软件项目

<table>
  <tr>
    <td valign="top">
      <h3>CiteAxis · 引文轴</h3>
      <p><img src="https://img.shields.io/badge/%E6%A1%8C%E9%9D%A2%E7%A7%91%E7%A0%94%E5%B7%A5%E5%85%B7-Windows%20%E8%AF%95%E7%94%A8%E7%89%88-1d2bd8?style=flat-square" alt="桌面科研工具 Windows 试用版" /></p>
      <p>把管理文献、精读原文和撰写论文放在同一个窗口里的桌面软件，以本地文库为中心，日常阅读不需要网络或账号。与 AI 编程工具协作开发。</p>
      <ul>
        <li><b>文献与阅读</b>：管理 PDF、BibTeX、RIS 等文献，划词翻译；高亮和批注写入 PDF 副本，另存后可用其他阅读器查看，导入的原件保持不变</li>
        <li><b>LaTeX 写作</b>：编辑多文件项目，用本机 TeX 编译并预览，双击预览中的正文可定位到对应源码</li>
        <li><b>Overleaf 协作</b>：通过官方 Git 集成同步，修改不重叠时三方合并，有冲突时由用户逐项选择</li>
        <li><b>AI 写作辅助</b>：精读论文写法，起草和改写摘要与引言；可接入 DeepSeek、OpenAI 或本机模型，候选稿经用户核对后才写入正文</li>
      </ul>
      <p><code>Go</code> <code>JavaScript</code> <code>PDF.js</code> <code>CodeMirror</code> <code>SyncTeX</code> <code>Git</code></p>
    </td>
  </tr>
</table>

---

## ✦ 研究兴趣与主线

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>研究兴趣</h4>
      <ul>
        <li>星地融合网络与高速铁路通信</li>
        <li>混合业务调度与流量卸载</li>
        <li>图神经网络与深度强化学习</li>
        <li>结构化先验、时间信用分配与信息时效</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>三个子问题</h4>
      <ul>
        <li><b>传输机会</b>：每个用户当下能传多少（JSMTO）</li>
        <li><b>释放紧迫度</b>：可推迟业务什么时候发（WIPPO）</li>
        <li><b>信息时效</b>：过时的信道信息还能信多少（TAPPO）</li>
      </ul>
    </td>
  </tr>
</table>

---

## ✦ 论文

- J. Zhang, **Z. Wang**, Y. Zhang, B. Guo. Whittle-Informed Proximal Policy Optimization for Mixed-Traffic Scheduling in Satellite-Assisted High-Speed Railway Networks. *IEEE Transactions on Mobile Computing*, under review.
- J. Zhang, **Z. Wang**, Y. Zhang, H. Li. Robust PPO Scheduling with Gain Aware Graph Attention Networks for Mixed Traffic Offloading in Satellite Assisted HSR Systems. *China Communications*, accepted.
- 张婧, **王兆星**（通信作者）, 李洪安, 许宇光. 卫星辅助高铁网络混合业务流量卸载方法. *西安科技大学学报*, 录用.

---

<div align="center">

### 技能与工具

**科研与算法**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) 
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) 
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) 
![Stable-Baselines3](https://img.shields.io/badge/Stable--Baselines3-4B5563?style=flat-square) 
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**软件开发（CiteAxis 所用）**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) 
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) 
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) 
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) 
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white) 
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>
