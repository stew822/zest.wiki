See links
* https://en.wikipedia.org/wiki/Data_management
* https://en.wikipedia.org/wiki/Knowledge_organization
* Interesting attempt, but limited https://docs.cubicweb.org/book/intro/concepts.html 
* Should be able to work as a https://en.wikipedia.org/wiki/Geospatial_content_management_system

I have been thinking about how a Content Management System (CMS) should be designed in order to be used for both website and general content management. They are currently monolithic beasts which I believe should be decomposed into a number of smaller pieces of technology.

I distinguish 'content' from data. I think the word refers to something a little more abstract. When you create content, you want to preserve it for the future. Data can come and go easily, but content takes a lot of time to create. This page is some content I wrote. A database containing car registrations is content, probably with different pieces of information like `registration date`, `owner` and `license plate`. An image is a type of content. The point is, content is something that is valuable and you want to have guaranteed access to, even with changing software and toolsets. 

Consequently, I think that the key design feature of a CMS should be that the _content_ is not "owned" by the CMS. The content is owned by __you__, and the CMS is simply one of many tools which can edit and change the content. In the future, you may change the software or platforms that you use. These transitions are less painful if the data is not stored __within__ the CMS, but __alongside__ it, in the most platform-independent way possible.

You can think of your content as a repository, which is accessed by a number of different things. It may be accessed by your `website` to produce pages, or it could be accessed by an application that generates a PDF from the pages. The content could be accessed by a number of different services. 

The following graphic shows the overall design.

[[images/cms-design.jpg| cms design]]

__Figure 1: Architecture of a CMS. <br /> 
Yellow circles are applications; blue cylinders are databases.__

Key points
- Because the `content` is stored in a standard way, a number of different applications can access the content databases
- The `Content Managing System` "owns" its own data and it is kept separate from the content
- The `Website` is separate from the CMS and provides a __view__ for the content.



## What are the responsibilities of each component?

If this pattern is used as the overall design, then it is relatively simply to divide the responsibilities between each software component.

The __`Content Managing System`__ is responsible for providing a user interface for editing and viewing the data. It may be different depending on the type of content being edited and consequently, there may be multiple content managing systems in place for each content type.

This makes sense, because different content types naturally have different editor interfaces. For example, I would not edit a page with the same editing software that I would use to edit an image. In the same way, I would not like to view and manage a database of images in the same way that I would view and manage a database of pages. They are fundamentally different types of collections of content, which require individually tailored user interfaces. You already use different types of content managing systems such as file browsers and word processing software. It just isn't usually recognised as part of the Content Managing System. 


The __`content database`__ is responsible for storing the data. There will probably be a number of different types of databases. For example, I like to store my pages as Markdown files. However, if I have a more complicated data structure with many fields, it may be better to store it in a relational or document database. Depending on the type of technology used, it may be possible to have a complete revision history for the content (see [immutable databases](link)). You can also read about my thoughts on [designing interfaces to interact with the database](link).


The __`website`__ application is responsible for *accessing* the content and presenting it to the user in the form of a website. Note that this also implies responsibility for creating routes for the website, which are traditionally managed by a CMS.

If you use this architecture, you can access and modify your content in any number of ways using any number of programs, because __you__ own your data, not the CMS.



## How can it be implemented?

Consider a simple example. You would like to create a website which consists of a number of `pages`. Each page consists of a `title` and some `content`. You also give each page a `slug` which uniquely identifies it, knowing that you will want to access it through a URL route at some point. This data structure represents your __`content`__. You can store it however you like. For this website, I chose a flatfile system. Each page is stored as a text file written in Markdown, where the first line is the `title` and the rest of the page is the `content`.  The `slug` is the name of the file, minus the `.md` extension.

In my case, I chose to use a combination of a file browser and [Abricotine](https://github.com/brrd/Abricotine) as my __`Content Managing System`__. I can edit the files very easily, and keep them all inside a folder. I wrote some very simple logic which allows me to use sub-folders which correspond to the relevant `slug` for URL routing.

And my __`website`__? It can be as simple or complicated as you like. In the beginning, it was a few scripts thrown together to serve the content, but has evolved into a pleasingly ordered architecture. You can read about my thoughts on [website architecture](link).


