1) Where would you fit your automated tests in your Recipe project development pipeline? Select one of the following and explain why.
   1) Within a Github action that runs whenever code is pushed. This is because it could automatically checks whether new changes break existing functionality. This could help me catch bugs early and ensure the code works consistently.
2) Would you use an end to end test to check if a function is returning the correct output? (yes/no)
   1) no, This is because an end to end test would check the entire process from the user perspective. It would be better to use a unit test to test a single function. 
3) What is the difference between navigation and snapshot mode?
   1) Navigation mode runs a full audit right after the page loads. It measures performance, accessibility, and SEO based on the initial load of the website. Snapshot mode analyzes the page in its current state without reloading it, but it does not measure loading performance or JavaScript execution.
4) Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.
   1) Add a lang attribute to the HTML tag
      1) Lighthouse reports: “<html> element does not have a [lang] attribute
      2) Fixing this helps screen readers and improves language detection for accessibility tools.
   2) Add a meta description
      1) Lighthouse reports: “Document does not have a meta description”
      2) Adding a <meta name="description" content="..."> helps search engines better understand the page and improves SEO ranking.
   3) Fix Back/Forward Cache
      1) Lighthouse reports: “Pages with WebSocket cannot enter back/forward cache”
      2) Removing or adjusting WebSocket usage would allow the page to use bfcache, improving navigation speed when users go back/forward.





