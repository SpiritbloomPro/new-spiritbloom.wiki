# Introduction

Our backend is configured to handle simple markdown, which is pretty powerful on its own and can be enough to write good pages. If you want a quick overview of all the things markdown can do on its own or want to practice it check the [help page of the commonmark website](https://commonmark.org/help/).

However Docusaurus allows us to use more powerful components in our pages if we want to add enhanced functionality. Some of these components come out of the box by Docusaurus and some are developed by us according to our needs on writing the guides.

Below you will find some of them listed and an explanation on how to use them. If you find yourself very often using very complex combinations of components you might be better off cloning the repository and doing your writing on a code editor like VSCode and testing your changes on a local server, you can find a quick guide on how to set up this [here](/SpiritbloomPro/new-spiritbloom/wiki/Setting-Up-A-Local-Enviroment).

# Components

## Tabs

You can very quickly implement content hidden behind tabs with code like this:

```html
<Tabs>
  <TabItem value="apple" label="Apple" default>
    This is an apple 🍎
  </TabItem>
  <TabItem value="orange" label="Orange">
    This is an orange 🍊
  </TabItem>
  <TabItem value="banana" label="Banana">
    This is a banana 🍌
  </TabItem>
</Tabs>
```

Which will result and simple tabs that look this way:

<p align="center">
<img width="239" height="107" alt="image" src="https://github.com/user-attachments/assets/335d83eb-db32-4b32-af93-83250fc0b769" />
</p>

The `label` property controls the text on the tab itself, while everything inside the `<TabItem></TabItem>` tags will show only inside that specific tab. **Every tab must have a `value` property for it to work**.

On our content management system, the items you write inside the tabs will simply appear one next to the other. The actual tab functionality will only work once your page is on the site itself.

<p align="center">
<img width="360" height="66" alt="image" src="https://github.com/user-attachments/assets/754eb85d-5767-4204-aa74-a74254b0c110" />
</p>

For the full documentation on tabs you can check [the Docusaurus page on the implementation](https://docusaurus.io/docs/markdown-features/tabs)

## Admonitions

Admonitions are small sections of colored and highlighted content meant to draw the reader's attention to a specific point, they look like this:

<p align="center">
<img width="530" height="536" alt="image" src="https://github.com/user-attachments/assets/8a1c2a4f-f07a-48ee-ad8b-50b65c3be349" />
</p>

To use them, you need to wrap your content on `:::` like this:

```
:::note
Your text goes here.
:::
```

The `note` text besides the first set of `:::` indicates the type of admonition you are using, these types are `note, tip, info, warning, and danger`. You can check the image above to see how each type of admonition looks by default and what color it has.

You can also change the title on the admonition box by adding it like this:

```
:::info[My Custom Title]
My admonition content
:::
```

Which would result in a visual like this:

<p align="center">
<img width="260" height="96" alt="image" src="https://github.com/user-attachments/assets/7d9069fd-01a9-4171-b5c8-fe2db36af0da" />
</p>

On our content system, the admonition will simply look like the literal text you use to make it:

<p align="center">
<img width="195" height="97" alt="image" src="https://github.com/user-attachments/assets/53420c82-ed86-43e0-bb06-3c491bd956ee" />
</p>

## Video Clips

On the spirit of the original SpiritbloomPro, inserting short video clips in the middle of your pages is very easy. The code looks like this:

```jsx
<VideoClip url="link-to-video-file.mp4" />
```

This will result in the video embedding directly on the page on the specified spot like this:

<p align="center">
<img width="822" height="490" alt="image" src="https://github.com/user-attachments/assets/09b59c81-6227-42b6-a068-4de991d67af1" />
</p>

You can also use the `side` parameter to control in which side of the page the video shows, and it can be `center, right, or left`. A center video will break the content and display in the middle, while a `left` or `right` one will stick to a side and let the text in the page flow beside it. If you don't specify a side the video will be a center one by default

```jsx
<VideoClip url="link-to-video-file.mp4" side="right" />
```
<p align="center">
<img width="791" height="408" alt="image" src="https://github.com/user-attachments/assets/6009775a-11cd-4e56-b08c-bf95e65a9fcc" />
</p>

The url you use to link to the video has to be a direct link to the video file. The easiest and recommended way to host these videos is on [Imgur](https://imgur.com/)

On the CMS, the line with the code simply won't show at all in the preview.

## Youtube Videos

Including a Youtube video involves writing this block on your content:

```jsx
<Youtube url="https://youtu.be/CO-DE" />
```

And on the page it will show like this:

<p align="center">
<img width="675" height="381" alt="image" src="https://github.com/user-attachments/assets/babbc967-ac3b-494c-8c5d-406ff82e0870" />
</p>

You can also add the optional parameters `width` and `height` if you want a specific size of video in this way:

```jsx
<Youtube url="https://youtu.be/CO-DE" width={800} height={500} />
```

Examples that are parsed correctly:
- `https://youtu.be/tXaj-fNuyRA`
- `https://www.youtube.com/watch?v=tXaj-fNuyRA`
- `https://www.youtube.com/embed/tXaj-fNuyRA`
- `https://youtube.com/shorts/tXaj-fNuyRA`
- Any URL where the last path segment is the video id

On the content management window the code won't show at all

## Wowhead Talent Calculators

You can quickly embed a Wowhead talent panel by using this syntax on your markdown:

```
(Spec/Hero/String)
```

The Spec and Hero fields are a predefined list, and the String is the talent string as it shows on the url of the wowhead talents page. For a working example look at:

```
(Evoker/Flameshaper/DAQEEJFAUYJgUQVlERQBUOVVVQEWCFVAQiQUBBEFVVUBE)
```

These are the available values for the first two inputs:

| Spec    | Returns             |
|---------|---------------------|
| Evoker  | evoker/preservation |
| Paladin | paladin/holy        |
| Shaman  | shaman/restoration  |
| Priest  | priest/holy         |

| Hero         | Returns           |
|--------------|-------------------|
| Flameshaper  | flameshaper       |
| Chronowarden | chronowarden      |
| Herald       | herald-of-the-sun |
| Lightsmith   | lightsmith        |
| Farseer      | farseer           |
| Totemic      | totemic           |
| Oracle       | oracle            |
| Archon       | archon            |

On the preview of the content management system, you will simply see the text inside the parenthesis.