# Introduction

Welcome to the Spiritbloom.Pro wiki. Here you will find all the information you need to start contributing to SpiritbloomPro, most of our contributions will be from selected trusted writers but we are always open to help in the form of translations or improvements to our infrastructure.

Feedback is also very helpful, so even if you're not technically inclined or want to get involved in writing you can always help us out by letting you know what you think of our site on [the SpiritbloomPro discord](https://discord.spiritbloom.pro).

# Tech Stack

The new Spiritbloom.Pro is a pretty basic [Docusaurus](https://docusaurus.io/) website. We chose Docusaurus for how easy it is to write in, as the main focus of SpiritbloomPro is the content we tried to slim down the tech needed as much as possible in order to make quickly writing new pages and editing them as painless as possible. Docusaurus allow us to easily drop in completely new pages and have them seamlessly integrate into the everything that is already written.

The site also includes a git-based headless CMS in the form of [Sveltia](https://github.com/sveltia/sveltia-cms). Sveltia gives us a simple WYSIWYG editor in our backend so less technically inclined authors can still create and edit pages with ease.

The site is divided into four Docs modules for each of the specializations we cover and the general healing guide, and one blog module for our blog posts and opinion pieces. We also have some static pages for more presentational or informational things like our homepage and our contributing page that are developed as needed

All the modules are configured in our Sveltia CMS so authors with access can easily create new files, write in them with markup or a wysiwyg editor and push them into our development branch easily and quickly.

Our backend is configured to directly push changes as commits into our `dev` branch in the repository from the account of the respective author. Once we are happy with all the collective changes for a new release `dev` gets merged into `main` triggering an automatic build and deploy of the latest version of the site.

The site is hosted on Github pages, and our backend connects directly to our repository for any changes. This way we completely avoid the need for a server and have no hosting costs.

# Contributing

If you are a new writer looking to access our backend, check [the new writers set up guide](/SpiritbloomPro/new-spiritbloom/wiki/New-Writer-Set-Up-Guide). Once your access is properly set up read our [CMS guide](/SpiritbloomPro/new-spiritbloom/wiki/CMS-Guide) to learn how to start making and editing pages. For more advanced components and writing tricks, check out the [custom components guide](/SpiritbloomPro/new-spiritbloom/wiki/Components).

For translations, as of this writing our backend isn't set up to easily do translations in the same way we write the pages. The support for it is in but Sveltia isn't connected to the apropiate folders at the moment. If you want to contribute with translations you can do so directly editing the appropriate files. You can check the [Docusaurus guide on internacionalization](https://docusaurus.io/docs/i18n/introduction) for an explanation into how it works in depth, but here for a quick rundown:

On the i18n folder, there are folders for each of the supported languages. As of this moment the site is planned to have Spanish and Korean translations but any other language can be added (or go away) as volunteer translators become available (or stop donating their time). Inside of the language folders there are folders that match to each of the site's modules, the files on the `/preservation` folder match to files on the `i18n/{lang}/docusaurus-plugin-content-docs-preservation/current` folder, and those files will load instead if the page is set to the apropiate locale

From that point on contributing with translations should be fairly intuitive: just put a file with the same name as the one you are translating in the correct folder and replace the contents with their translations.

# Contact

The main way to reach us is on [the SpiritbloomPro discord](https://discord.spiritbloom.pro), but you can also open a Github issue with you have any code-related inquiry. If you want to reach a specific author you can check their socials on [the authors page of the site](https://new.spiritbloom.pro/blog/authors).

We are always open to feedback, our goal is to keep improving and to teach people. Feel free to reach out to us for any reason or even just to say hi, we appreciate it a lot. If you think you can help SpiritbloomPro grow or improve in any way don't hesitate to contact us with your thoughts, we are excited to hear about them.