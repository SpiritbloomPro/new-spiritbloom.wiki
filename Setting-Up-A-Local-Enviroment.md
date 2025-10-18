If you find yourself constantly using very complex components that our CMS doesn't support well, or are more technically inclined and prefer working with the code of the website directly, you can very easily set up a local environment that lets you edit the files directly and test how everything will look directly on the site once its published.

## Requisites

- [Git](https://git-scm.com/downloads). If you aren't very familiar with Git already i would heavily recommend you go with [Github Desktop](https://desktop.github.com/download/) rather than a native installation of Git.
- A good IDE or text editor, i recommend [Visual Studio Code](https://code.visualstudio.com/download).
- [NodeJs](https://nodejs.org/en/download).

## Steps

1. Clone the repository. If you aren't familiar with Git, you can follow [this guide to set up your Github desktop](https://docs.github.com/en/desktop/installing-and-authenticating-to-github-desktop/setting-up-github-desktop) and then [this one to clone the new-spiritbloom repository into your pc](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop).

2. Make sure you are on the `dev` branch of the repository, all of our development is done here. The `fetch origin` button is used to grab new changes from the repository, you can use this button to check if there are new things that you don't have on your local copy, if there are the button will turn into "pull from remote" which would download all the latest changes into your pc.
<p align="center">
<img width="659" height="57" alt="image" src="https://github.com/user-attachments/assets/f05f2bd4-5c5a-4ad3-9505-26685e53658e" />
</p>

3. Open VSCode and open the folder where you cloned the repository.

4. Go to Terminal > New Terminal (i would recommend to check and remember the hotkey to open a new terminal to make things faster in the future).

5. On the new terminal window, type `npm install`. This will install all the dependencies the site needs to run.

6. Once the installation is done, type `npm start` on the same terminal window. This will start a local server that runs the website, you can access it by going to `http://localhost:3000/` on your browser.

7. Now you can make changes directly to the files that render the pages of the website. Every time you save a file your browser should reload to show the edited version of the page. If you run into any problems or things aren't updating properly you can go back to the terminal window and press `ctrl + n` to terminate the local server and then start it again.

8. Once you are done with your changes, you can see them listed on Github desktop here. Below you can write a short summary and a longer description for your changes and when you are done, click `commit # files to dev`
<p align="center">
<img width="247" height="961" alt="image" src="https://github.com/user-attachments/assets/ddbeedff-58a6-437a-a40e-dc8172dc5cb9" />
</p>

9. After commiting your changes the third button at the top will turn into "push to remote". This will upload your changes to the repository for everyone else to see. **You have not uploaded anything until you both commit your changes and push them to the repo**.