# DevTools Investigation


# B1: Elements Panel


I inspected the website logo using the Elements panel in Chrome DevTools. The selected element was an image tag () with the attribute alt="Reil Pomento". Its parent element was an anchor tag () that links to the website homepage.
After editing the element and refreshing the page, the changes disappeared because DevTools only modifies the webpage temporarily in the browser and does not change the actual files stored on the server.


![alt text](image-1.png)
 
# B2: Styles Panel


CSS Properties Observed Color: #fff
Font Family: Source Serif 4, Georgia, serif
Font Size: 32px
Crossed-Out CSS Property max-height: 60px;
Explanation The property was crossed out because another CSS rule with higher priority overrode it.
Background Color Change I changed the background color of the heading to red using the Styles panel and observed the effect immediately on the webpage.
 

![alt text](image-2.png)

# B3: Network Panel


**What I Checked: **
Request URL, Request Method, Status Code, Content-Type, Server, Total Number of Requests, Total Data Transferred, Load Time (No Throttling), Load Time (Slow 4G), Largest File and Its Size.
My Findings: https://dorsu.edu.ph, GET, 200 OK, text/html, Check Headers tab, Check bottom of Network tab, Check bottom of Network tab, Approximately 2.4 s, Record after Slow 4G test, Check Size column in Network tab.


![alt text](image-3.png)
 
# B4: Reflection


A webpage makes many requests because it needs HTML, CSS, JavaScript, images, fonts, and other resources to display properly. Each file is downloaded separately by the browser. During the investigation, I observed many requests in the Network panel because the website loaded multiple stylesheets, images, and scripts. The Slow 4G test demonstrates that users with weak internet connections may experience longer loading times when accessing websites.

