This week, I kept myself busy experimenting with SvelteKit. I created several components and built a small HTML/CSS layout. I wrote my first-ever code and attempted to make a bar chart showcasing the "Goals and Appearances" of Messi. After encountering numerous errors in my console log and Visual Studio, I persevered and finally got it working.


`const data = dataset.map(d => d.value);`

  `// Functie bar chart`
  `function createBarChart() {`
    `const width = 400;`
    `const height = 200;`

    `const svg = d3.select('#chart')`
      `.append('svg')`
      `.attr('width', width)`
      `.attr('height', height);`

    `svg.selectAll('rect')`
      `.data(data)`
      `.enter()`
      `.append('rect')`
      `.attr('x', (d, i) => i * (width / data.length))`
      `.attr('y', d => height - d)`
      `.attr('width', width / data.length - 5)`
      `.attr('height', d => d)`
      `.attr('fill', 'blue');`
  `}`

On Wednesday we had a visit from Rijkswaterstaat. They gave us a presentation about their work and showcased the data visualizations they create on a daily basis. I was impressed by the variety of visualizations they produce, and what amazed me even more was that they used Blender for some of them.