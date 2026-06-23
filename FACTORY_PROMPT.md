# Loopy — build turn 1

## Product idea
Build a polished single-page Pomodoro timer web app: start/pause/reset, session counter, and a clean minimalist dark UI in plain HTML/CSS/JS.

## Brand (Nebius)
- **Product:** PomoFlow
- **Tagline:** Focus in flow
- Use in README, CLI, and user-facing copy.


## Build plan
Given the 5-turn budget, we will prioritize a ruthlessly minimal MVP, focusing on the core path and deferring polish. Here's a 6-step build plan:

1. **Define the core functionality**: Identify the essential features of the Pomodoro timer, including start, pause, reset, session counter, and a basic timer display. This will be the foundation of our minimal MVP. (Turn 1)
2. **Create the HTML structure**: Build a basic HTML structure for the Pomodoro timer, including the necessary elements for the timer display, buttons, and session counter. Use the research from [1] and [2] as a reference. (Turn 1)
3. **Implement the timer logic**: Write JavaScript code to handle the timer logic, including starting, pausing, and resetting the timer. Use the `setInterval` function to update the timer display. (Turn 2)
4. **Add basic styling**: Apply basic CSS styling to make the timer display and buttons visible and usable. Focus on a minimalist dark UI, using inspiration from [5], [6], and [7]. (Turn 2)
5. **Implement the session counter**: Add functionality to increment the session counter when the timer completes a cycle. Store the session count in a variable and display it on the page. (Turn 3)
6. **Test and refine**: Test the basic functionality of the Pomodoro timer and refine the code as needed. Ensure that the timer starts, pauses, and resets correctly, and that the session counter increments accurately. (Turns 4-5)

By the end of the 5-turn budget, we will have a minimal MVP of the Pomodoro timer with basic functionality, a simple dark UI, and a working session counter. This will provide a solid foundation for future development and polishing.

## Context (compressed)
## Tavily: Build a polished single-page Pomodoro timer web app: start/pause/reset, session counter, and a clean minimalist dark UI in plain HTML/CSS/JS.
**Synthesis:** A Pomodoro timer web app can be built with HTML, CSS, and JavaScript. It includes start, pause, reset buttons, a session counter, and a minimalist dark UI. The app follows the Pomodoro Technique for productivity.

### [1] Create a Pomodoro Timer App using HTML, CSS, and JavaScript - DEV Community
https://dev.to/nooriameer/how-to-create-a-pomodoro-timer-app-using-html-css-and-javascript-51i
`</head>
<body>
<div class="container">
<div class="timer-container">
<button id="pomodorobtn" class="active">Pomodoro</button>
<button id="shortbrkbtn">Shortbreak</button>
<button id="longbrkbtn">Long break</button>
</div>
<div class="pomdoro-count"></div>
<div class="progressbar">
<div class="progrsbar-inner">
<h2 class="progressbar-number">25:00</h2>
</div>
</div>
<div class="function-buttons">
<button id="startbtn">Start</button>
<button id="pausebtn">Pause</button>
<button id="resetbtn">Reset</button>
</div>
</div>
</body>
</html>`

index.css

Here is the CSS for the container and timer-container classes. [...] index.js

Add index.js file to the HTML file.

`<script src="index.js"></script>
</body>
</html>`

Create variables for all buttons, the progress bar, and the Pomodoro count section.

`const startBtn = document.querySelector("#startbtn");
const stopBtn = document.querySelector("#pausebtn");
const resetBtn = document.querySelector("#resetbtn");
const progressbar = document.querySelector(".progressbar");
const progressbarNumber = document.querySelector(".progressbar .progressbar-number");
const pomodoroBtn = document.getElementById("pomodorobtn");
const shortbrkBtn = docu

### [2] Building a Desktop app, Simple Pomodoro Timer in Pure HTML/CSS/JS
https://medium.com/@LeeviAlanen/building-a-desktoapp-simple-pomodoro-timer-in-pure-html-css-js-f2b5eeeff169
Subscribe

- [x] 

Remember me for faster sign in

 

Start / Pause / Reset Timer

 Each timer button is styled with a corresponding icon. The timer functionality includes:

   Starting the countdown.
   Pausing and resuming the timer.
   Resetting the Pomodoro count without affecting the ongoing timer.

Sounds

 Every user interaction with the app is accompanied by a soft click sound. When the timer reaches zero, a gentle alarm plays to signal the end of the Pomodoro session, indicating that it’s time to either take a break or resume work.

 All sounds are managed through the JavaScript Audio object.

Pomodoro Count with Local Storage [...] # Building a Desktop app, Simple Pomodoro Timer in Pure HTML/CSS/JS | by Leevi Alanen | Medium

Sitemap

Open in app

Sign up

Sign in

 followed by a short break — has been a popular approach for staying focused in today’s fast-paced, distraction-filled environment. After struggling to find a minimalist Pomodoro timer that was both functional and visually appealing, I decided to build my own.

## What I Built

I developed a lightweight web app: a Pomodoro timer built using vanilla JavaScript, HTML, and CSS. The app is simple, with no framework

### [3] How To Create Pomodoro Timer App Using HTML CSS And JavaScript
 timer 
 and 
 timer 
 timer 
 timer 
 timer 
 reset 
 timer 
 timer 
 start 
 timer 
 timer 
 HTML 
 start 
 and 
 timer 

### [4] Top 11 Pomodoro Timer Apps for 2026 - Reclaim.ai
https://reclaim.ai/blog/best-pomodoro-timer-apps
Their minimalist features are extremely easy to use, with advanced settings to customize your pomodoro intervals, auto-starting sessions, alert sounds, and even background audio to help you focus. You can even monitor your time remaining in the timer countdown right in your browser tab, or open a mini-window to keep the countdown visible to activate greater urgency in your work. This beautiful Pomorodo Timer is a free tool Reclaim.ai offers outside of its AI calendar app, but is even more powerful when you pair it with auto-scheduled focus time, AI time blocking for tasks, and distraction blocking through Slack status sync (pro tip: drop your Pomodoro Timer link in your focus time AI event to easily grab it every session). [...] | 6 | RoundPie (PomoDone) | Task-tool integration | Web, Desktop, Mobile | ✅ (Paid plans available) | Start Pomodoros directly from Asana, Trello, Jira, and more |
| 7 | Pomofocus | Ultra-light web access | Web | ✅ (Paid plans available) | Fast, no-sign-in timer with minimal task tracking |
| 8 | Focus Keeper | Visual goals & simplicity | iOS, Android | ✅ (Paid plans available) | Colorful timer wheel with streak tracking |
| 9 | Minimalist (Pomodoro + Tasks

### [5] Browse thousands of Minimal Dark UI images for design inspiration | Dribbble
https://dribbble.com/search/minimal-dark-ui



27. Dark UI elements for Enterprise web app admin ai code dark ui dashboard design design system development minimal product designer saas software ui designer ux ux designer web app web app design web app ux web application design
    View Dark UI elements for Enterprise web app

    Dark UI elements for Enterprise web app




28. Login screen - Dark UI web app admin code dark ui dashboard enterprise innovative it login minimal product designer saas software ui design ux ux designer web app web app design web app ui web app ux web application
    View Login screen - Dark UI web app

    Login screen - Dark UI web app





15. Crypto Liquidity Dashboard – Minimal Web3 UI blockchain ux clean crypto ui crypto dashboard crypto ux dark ui design defi ui ethereum ui figma dashboard liquidity pool app real time analytics staking dashboard token swap ui wallet connect web design web3 app ui web3 design


 

### [6] Best dark mode website designs? : r/web_design







No. Because it’s mine. Why would I want other people to have the same site as me that I worked really hard on to make my own and unique? People try to copy it or duplicate it. I have scrapers online and when I find someone that duplicated it I sue them and file a DMCA claim on their domain. I hate copy cats.















i like it, looks clean. [...] # Best dark mode website designs? : r/web_design







# Best dark mode website designs?

What in your opinion are the best dark modes implemented in live websites that you've seen?

I like Linear and Radix UI, looking for others.



### [7] UI Inspiration: 14 Elegant Interfaces Using Dark Background
https://tubikstudio.com/blog/ui-inspiration-14-elegant-interfaces-using-dark-background
### The diverse collection of UI designs for web and mobile that use the dark background: check how dark side of UI works in practice on websites and apps.


Share [...] designmicrointeractionsminimalismminimum viable productmobilemobile UImobile appmobile app brandingmobile applicationsmobile designmobile design inspirationmobile game designmobile navigation designmobile screensmobile typographymobile user interfacemodern web interfacesmoodboardmotionmotion designmotion design case studymotion design examplesmotion design processmotion design toolsmotion graphicsmusicnaturenavigationnegative spaceno codeno code for designersno code toolsnuxt developmentolympic gamesonboarding [...] Mobile and web interfaces with color schemes based on dark background have incredibly grown their presence for recent years. First of all, we can often come across this design trend in digital products based on visual content more than text. Dark colors used as a background are widely associated with prestige and elegance. They enhance the perception of images, make them feel deeper. The dark palette can make the interface less contrast, which means it’s more natural to observe in diff

### [8] 25 minimalist website design examples that inspire | Webflow Blog
https://webflow.com/blog/minimalist-design-examples
### 5. Color palettes

Minimalist websites stick to a narrow palette — usually muted tones with one or two bold accent colors. Pastels work well for backgrounds, while brighter hues are ideal for CTAs and other interactive elements. If you want to try for an ultra-refined look, you can even restrict your color palette to greyscale.

## Build your own minimalist web design

While minimalist websites may seem simple, they’re built on careful decisions, the smart use of space, and restraint. Great minimalist design balances form with function, stripping away the unnecessary while keeping the user experience instinctive and clear. [...] Read story







## Get started for free

Try Webflow for as long as you like with our free Starter plan. Purchase a paid Site plan to publish, host, and unlock additional features.





Try Webflow for as long as you like with our free Starter plan. Purchase a paid Site plan to publish, host, and unlock additional features. [...] 25 minimalist website examples
 Understanding minimalism in web design
 5 key elements of minimalist website design
 Build your own minimalist 

---

## Firecrawl deep research (via Composio)

### Building a Desktop app, Simple Pomodoro Timer in Pure HTML/CSS/JS | by Leevi Alanen | Medium

[Open in app](https://play.google.com/store/apps/details?id=com.medium.reader&referrer=utm_source%3DmobileNavBar&source=post_page---top_nav_layout_nav-----------------------------------------)


[Sign in](https://medium.com/m/signin?operation=login&redirect=https%3A%2F%2Fmedium.com%2F%40LeeviAlanen%2Fbuilding-a-desktoapp-simple-pomodoro-timer-in-pure-html-css-js-f2b5eeeff169&source=post_page---top_nav_layout_nav-----------------------global_nav------------------)


Get app




[Sign in](https://medium.com/m/signin?operation=login&redirect=https%3A%2F%2Fmedium.com%2F%40LeeviAlanen%2Fbuilding-a-desktoapp-simple-pomodoro-timer-in-pure-html-css-js-f2b5eeeff169&source=post_page---top_nav_layout_nav-----------------------global_nav------------------)


# Building a Desktop app, Simple Pomodoro Timer in Pure HTML/CSS/JS







[Listen](https://medium.com/m/signin?actionUrl=https%3A%2F%2Fmedium.com%2Fplans%3Fdimension%3Dpost_audio_button%26postId%3Df2b5eeeff169&operation=register&redirect=https%3A%2F%2Fmedium.com%2F%40LeeviAlanen%2Fbuilding-a-desktoapp-simple-pomodoro-timer-in-pure-html-css-js-f2b5eeeff169&source=---header_actions--f2b5eeeff169---------------------post_audio_button------------------)




The Pomodoro Technique — a productivity method that involves working for a set time (typically 25 minutes) followed by a short break — has been a popular approach for staying focused in today’s fast-

### Create a Pomodoro Timer App using HTML, CSS, and JavaScript - DEV Community
We will build the Pomodoro timer app using HTML, CSS, and JavaScript in this tutorial. Let's break down the HTML structure.


First, Create a container for Pomodoro timer components. Within the container, we have buttons for Pomodoro, short break, and long break timer modes. Create one section to display the Pomodoro count. We will address its functionality later in this tutorial. Create a progress bar and countdown timer section. After that, create a section for buttons for start, pause, and reset functions.

```

</head>
  <body>
    <div class="container">
      <div class="timer-container">
        <button id="pomodorobtn" class="active">Pomodoro</button>
        <button id="shortbrkbtn">Shortbreak</button>
        <button id="longbrkbtn">Long break</button>
      </div>
      <div class="pomdoro-count"></div>
      <div class="progressbar">
        <div class="progrsbar-inner">
          <h2 class="progressbar-number">25:00</h2>
        </div>
      </div>
      <div class="function-buttons">
        <button id="startbtn">Start</button>
        <button id="pausebtn">Pause</button>
        <button id="resetbtn">Reset</button>
      </div>
    </div>
 </body>
 </html>
```



Here is the CSS for the container and timer-container classes.

```

        background-color: #00003D;

.timer-container {
```


Apply CSS for timer mode buttons Pomodoro, short break, and long break. Add a **background-color** property for the **active** class this will apply to the currently active button Pomodoro mode.

```

.timer-container button {
        color: #ffffff;
        background-color: #f3486

### Top 11 Pomodoro Timer Apps for 2026 | Reclaim








[Log In](https://app.reclaim.ai/login)



[Get Started](https://app.reclaim.ai/signup)

[Get started](https://app.reclaim.ai/signup)



[![](https://cdn.prod.website-files.com/5e54069fdc18bcf4fed2cb53/5e54069fdc18bc276ed2cb98_Menu.svg)](https://reclaim.ai/blog/best-pomodoro-timer-apps#)




[Pricing](https://reclaim.ai/pricing) [Contact Sales](https://reclaim.ai/contact) [Log In](https://app.reclaim.ai/login) [Get Started](https://reclaim.ai/connect-calendar)




### Product

→](https://workspace.google.com/marketplace/app/ai_for_google_calendar_reclaimai/950518663892)

Set a Focus Time goal, and let AI defend time to get stuff done.](https://reclaim.ai/features/focus-time) [![](https://cdn.prod.website-files.com/67859049c02d67b2cfcceebf/67859049c02d67b2cfccf866_nav_sch_links_02.svg)\\


### How To Create Pomodoro Timer App Using HTML CSS And JavaScript - YouTube


We're sorry, but you do not have access to this page. That’s all we know.








[Sign in](https://accounts.google.com/ServiceLogin?service=youtube&uilel=3&passive=true&continue=https%3A%2F%2Fwww.youtube.com%2Fsignin%3Faction_handle_signin%3Dtrue%26app%3Ddesktop%26hl%3Den%26next%3Dhttps%253A%252F%252Fwww.youtube.com%252Fwatch%253Fv%253DsVSAklXy1uE&hl=en&ec=65620)

How To Create Pomodoro Timer App Using HTML CSS And JavaScript



## How To Create Pomodoro Timer App Using HTML CSS And JavaScript









Videos you watch may be added to the TV's watch history and influence TV recommendations. To avoid this, cancel and sign in to YouTube on your computer.









Web development tutorials for everyone. Free tutorials on AI, JavaScript, TypeScript, React, Next.js, Tailwind CSS, HTML, and CSS.

[HTML & CSS & JavaScript Tutorials\\












How To Create To-Do List App Using HTML CSS And JavaScript \| Task App In JavaScriptGreatStack1.4M views • 3 years agoLivePlaylist ()Mix (50+)](https://www.youtube.com/watch?v=G0jO8kUrg-I) [39:04\\
Create a Custom Pomodoro Timer with HTML, CSS and JavaScriptDevLab Tutorials6K views • 1 year agoLivePlaylist ()Mix (50+)](https://www.youtube.com/watch?v=ssm8udYdny0) [9:12\\
CSS ONLY Carousel? Learn ::scroll-button() in 9 MinutesCoding2GO145K views • 10 months agoLivePlaylist ()Mix (50+)](https://www.youtube.com/watch?v=gmI5nvzv170) [3:03:20\\
Abstract Black and White wa

### Browse thousands of Minimal Dark UI images for design inspiration | Dribbble
Get 20% (up to $100) off your first payment for design and development services on Dribbble! Use code WELCOME20 🎉





[Sign up](https://dribbble.com/signups/new) [Log in](https://dribbble.com/session/new)

# minimal dark ui

Unique minimal dark ui work, designs, illustrations, and graphic elements

- [clean](https://dribbble.com/search/clean)

[Popular](https://dribbble.com/search/minimal-dark-ui#)

- [Popular](https://dribbble.com/search/shots/popular?q=minimal-dark-ui)
- [New & Noteworthy](https://dribbble.com/search/shots/recent?q=minimal-dark-ui)

- [Discover](https://dribbble.com/search/shots/popular/?q=minimal-dark-ui "Discover")
- [Animation](https://dribbble.com/search/shots/popular/animation?q=minimal-dark-ui "Animation")
- [Branding](https://dribbble.com/search/shots/popular/branding?q=minimal-dark-ui "Branding")
- [Illustration](https://dribbble.com/search/shots/popular/illustration?q=minimal-dark-ui "Illustration")
- [Mobile](https://dribbble.com/search/shots/popular/mobile?q=minimal-dark-ui "Mobile")
- [Print](https://dribbble.com/search/shots/popular/print?q=minimal-dark-ui "Print")
- [Product Design](https://dribbble.com/search/shots/popular/product-design?q=minimal-dark-ui "Product Design")
- [Typography](https://dribbble.com/search/shots/popular/typography?q=minimal-dark-ui "Typography")
- [Web Design](https://dribbble.com/search/shots/popular/web-design?q=minimal-dark-ui "Web Design")

[Filters](https://dribbble.com/search/minimal-dark-ui#)

[Clear](https://dribbble.com/search/shots/filters?q=minimal-dark-ui) Tags

[Clear](https://dribbble.com/search/shots/filters?q=minimal-dark-ui) Color

- [#faddd1](https://dribbble.com/search/minimal-dark-ui?color=faddd1)
- [#fad3d1](https://dribbble.com/search/minimal-dark-ui?color=fad3d1)
- [#fad1e6](https://dribbble.com/search/minimal-dark-ui?color=fad1e6)
- [#e5d1fa](https://dribbble.com/search/minimal-dark-ui?color=e5d1fa)
- [#d4d1fa](https://dribbble.com/search/minimal-dark-ui?color=d4d1fa)
- [#d1e3fa](https://dribbble.com/search/minimal-dark-ui?color=d1e3fa)
- [#d1f3fa](https://dribbble.com/searc

---

## Github
Connected via Composio - account ready.

---

## Linear
Connected via Composio - account ready.

---

## Firecrawl
Connected via Composio - account ready.

---

## Gmail
Connected via Composio - account ready.

---

## Plan
Given the 5-turn budget, we will prioritize a ruthlessly minimal MVP, focusing on the core path and deferring polish. Here's a 6-step build plan:

1. **Define the core functionality**: Identify the essential features of the Pomodoro timer, including start, pause, reset, session counter, and a basic timer display. This will be the foundation of our minimal MVP. (Turn 1)
2. **Create the HTML structure**: Build a basic HTML structure for the Pomodoro timer, including the necessary elements for the timer display, buttons, and session counter. Use the research from [1] and [2] as a reference. (Turn 1)
3. **Implement the timer logic**: Write JavaScript code to handle the timer logic, including starting, pausing, and resetting the timer. Use the `setInterval` function to update the timer display. (Turn 2)
4. **Add basic styling**: Apply basic CSS styling to make the timer display and buttons visible and usable. Focus on a minimalist dark UI, using inspiration from [5], [6], and [7]. (Turn 2)
5. **Implement the session counter**: Add functionality to increment the session counter when the timer completes a cycle. Store the session count in a variable and display it on the page. (Turn 3)
6. **Test and refine**: Test the basic functionality of the Pomodoro timer and refine the code as needed. Ensure that the timer starts, pauses, and resets correctly, and that the session counter increments accurately. (Turns 4-5)

By the end of the 5-turn budget, we will have a minimal MVP of the Pomodoro timer with basic functionality, a simple dark UI, and a working session counter. This will provide a solid foundation for future development and polishing.

---

## Product brand (Nebius)
- **Product name:** PomoFlow
- **Tagline:** Focus in flow
- **GitHub repo slug:** flowit
- Use this brand in README, CLI name, package metadata, and user-facing copy.

---

## Project tracking (Composio)
**Linear project:** https://linear.app/dihsign/project/pomoflow-app-05390e2e1ae8
**GitHub repo:** https://github.com/arjunkshah/flowit

---

## Factory skills (reuse across projects)
# Loopy factory skills

Patterns that work across projects:

- Scaffold with README, tests, and a single clear entrypoint before features.
- Push all source files each turn — not just markdown logs.
- Prefer small, shippable increments mapped to Linear plan steps.
- When tests fail, fix the named test before adding features.
- Browser QA errors are blocking until resolved or explicitly waived.

---

## Project skills
# Project skills

Agent-maintained conventions for this repo (update as you learn):

- **Stack:** (fill on turn 1)
- **Test command:** `pytest` or `npm test`
- **Run command:** (fill when known)
- **Deploy:** (fill when known)

---

## Product brand (Nebius)
- **Product name:** PomoFlow
- **Tagline:** Focus in flow
- **GitHub repo slug:** flowit
- Use this brand in README, CLI name, package metadata, and user-facing copy.

---

## Project tracking (Composio)
**Linear project:** https://linear.app/dihsign/project/pomoflow-app-05390e2e1ae8
**GitHub repo:** https://github.com/arjunkshah/flowit

## GitHub & Composio (sponsor stack)
- **GitHub repo:** https://github.com/arjunkshah/flowit
  - Commit and push all code each turn (`git add -A && commit && push`).
- **Linear project:** https://linear.app/dihsign/project/pomoflow-app-05390e2e1ae8

## Instructions
- Scaffold MVP. Include README + tests.
- Push all source code to GitHub — not just markdown.
- Make the project deployable on Vercel production. Include the required Vercel entrypoint/config.
- Nebius routes later turns — research will not repeat unless explicitly refreshed.

Build now.
