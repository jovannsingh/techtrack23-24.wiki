This week was tough for me as I struggled with the code, stuck at the bar chart. I wanted to add a dropdown with options "Messi" & "Ronaldo" to control the data, but errors kept popping up. Sometimes, it showed only one bar per season instead of two (Goals and Appearances). 

After many attempts, it finally worked as intended. I decided to make a stacked bar chart, but I was lost and couldn't figure it out. Chat GPT wasn't much help. The main issue was I couldn't change the width of the chart; the height was fine, but the width wouldn't budge.

<img width="300" alt="Screenshot 2023-11-30 at 00 41 58" src="https://github.com/jovannsingh/tech-track-23-24/assets/91875010/97f13c35-ff9f-4e8f-90a2-1bffa2eefa92">
<img width="400" alt="Screenshot 2023-11-30 at 00 41 46" src="https://github.com/jovannsingh/tech-track-23-24/assets/91875010/54e74071-6745-4e12-99ed-d107f8641cae">

But luckily, Vincent stepped in and helped me out. I was struggling with the stacked bar chart, unsure of where to stop counting the data and determining the maximum total, which in this case was 540 (the number of goals). Vincent provided assistance with the code, and it started working perfectly.

` var xscale  = d3.scaleLinear()`
    `.domain([0, 450])`
    `.range([0, width])`

And here you go it was working exactly how I wanted it to be:

<img width="500" alt="Screenshot 2023-11-30 at 00 47 54" src="https://github.com/jovannsingh/tech-track-23-24/assets/91875010/3f784344-da5e-4a3a-ad03-d85f53ed09a8">

Now, my goal was to connect the stacked bar chart to the dropdown I made for the bar chart. I wanted both charts to showcase the data of the player chosen from the dropdown. However, I faced difficulties in connecting the stacked bar chart while the bar chart was working and changing. After many attempts, I discovered that to make it work, the code of the stacked bar chart needed to be in the same component as the code of the bar chart. However, in my case, the code for the stacked bar chart was in a component called "Tweedegrafiek.svelte" and the code for the bar chart was in "Test.svelte"

I tried on my own to shift the code from "Tweedegrafiek.svelte" to "Test.svelte," but it wasn't working. Errors kept popping up one after another. My fellow students suggested using a "Store." A Svelte store is like a container for holding information that can change over time. It's a way for different parts of your Svelte app to communicate and stay in sync. So, I gave it a shot and created a file named "playerStore.js." Here's the code I placed in there (with the help of Chat GPT):

`import { writable } from 'svelte/store';`

`export const selectedPlayer = writable('Messi');`
`export const selectedCompetition = writable('All');`

After trying for hours, I lost my patience and decided to set it aside. Instead, I built a completely new chart. I planned to create a PieChart that also interacted with the dropdown. This is how my week 5 went, and with the deadline just one week away, it feels like I still have to climb the Himalayas 😭⛰️.