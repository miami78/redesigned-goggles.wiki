# Introduction

In order to scale up and also to improve the application,the following Web Performance Audit was done using Chrome’s Developer Tools.
By performing this audit we will be able to measure how our app compares to the [competitor](http://todolistme.net/)

## Competitor
### Overview
![Screenshot (356)](https://user-images.githubusercontent.com/25851637/91866744-82559200-ec7b-11ea-9a45-1bfc9d71ac8a.png)

TodoListMe features more functionality with feature such as:

* Assigning tasks to dates
* Task lists such as: "Projects", "Things to do later"
* Ability to drag and drop a task to a list
* Animations
* Ordering of the tasks by alphabet or top 3
* Create new custom Lists
* Ability to sync your todo list
* View the todo list through a small remote window
* Advertisement
  
## Performance Comparison
Looking at the overall audit results for the competitor, we can see that their Performance score is poor compared to our own todo app.

[_todolistme_](http://todolistme.net/)
![Screenshot (354)](https://user-images.githubusercontent.com/25851637/91868353-54714d00-ec7d-11ea-94af-be9d755f1520.png)

_Our todo app_
![Screenshot (355)](https://user-images.githubusercontent.com/25851637/91868361-563b1080-ec7d-11ea-8a61-0ac6346e6c7c.png)

* **First Contentful Paint** marks the time at which the first content gets painted – like text, images, canvas render etc.
* **Speed Index** measures how quickly content is visually displayed during page load.
* **Time to interactive** is the amount of time it takes for the page to become fully interactive.
* **First Meaningful Paint** measures when the primary content of a page is visible.
* **First CPU Idle** measures how long it takes a page to become minimally interactive.
* **The maximum potential First Input Delay** measures the time from when a user first interacts with your site, such as clicking a button, to the time when the browser is actually able to respond to that interaction.
  
In `todolistme`, the first Contentful Paint does not occur until 1.5s into the load compared to 0.5s from our todo app. Also the Time to Interactivity does not occur until 4.1s compared to 0.8s. Users with short attention spans tend to leave such sites before its loaded fully.

`todolistme` has a total of 94 requests over the network compared to 14 requests in our todo app.`todolistme` also has 3mb of downloaded resources compared to 43.6kb from our to do app.

### Performance difference without Ads
We notice an increase in performance by 24% when we block the ads.

![Screenshot (371)](https://user-images.githubusercontent.com/25851637/92455806-cd672c00-f1ca-11ea-84f3-ff07fada514e.png)


### Comparison (Speed)

|   Aspect  	| Todos(ms) 	| Todolistme(ms) 	|
|:---------:	|-----------	|----------------	|
| Scripting 	| 223       	| 956            	|
| Rendering 	| 5         	| 49             	|
| Painting  	| 1         	| 24             	|
| Total     	| 229       	| 1029           	|

![Screenshot (361)](https://user-images.githubusercontent.com/25851637/92302899-be893b00-ef78-11ea-9423-79bdc67870b3.png)


![Screenshot (360)](https://user-images.githubusercontent.com/25851637/92302908-c812a300-ef78-11ea-81bc-010f479df420.png)


## Optimizing performance

When scaling our own application, to improve the performance we should:

* Minify Files - To optimize the size of our files we should minify them to reduce download and load times.
* Images Formats - Use modern format files that provide better compression.JPEG 2000, JPEG XR, and WebP often provide better compression
* CSS Sprites - Combine images into single files to reduce the number of HTTP requests the user's browser will make and use CSS sprites to access the individual images.
* Use Async Where Possible - To ensure you do not block the view, use async to download dependencies, so that the browser can complete other tasks while it is waiting for the dependency to download.
* Cache Files - To save users from downloading frequently needed files e.g. icons and logos, have the users browsers save certain files into their browser cache, so when they return to the site they already have some files needed for the site to load.


