<div align="center">

<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/assets/banner.svg" alt="Tushar Joshi, Mechatronics and Automation at VIT Chennai" width="100%" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tushar_Joshi-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0a0e1a)](https://www.linkedin.com/in/tushar-joshi-05b572438/)
[![Email](https://img.shields.io/badge/Email-Get_in_touch-ea4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0a0e1a)](mailto:tushar.joshi2026@vitstudent.ac.in)
![Open to](https://img.shields.io/badge/Open_to-Internships-ffb347?style=for-the-badge&labelColor=0a0e1a)
![Profile views](https://komarev.com/ghpvc/?username=Tushar2602331&style=for-the-badge&color=ffb347&label=Profile+views&labelColor=0a0e1a)

</div>

<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/assets/divider.svg" width="100%" alt="" />

## About me

```js
const tushar = {
  studying: "B.Tech Mechatronics and Automation, year 1, VIT Chennai",
  flagship: "SIR Epidemic Simulator, an RK4 solver running live in the browser",
  buildsWith: ["Arduino", "ESP32", "Python", "JavaScript", "MATLAB"],
  learning: ["embedded systems", "control theory", "full-stack web"],
  hackathon: "led a team of 4 through my first one",
  lookingFor: "internships where hardware meets software",
};
```

## Flagship project: SIR Epidemic Simulator

I derived the maths by hand, wrote the numerical solver, built the interface, and deployed it, all by myself. Change the infection rate, add vaccination or switch to SEIR, and the whole epidemic curve redraws instantly.

<div align="center">

<a href="https://sir-epidemic-model.vercel.app/"><img src="https://img.shields.io/badge/Launch-live_demo-ffb347?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0a0e1a" alt="Launch the live demo" /></a>

<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/assets/sir-curve.svg" alt="SIR curves for R0 = 4: susceptible falls, infected peaks near day 50, recovered rises" width="100%" />

</div>

| What I tested | What came out |
|:--|:--|
| Baseline, R₀ = 4 | Peak of about 403,300 infected on day 50, within 0.1% of the closed-form formula |
| Halve contacts (β 0.4 to 0.2) | Peak down about 62% and pushed back almost three months |
| Vaccinate 75% | No outbreak, matching the herd-immunity threshold 1 − 1/R₀ |
| Add incubation (SEIR) | Peak moves from day 50 to day 108 and shrinks |

**Under the hood:** three nonlinear ODEs, a fourth-order Runge-Kutta solver written for the browser and cross-checked against MATLAB `ode45`, and a live accuracy check (S + I + R = N holds to about 1e-9 people). Everything runs client-side as a static site on Vercel.

<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/assets/divider.svg" width="100%" alt="" />

## Tech stack

<table>
<tr>
<td width="22%" valign="top"><b>Embedded and hardware</b></td>
<td>
<img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino" />
<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32" />
<img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/Sensors_and_actuators-2d3748?style=for-the-badge" alt="Sensors and actuators" />
<img src="https://img.shields.io/badge/IoT-2d3748?style=for-the-badge" alt="IoT" />
</td>
</tr>
<tr>
<td valign="top"><b>Modelling and maths</b></td>
<td>
<img src="https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" alt="MATLAB" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/ODE_modelling-2d3748?style=for-the-badge" alt="ODE modelling" />
<img src="https://img.shields.io/badge/Numerical_methods_(RK4)-2d3748?style=for-the-badge" alt="Numerical methods, RK4" />
</td>
</tr>
<tr>
<td valign="top"><b>Web and backend</b></td>
<td>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
<img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
</td>
</tr>
<tr>
<td valign="top"><b>Data and deployment</b></td>
<td>
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
<img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</td>
</tr>
<tr>
<td valign="top"><b>Tools</b></td>
<td>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/assets/divider.svg" width="100%" alt="" />

## More projects

<table>
<tr>
<td width="50%" valign="top">

### 💧 Water Leakage Detection System

An ESP32 reads two flow sensors along a pump-fed pipe. If the second sensor reports less flow than the first, it flags a leak, sounds a buzzer and trips a relay to stop the pump. Live readings show on an LCD.

<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32" /> <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" /> <img src="https://img.shields.io/badge/IoT-2d3748?style=flat-square" alt="IoT" />

<!-- add repo link: 🔗 https://github.com/Tushar2602331/REPO-NAME -->
</td>
<td width="50%" valign="top">

### 📈 Sensor Telemetry Dashboard

Temperature, humidity and distance readings on a live dashboard. It started as Flask and SQLite, then became a web app with Supabase email login, row-level security and a Vercel deployment.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" /> <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" /> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />

<!-- add repo link: 🔗 https://github.com/Tushar2602331/REPO-NAME -->
</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📡 Arduino Robotic Radar

A servo sweeps an ultrasonic sensor across the room. A tri-colour LED and buzzer escalate as something gets closer: green is safe, yellow is caution, red with a beep means too close.

<img src="https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white" alt="Arduino" /> <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" /> <img src="https://img.shields.io/badge/Servo_and_ultrasonic-2d3748?style=flat-square" alt="Servo and ultrasonic" />

<!-- add repo link: 🔗 https://github.com/Tushar2602331/REPO-NAME -->
</td>
<td width="50%" valign="top">

### 🎮 Memory and Navigation Game

A target flashes on an 8×8 LED matrix and vanishes. The player steers a ball LED with a joystick back to the remembered cell and clicks to submit. Right answer: three beeps. Wrong answer: a big "L".

<img src="https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white" alt="Arduino" /> <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" /> <img src="https://img.shields.io/badge/LED_matrix_and_joystick-2d3748?style=flat-square" alt="LED matrix and joystick" />

<!-- add repo link: 🔗 https://github.com/Tushar2602331/REPO-NAME -->
</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🅿️ Intelligent Parking System

ESP32 boards sense free slots with ultrasonic sensors and open a servo gate. A FastAPI backend and web dashboard handle slot allocation and release.

<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />

<!-- add repo link: 🔗 https://github.com/Tushar2602331/REPO-NAME -->
</td>
<td width="50%" valign="top">

### 🧭 ScholarSphere

A gamified, adaptive learning platform with AI-generated questions, built in 48 hours at my first hackathon where I led a team of four.

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" /> <img src="https://img.shields.io/badge/Google_AI_Studio-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google AI Studio" />

<!-- add repo link: 🔗 https://github.com/Tushar2602331/REPO-NAME -->
</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/assets/divider.svg" width="100%" alt="" />

## GitHub activity

<div align="center">

<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/profile-summary-card-output/tokyonight/0-profile-details.svg" alt="GitHub profile details" width="49%" />
<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/profile-summary-card-output/tokyonight/3-stats.svg" alt="GitHub stats" width="49%" />
<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/profile-summary-card-output/tokyonight/1-repos-per-language.svg" alt="Repositories per language" width="49%" />
<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Most used languages in commits" width="49%" />

</div>

## Contribution snake

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/output/github-contribution-grid-snake.svg" />
  <img alt="A snake eating through my contribution graph" src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/output/github-contribution-grid-snake.svg" width="100%" />
</picture>
</div>

<img src="https://raw.githubusercontent.com/Tushar2602331/Tushar2602331/main/assets/divider.svg" width="100%" alt="" />

<div align="center">

If you have a hardware idea that needs software, or the other way round, I'd like to hear it.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Say_hello-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0a0e1a)](https://www.linkedin.com/in/tushar-joshi-05b572438/)
[![Email](https://img.shields.io/badge/Email-Write_to_me-ea4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0a0e1a)](mailto:tushar.joshi2026@vitstudent.ac.in)

</div>
