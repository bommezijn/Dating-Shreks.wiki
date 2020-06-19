# Database Connection
Here I will show you my progress of how I was trying to get data from the IMDB database. But end up using something way different. Want to know my process? Than you should read this:

## My process 
First off you need to know that I really wanted to work with IMDB because I have been using their services for over 3 years and wanted to get to know that well. I was looking for some ways to try that out and found a couple of videos about scraping. So I tried it out using puppeteer. This was somewhat a challenge because it wasn't anything I had seen before but I thought, yeah whatever. But later on when I got to a error that I couldn't fix I got in contact with Nathan to help me out. He told me that puppeteer is an API that literally scrapes data from any site. So it wasn't really IMDB like I thought it was.

After that, he told me I should try it with OMDB, an online database for movies (which works like it should). This was way easier and it felt legit. 
What OMDB does is: it stores data about a movie in a link. Let's say you want data about The Godfather. You will need to get the link of The Godfather to get the right information. The link will look like this:
```
http://www.omdbapi.com/?t=The+Godfather&apikey=8f925772
| This is the site.   | This is the movie| This is the APIkey which is connected to your OMDB account
```

Going to this adress will look like this:
<img width="300" alt="Schermafbeelding 2020-06-19 om 15 53 24" src="https://user-images.githubusercontent.com/55492595/85140165-2c10af80-b245-11ea-92d8-bf22c1090499.png">

That means that you can now fetch the data from this link and use it anywhere you would like. 🔥🔥🔥🔥🔥
 
## How it looks in VSCode



## Sources 
- https://www.youtube.com/watch?v=U0btOGPwrIY&t=244s
- https://www.youtube.com/watch?v=4q9CNtwdawA&t=486s
- https://developers.google.com/web/tools/puppeteer
- http://www.omdbapi.com
- https://medium.com/@josephcardillo/how-to-add-gifs-to-your-github-readme-89c74da2ce47
- 
- 