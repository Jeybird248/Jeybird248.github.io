---
layout: about
title: about
permalink: /
selected_papers: true
news: true

profile:
  align: right
  image: yeonj.jpg
  image_circular: false # crops the image to make it circular

social: true # includes social icons at the bottom of the page
---

<style>
  .reading-tooltip {
    position: relative;
    display: inline-block;
    border-bottom: 1px dashed var(--global-text-color);
    cursor: help;
  }
  .reading-tooltip .reading-bubble {
    visibility: hidden;
    opacity: 0;
    transition: opacity 0.18s ease-out;
    background-color: var(--global-bg-color);
    color: var(--global-text-color);
    border: 1px solid var(--global-divider-color);
    border-radius: 8px;
    padding: 0.7rem 0.9rem;
    position: absolute;
    z-index: 1000;
    bottom: 130%;
    left: 50%;
    transform: translateX(-50%);
    width: max-content;
    max-width: 320px;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.12);
    font-size: 0.88rem;
    line-height: 1.45;
    text-align: left;
    white-space: normal;
  }
  .reading-tooltip .reading-bubble::after {
    content: "";
    position: absolute;
    top: 100%;
    left: 50%;
    margin-left: -7px;
    border-width: 7px;
    border-style: solid;
    border-color: var(--global-divider-color) transparent transparent transparent;
  }
  .reading-tooltip:hover .reading-bubble,
  .reading-tooltip:focus .reading-bubble {
    visibility: visible;
    opacity: 1;
  }
  .reading-bubble em {
    color: var(--global-theme-color);
    font-style: normal;
    font-weight: 600;
  }
  .reading-bubble .reading-meta {
    display: block;
    margin-top: 0.4rem;
    font-size: 0.78rem;
    color: var(--global-text-color-light, #888);
  }
  .working-with-me {
    margin: 1.5rem 0 2.5rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 10px;
    padding: 0 1.1rem;
    overflow: hidden;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }
  .working-with-me:hover,
  .working-with-me[open] {
    border-color: var(--global-theme-color);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
  }
  .working-with-me[open] {
    padding-bottom: 1.1rem;
  }
  .working-with-me summary {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin: 0 -1.1rem;
    padding: 0.8rem 1.1rem;
    cursor: pointer;
    font-weight: 600;
    color: var(--global-theme-color);
    list-style: none; /* hides the default triangle */
  }
  .working-with-me summary::-webkit-details-marker {
    display: none;
  }
  .working-with-me summary::after {
    content: "";
    width: 0.5rem;
    height: 0.5rem;
    margin-right: 0.2rem;
    border-right: 2px solid currentColor;
    border-bottom: 2px solid currentColor;
    transform: translateY(-2px) rotate(45deg);
    transition: transform 0.2s ease;
  }
  .working-with-me[open] summary::after {
    transform: translateY(2px) rotate(225deg);
  }
  .working-with-me[open] summary {
    border-bottom: 1px solid var(--global-divider-color);
  }
  .working-with-me summary:focus-visible {
    outline: 2px solid var(--global-theme-color);
    outline-offset: -4px;
    border-radius: 10px;
  }
  .working-with-me p {
    margin: 0.7rem 0 0;
  }
  .working-with-me ul {
    margin: 0.5rem 0 0;
  }
  .working-with-me li + li {
    margin-top: 0.5rem;
  }
</style>

Oh, hey there! I'm Jehyeok Yeon, a PhD student at the Max Planck Institute for Intelligent Systems and the ELLIS Institute Tübingen, advised by [Maksym Andriushchenko](https://www.andriushchenko.me/), with a focus on building intelligent systems that are both technically robust and socially responsible. I'm also currently a Research Fellow at Anthropic. Before that, I was at the University of Illinois Urbana-Champaign, where I was advised by [Professor Gagandeep Singh](https://ggndpsngh.github.io/) at the FOCAL Lab.

My current research focuses on scalable oversight and "superalignment". As AI models become more capable, I believe it's more important than ever to be able to continue evaluating and analyzing these models, even if the models become smarter than us. This could mean creating more difficult tasks with no ground truth answer, finding scalable ways to control and interpret models, or reverse-engineering their internal representations to guarantee their hidden objectives match our instructions.

Outside of research, I care a lot about writing, both creative and academic, and how it shapes the way we think. I spend a lot of time walking and thinking through ideas, and I try to catch theatre performances whenever I can. There's something powerful about live storytelling that reminds me why I study intelligence in the first place. When I'm not writing or watching something live, I'm usually <span class="reading-tooltip" tabindex="0">reading something<span class="reading-bubble"><em>Moby Dick</em> &mdash; Herman Melville<span class="reading-meta">currently on my nightstand</span></span></span>.

The fastest way to reach me is through `tommy8289@gmail.com`. Feel free to reach out if you have any interesting ideas to throw around!

<details class="working-with-me">
  <summary>Working with me</summary>
  <p>I'm normally quite busy, but I believe time is something you make, not something you have. If I find a project interesting enough, I'll make time for it.</p>
  <p>My current interest is in monitoring, especially what we can do as chain-of-thought (CoT) monitoring becomes less and less reliable. Lately, I'm also interested in measurement science and what we can do to continue or improve evaluations. That said, my interests are quite wide, so if you think you have something cool, feel free to reach out and I can see what I can do to help. I'm open to both mentoring or collaborations, as long as the expected workload and my role in the project are clearly laid out.</p>
  <p>A few things that make it much easier for me to respond to you:</p>
  <ul>
    <li><strong>Don't use AI to write your message.</strong> It doesn't have to be long, and it can be casual. But if it reads as AI-written, there's a high chance it gets filtered out before it even reaches me.</li>
    <li><strong>Have your own funding.</strong> I know this is easier said than done, but a lot of places are willing to support safety-relevant research, like <a href="https://bluedot.org/grants/rapid">BlueDot's Rapid Grants</a>, the <a href="https://funds.effectivealtruism.org/funds/transformative-ai">Transformative AI Fund</a>, <a href="https://manifund.org/funds">Manifund</a>, and <a href="https://coefficientgiving.org/funds">Coefficient Giving</a>. Manifund also keeps a <a href="https://manifund.org/ais-funder-bulletin">list of AI safety funders</a>. In some rare cases there's some strings I can pull on my end as well, but this removes a lot of the logistics.</li>
    <li><strong>Give me the theory of change.</strong> In a lot of safety research, I think the "so what" matters more than pure technical complexity. It should be clear from one or two sentences why this project going well would be good for humanity and help reduce existential risk and whatnot. Along the same line, in most cases, I'm not going to be too interested in capabilities research.</li>
    <li><strong>Please stop asking me how to get into [X] (a PhD program, a fellowship, a lab).</strong> I don't really know how I got in myself, and in most cases I don't know your profile, and your circumstances will be very different from mine. I'm not the right person to ask: there's often little I can say beyond what you can get from asking an LLM, and thus little reason for me to take the time. What I can help with is something like "I got into [X], what did you think of it?"</li>
  </ul>
</details>
