# Monday
It's deadline week, and the amount of stuff I need to get done is a lot. On Saturday, I decided to make a new chart instead of the stacked bar chart. The chart I want to make now is the pie chart. I wrote the code for the pie chart in the same component as my bar chart and dropdown. I decided to work with the Svetle store, and this was the code I had in there:

`import { writable } from 'svelte/store';`

`export const selectedPlayer = writable('Messi');`

Here, Svelte is creating a Svelte store named selectedPlayer using the writable function from the Store module. The initial value of the store is set to the string 'Messi'. After this, I imported the store on my component page by:

`import { selectedPlayer } from '../lib/playerStore';`

and this made sure that my both charts (BarChart and Pie Chart) were working with the dropdown. Thanks to Laura and Chat GPT for helping out on the store code. Now that I have both my charts working I want to play around with a bit of styling. 

# Tuesday
It's great that both my charts (BarChart and PieChart) are now working with the dropdown, thanks to Laura and Chat GPT for their help on the store code. With this success, I'm excited to delve into some styling.

# Tuesday
I took a step into styling by importing photos of Messi and Ronaldo into my code. My goal was to have Messi's photo glow when selected. Unfortunately, things didn't work out exactly as planned during the lesson. I couldn't figure it out, and with other students also seeking help and time running out, the issue remains unresolved for now.

## Later on after the lesson finished: 
Along with my two other classmates, we decided to go to WBH (Wibauthuis) and start working on our respective assessments. I made two new var's for the photos and also a function named updateImages. 

`let messiImage;`
`let ronaldoImage;`

` 	function updateImages(player) {`
		`// Reset filters and box shadow`
		`messiImage.style.filter = 'none';`
		`ronaldoImage.style.filter = 'none';`
		`messiImage.style.boxShadow = 'none';`
		`ronaldoImage.style.boxShadow = 'none';`

		`// Toggle color effect based on selectedPlayer`
		`if (player === 'Messi') {`
			`messiImage.style.filter = '(100%)';`
			`messiImage.style.boxShadow = '0 0px 15px #234cff';`
		`} else if (player === 'Ronaldo') {`
			`ronaldoImage.style.filter = 'pink(100%)';`
			`ronaldoImage.style.boxShadow = '0 0 15px #ff9000';`
		`} else {`
			`// Reset filters and box shadow if neither Messi nor Ronaldo is selected`
			`messiImage.style.filter = '234cff(100%)';`
			`ronaldoImage.style.filter = 'ff9000(100%)';`
		`}`

This is the styling code I came up with to get the glow effect to my photos. Depending on the value of the player parameter, it applies specific styles:
- If the player is 'Messi', it adds a blue filter and a blue box shadow to the Messi image.
- If the player is 'Ronaldo', it attempts to add a pink filter and an orange box shadow to the Ronaldo image.
- If the player is neither 'Messi' nor 'Ronaldo', it tries to reset filters to blue and orange respectively.

# #Wednesday 
Tomorrow is the deadline, so it's crunch time. Now that my photos, bar chart, and pie chart are working perfectly with the dropdown, I want to add a hover effect to my pie chart. My goal is that when a user hovers over a pie, that specific pie becomes larger than the others.

I found this example on Codepen: [Pie Chart Codepen](https://codepen.io/saralkochar/pen/QbVNOQ)

With the help of Chat GPT, I understood and implemented a code that adds a hover effect to my pie chart. Now that everything is working, I arranged my charts in the intended layout—Messi's photo on the right, Ronaldo on the left, and the chart in the middle. The dropdown is positioned at the top.

Since the beginning of this project, I wanted to add the "Market Value" data to my dataset, but I struggled to find a dataset containing this information. Today, I once again went into research mode and Googled to find the elusive dataset but had no success. I decided to manually add the Market Value data by visiting [Messi's Market Value](https://www.transfermarkt.com/lionel-messi/marktwertverlauf/spieler/28003). I carefully noted down the data and later added this Market Value information to every season in my dataset for both players. Later on, this resulted in me making a Line Chart to showcase the Market Value of the players over time. The process of making the Line Chart went more smoothly than I expected it to be. 

## Final Result
It's Thursday (deadline day) 9:30 AM. Finally, after six weeks of hard work, everything has come together. If you had asked me in Week 4 about my chances of getting this whole thing to work, I would've said "none." I'm really proud of myself for the work I put in and overcoming the challenges on my own. A big thanks also to both teachers Laura and Vincent for sticking around beside me and guiding me throughout.

## Looking back at things that could've gone better
The last few weeks have been truly learnful and filled with challenges for me. I had a slow start since Week 1 and was initially confused about how to approach things. Svelte and D3 were unfamiliar territories to me and I felt uncomfortable. However, as time passed, I kept learning and trying. Eventually, I figured out how to create cool charts with Svelte and D3. I may not be the best, but I'm proud of the work I put in to grasp Svelte. I learned how to filter data, use the Svelte store function, understand components, and mainly how to work with datasets. There were moments when I almost gave up due to a lack of progress, questioning if coding was for me. I don't know what pushed me to keep going through those tough times. From almost giving up and considering a retake to getting it done... I'm really happy and proud of myself. I guess working late nights and early mornings paid off.