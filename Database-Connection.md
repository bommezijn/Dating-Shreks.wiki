# Database Connection
Here I will show you my progress of how I was trying to get data from the IMDB database. But end up using something way different. Want to know my process? Than you should read this:

### My process 
First off you need to know that I really wanted to work with IMDB because I have been using their services for over 3 years and wanted to get to know that well. I was looking for some ways to try that out and found a couple of videos about scraping. So I tried it out using puppeteer. This was somewhat a challenge because it wasn't anything I had seen before but I thought, yeah whatever. But later on when I got to a error that I couldn't fix I got in contact with Nathan to help me out. He told me that puppeteer is an API that literally scrapes data from any site. So it wasn't really IMDB like I thought it was.

After that, he told me I should try it with OMDB, an online database for movies (which works like it should). This was way easier and it felt legit. 
What OMDB does is: it stores data about a movie in a link. Let's say you want data about The Godfather. You will need to get the link of The Godfather to get the right information. The link will look like this:
```
http://www.omdbapi.com/?t=The+Godfather&apikey=8f925772
| This is the site.   | This is the movie| This is the APIkey which is connected to your OMDB account
```

Going to this adress will look like this:
<img width="300" alt="Schermafbeelding 2020-06-19 om 15 53 24" src="https://user-images.githubusercontent.com/55492595/85140165-2c10af80-b245-11ea-92d8-bf22c1090499.png">

That means that you can now fetch the data from this link and use it anywhere you would like. 🔥🔥
 
### How to install
1. You will need to install [node-fetch](https://www.npmjs.com/package/node-fetch) on your project. Do that by typing in the following in your Terminal:
```
cd YOUR_PROJECT
```
Than within your project:
```
npm install node-fetch
```
2. Require this npm package in your index.js like this
```
const fetch = require('node-fetch');
```
3. Now you'll need the following code: (comments provide extra information)
```js
const getMovie = async (url) => { 
// calling a function with asynch and giving it a parameter: url
          try {
            url = 'http://www.omdbapi.com/?t=' + encodeURI(user.movieChoice1) + '&apikey=8f925772';
            // within try ask give the url a value (user.movieChoice1 is the movie choice of the user.)
            //(encodeURI means that spaces etc. get filled with %20 or + so the browser can read the link)
            const response = await fetch(url);
            // fetching the url for the information that's inside it. the await is because it can take a
            // while for it has looked up the data (depends on wifi)
            const json = await response.json();
            // awaiting the response and putting is inside the const json
            res.render('succes', {
              movie: json,
            });
            // rendering the succes page with the data of json with so I can use it.
          } catch (error) {
            console.log(error);
          }
          // If there was to be an error it will console log that.
        };
```
4. Now the data comes from OMDB goodjob. If it works. it looks like this:
![topic-min](https://user-images.githubusercontent.com/55492595/85164943-5b371900-b265-11ea-897d-3c85169c5f18.gif)
## Sources 
- https://www.youtube.com/watch?v=U0btOGPwrIY&t=244s
- https://www.youtube.com/watch?v=4q9CNtwdawA&t=486s
- https://developers.google.com/web/tools/puppeteer
- http://www.omdbapi.com
- https://medium.com/@josephcardillo/how-to-add-gifs-to-your-github-readme-89c74da2ce47
- https://www.npmjs.com/package/node-fetch
- https://www.google.com/search?client=safari&rls=en&q=async&ie=UTF-8&oe=UTF-8