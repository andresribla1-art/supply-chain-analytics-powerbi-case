# Supply Chain Analytics in Power BI

This is my Power BI project for the Supply Chain Analytics course at THI Ingolstadt, with Prof. Dr. Michael Sternbeck. I got a 1.0 in the course. In Germany that is the best grade.

The project was in a group with Mahsa Omrani and Ruben Reyes. They did their parts in Excel. I did the complete Power BI report myself, from the data to the three pages you see here.

## The data

The data is from a US online shop. It has 9,800 orders from 2015 to 2018, with the order date, the shipping date, the product, the category, the customer segment, the state and the sales in euros. With this I could look at sales and at delivery times in the same report.

In Power BI I worked with the sales table and a calendar table. I made measures for the year growth and for the top 20 customers, and I used lead time to see how long delivery took. Each page has a year filter, so you can see one year or all the years together.

## Measures I made in Power BI

| Measure | What it answers |
|---|---|
| Total sales | How much we sold in the period |
| Orders | How many orders there were |
| Year growth | How sales grew against the year before |
| Top 20 customers | How much of the sales comes from the 20 biggest customers |
| Average lead time | How many days delivery took on average |
| Sales by category and segment | Which products and which customers bring the money |

## Page 1. Financial Performance

![Financial Performance](docs/financial-performance.png)

This page answers a simple question: how is the business doing?

Total sales were €11.15 million. There were 9,800 orders and 793 customers. Sales grew 15% per year, and you can see the growth year by year in the chart.

Furniture was almost half of all sales. Technology was second and Office Supplies third. By region, the West sold the most, then Central, East and South. More than half of the customers were normal consumers. Companies were 30% and home office customers were the rest.

For me this page was important because it shows where the money really comes from. It is not the same to sell furniture than to sell office supplies.

## Page 2. Marketing Intelligence

![Marketing Intelligence](docs/marketing-intelligence.png)

Here I looked at the customers. Who buys the most, and what happens if a big customer leaves?

The top 20 customers gave 18% of all sales in the full period. In 2016 it was 41% of that year, and in 2018 it went down to 29%. So the risk is still there, but it got better.

I also made an ABC Pareto chart with the sub-categories. A few sub-categories bring most of the sales, and many others bring very little. And in the segment by category chart you can see that consumers buy a lot of furniture, so that group needs good service and good delivery.

## Page 3. Operations and Supply Chain

![Operations and Supply Chain](docs/operations-supply-chain.png)

This page is about delivery. The average lead time was 3.96 days, almost 4 days. I also compared the shipping modes, to see if the faster modes were really faster.

California and Texas were the two biggest states by sales. Together with the other top states, most of the business is in a few places. That matters for stock and for transport costs.

The last chart shows sales by month. November and December were strong every year. If the shop wants to deliver on time in those months, the stock and the people need to be ready before, not during.

## What I learned from the numbers

One Furniture order was about €2,613. One Office Supplies order was only €424. So the same shop has two very different types of orders, and they need different work.

The big customers are important, but depending on only a few of them is a risk. And delivery time was similar in all regions, around 4 days, even when sales were very different. That was a good result for operations.

## Files

The file supply-chain-analytics-felix-rios.pbix has the full report. You can open it in Power BI Desktop, change the year filter and see how the numbers move.

## About this project

It was a university project. The data is course data from an online shop in the US, not data from a company I work for today. The customer names come from that course data. The Excel parts and the group presentation were shared work. The Power BI report is mine.

Felix Rios, M.A. Global Business at THI Ingolstadt. https://www.linkedin.com/in/frios05
