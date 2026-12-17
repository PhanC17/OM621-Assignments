# OM621-Assignments

Assignment repository for use in the Advanced Visual Analytics class (OM 621) in CSUSM. Includes the notebooks and files used for the assignments.

## Transportation Cost Estimation and Forecasting
All three assignments has us taking the role of a consultant for a company that has multiple divisions that require transportation services. But because they use multiple third-party global logistics and transportation companies, they have a hard time budgeting for future transportation costs. This is made especially difficult as the invoices arrive at inconsistent times. This in turn, also makes it difficult to break down costs by division.

### Context

Before we worked with any data, we first had to consider what data we may need and who we would be presenting our findings to. This consideration would guide us on what findings to present and what would be the most effective way to display those findings. We approach this by drafting a 3-minute story to consider *who* we would be presenting our findings to, *what* findings we are presenting, and *how* we would be presenting those findings. The 3-minute story that I wrote is as such:

```
The company has been having difficulties with budgeting for transportation costs as invoices from third-party logistics and transportation companies would often be delayed.  The best way to circumvent the delayed invoice issue would be a method that can forecast transportation costs. The method would consider the shipping habits of all company locations and the shipping companies each location works with. Using past invoices from at least the past 3 years, we can determine the frequency at which each location sends out shipments and for what reason. Knowing this, we can take the historical invoice amounts and the known shipping rates of logistics companies to create a predictive model based on the weight of the shipment and distance to the destination. Not only should this help with day-to-day planning, it should be scalable to quarterly budgets.
```

We also had to create a storyboard outlining how we would present our findings in a meeting presentation.

![alt text](/image/storyboard.jpg "Storyboard of Presentation")

The storyboard I made represents what would be in the presentation itself, but more developed storyboards would also include notes about the creation process and what needs to be done.

### Data Exploration
With our context established, we get access to the data. We create a few graphs to get a preliminary understanding of the data. One such graph includes a breakdown of the transporation tasks by manufacturing site and transportation region.

![alt text]("")