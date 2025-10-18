# Introduction

Welcome to our quick guide on how to use and navigate our writing backend. SpiritbloomPro uses [Sveltia](https://github.com/sveltia/sveltia-cms) to create and edit pages directly on our Github repository.

# Using Our CMS

## The main view
Once you log in into Sveltia, you will see something like this:

<p align="center">
<img width="1247" height="277" alt="image" src="https://github.com/user-attachments/assets/7be50754-40ff-4181-8953-5655e581a775" />
</p>

1. These are the collections. Collections are groups of articles/posts/pages with content, they are divided into the different guides, the blog, and configuration files
1. On selecting a collection, you will get a list of all the elements of that collection in the middle of the page. Clicking on one will send you to the editor to edit that page
1. The buttons at the top are to swap between the collections and the galleries. The galleries are the images hosted on the site. Each collection has its own folder in the gallery and there is also a global asset list of other files used throughout the website
1. The buttons on the right serve to create a new page on the current collection or to delete the selected one
1. The options at the top right are: The plus icon is a “quick create” option to make a new page in any collection or upload an image. And your profile picture takes you to some settings options

## Gallery

<p align="center">
<img width="871" height="306" alt="image" src="https://github.com/user-attachments/assets/585b4b03-5a71-40fc-abb4-4494f0010971" />
</p>

On the gallery you can see images uploaded on the website. You can also download, delete, copy information about or upload new pictures. Generally you will use the gallery directly on the editors for the pages rather than on this gallery view.

## Configurations

<p align="center">
<img width="650" height="391" alt="image" src="https://github.com/user-attachments/assets/b38bab69-644f-425d-ba5d-f89dcec4d6c2" />
</p>

The configurations collection is special in that it doesn’t contain pages of the website and you can’t add elements to it. It is a list of configuration files that handle different parts of the website. If you open the authors file you will see a list of all the authors of the website with their info. Feel free to open yours and edit the info inside, this will control what shows on the authors list of the website

## Editing A Specific Page

<p align="center">
<img width="182" height="107" alt="image" src="https://github.com/user-attachments/assets/52c5e525-938a-400e-8b48-2a1b0bbd0078" />
</p>

You can use the button at the top right of the body editor to swap between Markup and Code modes. The body is the main content of a page, here is where most of the writing will take place and where all your content has to go.

<p align="center">
<img width="836" height="284" alt="image" src="https://github.com/user-attachments/assets/a5f82522-ae65-4d24-b520-aaa6e0b9b576" />
</p>

The Title of the page controls
1. The name of the file for that page
2. The name that shows on the sidebar for that part of the guide
3. The url to access that page
4. The title shown when the page is directly linked e.g. via discord

The description field is less important, it is mostly as a short description that gets written when you link the page directly on discord or other socials

<p align="center">
<img width="382" height="109" alt="image" src="https://github.com/user-attachments/assets/04ef43a6-0eb7-43bd-9c9c-a698be9a3a33" />
</p>

The Sidebar Position input controls the ordering of the pages. The lower the position the higher up this specific page will show on the sidebar

### Blog Posts

Blogpost have the extra options of choosing relevant tags and authors for the file

<p align="center">
<img width="619" height="269" alt="image" src="https://github.com/user-attachments/assets/73d1b10b-0e1f-4365-89f0-59f9a5190868" />
</p>

### Wowhead Link Shorthands

While writing a page, you can surround a spell name with exclamation signs ( `!` ) to make that show as a wowhead link on the website. This won’t show on the preview to the right as it is a site-specific function that our content management system isn’t configured to handle.

<p align="center">
<img width="771" height="323" alt="image" src="https://github.com/user-attachments/assets/906774d9-a7e0-47e6-a0ad-86124960ce1b" />
<img width="1055" height="279" alt="image" src="https://github.com/user-attachments/assets/487814b8-878a-4dcb-a26b-c41002da7656" />
</p>

The spells are configured to use the name exactly as it is in-game, for example being !Chrono Flame! And !Holy Shock!. If you aren’t sure about a specific spell being set up or want to add a new one you can check the files named after each class on the configurations collection

**The spell lists aren’t implemented yet on the configurations as of this writing, let me know if you need something related to it edited**

There are more advanced components you can write down on the body of your post that add functionality to your pages but won't display properly on the preview in our CMS, to learn what they are and how to use them check the [custom components guide](/SpiritbloomPro/new-spiritbloom/wiki/Components).


