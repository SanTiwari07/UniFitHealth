<p align="center">
  <img src="docs/images/banner.webp" width="100%" alt="UniFit Health, shown on three phones: the week's calories, today's summary and the week's steps">
</p>

<h1 align="center">UniFit Health</h1>

<p align="center">
  <strong>Food, water, steps, workouts and aches, in one app made for college students.</strong><br>
  Answer six quick questions, get daily targets, then track your day against them.
</p>

<p align="center">
  <a href="https://unifit-health.vercel.app"><img src="https://img.shields.io/badge/Live_app-28b34b?style=for-the-badge&logo=vercel&logoColor=white" alt="Live app"></a>
  <a href="https://youtu.be/z8RV4mwszMc"><img src="https://img.shields.io/badge/Full_demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Full demo"></a>
  <a href="https://www.youtube.com/shorts/ZnHrg56Uiic"><img src="https://img.shields.io/badge/Watch_the_Short-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch the Short"></a>
</p>

Breakfast was skipped, lunch was whatever the canteen had, and your back hurts from six hours at a laptop. Most trackers want you to type all of that in. UniFit Health was my try at something a student would actually use: take a photo of the plate, tap once for a glass of water, describe the ache, and get on with the day.

<p align="center">
  <a href="https://youtu.be/z8RV4mwszMc"><img src="docs/images/watch-demo.webp" width="100%" alt="Play the full UniFit Health demo on YouTube, 4 minutes"></a>
</p>

## How a day works

<table>
  <tr>
    <td width="33%" valign="top"><img src="docs/images/goal.webp" alt="Goal question with four choices: lose weight, maintain weight, gain muscle, gain weight"><br><strong>1. Say who you are.</strong> Weight, height, goal, target weight, diet and how much you move.</td>
    <td width="33%" valign="top"><img src="docs/images/plan.webp" alt="Plan screen with targets of 2200 calories, 2.5 litres of water, 100 grams of protein and 8,000 steps"><br><strong>2. Get your targets.</strong> Calories, water, protein and steps for each day.</td>
    <td width="33%" valign="top"><img src="docs/images/dashboard.webp" alt="Today's summary with cards for calories, steps, hydration and activity"><br><strong>3. See your day.</strong> One screen for everything. Tap a card for its details.</td>
  </tr>
</table>

## What you can track

<table>
  <tr>
    <td width="25%" valign="top"><img src="docs/images/mealscan.webp" alt="MealScan screen asking for a photo of a meal, with a second tab for a menu or fridge"><br><strong>Food.</strong> Photograph a meal for its calories and macros, or a menu or fridge for what to pick.</td>
    <td width="25%" valign="top"><img src="docs/images/water.webp" alt="A water bottle filled to 50 percent, with buttons for 100, 150 and 250 ml"><br><strong>Water.</strong> Tap a size and the bottle fills towards your goal.</td>
    <td width="25%" valign="top"><img src="docs/images/workout.webp" alt="Choose Activity screen with running, cycling, gym, walking, yoga and swimming"><br><strong>Workouts.</strong> Pick one of nine activities, start the timer and save the session.</td>
    <td width="25%" valign="top"><img src="docs/images/painscan.webp" alt="PainScan screen with a body outline, a box to describe the pain and an optional photo"><br><strong>Aches.</strong> Describe the pain, add a photo if you like, and get stretches and a clear "see a doctor" when needed.</td>
  </tr>
</table>

Calories, water, steps and workouts each have a history screen, and the whole app has a dark mode.

## Good to know

- **The live app has no AI key.** You can look around, log water and time a workout there. MealScan and PainScan need a Gemini key to answer, and the plan falls back to fixed starter targets. The screenshots on this page were taken the same way.
- **It starts with sample data.** The steps, meals, workouts and past days you see first are examples. There is no step counter, and running distance is worked out from time, not GPS.
- **Nothing is saved.** There are no accounts. Refresh the page and it starts again.
- **Scans go to Google.** When a key is set, your photo and text are sent to Gemini.
- **It is not medical advice.** See a doctor about real pain.

## Built with

React, TypeScript, Vite, Tailwind CSS and Recharts, hosted on Vercel. Gemini 2.5 Flash writes the plan and reads meals and menus. Gemini 3 Pro handles PainScan. I built it with help from Google AI Studio.

This project is finished and archived. Thank you for stopping by.

## Licence

© 2026 Sanskar Tiwari. All rights reserved. You may view this project, but you need my written permission to use any part of it. See [LICENSE](LICENSE).

<p align="center"><br><img src="docs/images/logo.svg" width="48" alt=""><br><sub><b>UniFit Health</b> · Made by <a href="https://santiwari07.github.io">Sanskar Tiwari</a></sub></p>
