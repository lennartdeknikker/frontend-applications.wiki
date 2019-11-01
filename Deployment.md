I had some experience with deploying Angular applications on Netlify, so I chose to use that service for this  application as well. Netlify is more strict on typescript so I had some errors when I started, but after fixing those, it said it deployed, but I still got this error:

![netlify error](https://github.com/lennartdeknikker/frontend-applications/blob/master/wiki-resources/netlify%20error.jpg)

After some research, I found a way to fix it by adding a redirects file to the build ([link to solution](https://levlaz.org/deploying-an-angular-6-application-to-netlify/))

Eventually I also changed the DNS settings to host the netlify deploy with my own domain as an alias.
The application is now hosted on:

[frosty-bardeen-0cc821.netlify.com](frosty-bardeen-0cc821.netlify.com) &

[volkenkunde.lenn4rt.com](volkenkunde.lenn4rt.com)