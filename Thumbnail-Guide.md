# Intro 
Creating a good thumbnail is not a trivial task. When you make one for the first time, it looks awful but you can't really tell why. I'm in no way proficient in graphics design in general, but I learned a lot in the last 10 months creating thumbnails and watching various tutorial videos on photoshop, graphics design, etc. And I can tell you that learning a few editing techniques/tips can make your thumbnails look 10 times better. 

Sadly a lot of clippers make little effort to make good-looking thumbnails. Hopefully you won't be one of them after reading this article.

Note: The focus of this article is to create a nice-looking thumbnail, not a click-baity one or a one that generates more views. Also, in this article, I'll use **Photoshop**. If you don't have it, you can use an amazing free clone called [Photopea](https://www.photopea.com/). The general ideas apply to any image editing software as well.

# Getting started

## 1. Get images

Before you start working on anything, you have to get image assets that you wanna use in the thumbnail. Here I'll explain how/where to get images for creating thumbnails.

### Vtuber avatar images

Avatar images can be tricky to get and also most of them are not in a transparent (png) format. There are mainly three sources to get them from:

- Official websites
  * Often in png format but limited
- Streams
  * Pause the stream, go into the fullscreen mode, and then take a screenshot
  * 
  * On Windows, there's a handy keyboard shortcut (`Win + Shift + S`) for capturing a specific region of the screen
  * Best source if you want a specific face expression, though you have to manually remove the background (新衣装 (new outfit reveal) streams are a good source because they often show them on a green background). Make sure to set the video quality to the highest available before you screen-capture (Even if it's already the highest, YT often shows a lower res until you explicitly choose the highest).
- Official tweets
  * Sometimes png, but mostly jpg that you have to remove the background. Usually have a high resolution.

#### Nijisanji website

For Nijisanji, you can get transparent images of all livers on the official member pages. The face expressions on those images are kinda boring but they're quite high-res and very easy to get.

One little trick specific to their website is that you can modify the image URL to get an image of a bit better resolution, in the following way: First, right click an liver image and open it in a new tab.

[[https://github.com/himajin-no-tameiki/vtuber-tl-clip/blob/main/rightclick_nijisanji_website.png]]

Now you get an 844px wide image. Then remove the ?w=844 at the end of the URL and hit enter. 

[[https://github.com/himajin-no-tameiki/vtuber-tl-clip/blob/main/url_width.png]]

Now you get a bit bigger image (1000px wide as of now).

On a side note, I happen to run [a twitter account](https://twitter.com/NijisanjiAssets) that posts Nijisanji avatar images including transparent ones that I edited manually.

### Fanarts

DO NOT USE FANARTS WITHOUT PERMISSION. You MUST ask the artist if you can use it in your thumbnail, unless of course they allow it explicitly. It doesn't matter if your channel is monetized or not.

### General image assets
There are several websites that offer stock images for free without any attribution requirements:

* Unsplash: https://unsplash.com/
* pixabay: https://pixabay.com/
* Pexels: https://www.pexels.com/
* PxHere: https://pxhere.com/
* StockSnap: https://stocksnap.io/

👇 This website kindly offers high quality textures for free. It even has a [yt channel](https://www.youtube.com/channel/UCBxd0ZwoptXc676LSaxCP5Q) that explains how to creatively use these textures (I actually find the channel really useful).

* Texturelabs: https://texturelabs.org/

## 2. Removing background

Skip this step if you have transparent avatar images or you don't need to remove the background. There are several ways to do it depending on the background. This step-by-step tutorial video is very helpful if you're new to photoshop:
- https://youtu.be/8nk1KkLn3CM

What I usually do is:
1. If the background is a solid color, open the color range tool, pick the background color, tick the "invert" checkbox and adjust the fuzziness so that the noises around the subject go away. Otherwise, use the quick selection tool.
1. Create a layer mask from the selection.
1. Open the "Select and Mask" dialog, set "Radius" to like 2px, "smooth" to 1 or 2, and adjust "shift edge" to remove fringes.
1. Manually fine tune the layer mask by painting it with brush tool.
1. If the bg color is leaking inside the subject (which is often the case when the bg is colored (like green)), create a new layer above as a clipping mask, change the blending mode to "color", and paint over those areas with appropriate colors (use eye dropper to pick colors).

## 3. Compositing

This is the most important step, though there are no "steps" to follow. There are many ways to put things together so use your creativity to create a great thumbnail. If you have no idea, try mimicking thumbnails created by other clippers. Here are some examples of channels that I think have good thumbnails.
- kiri: https://www.youtube.com/channel/UC6tQJkSjDXB0Mg8jJwaBI3Q
- shimobe sub: https://www.youtube.com/channel/UCQgCB8g7Ed6Tmy1P7bEZxGQ
- yamete kudasubs: https://www.youtube.com/channel/UChKhK5VrB_Ve6tqzp-OCNvQ
- and maybe my own channel: https://www.youtube.com/channel/UCtKVNhj4phqYXnvnEh7YMuQ

# Common mistakes and how to fix them
Let's take a look at an typical (made-up) example of bad thumbnails. It has a screencap of the original stream on the background and a title text on it. Ars is cute.

## Size
The first thing I wanna change is the size of the text. Why?
While making a thumbnail in an editor, you can easily forget that YT thumbnails are shown in a pretty small size on the screen, be it mobile or PC. So you should keep asking yourself, does it look good in a small size?
For my channel, nearly 70% of the viewers watch my videos on mobile, so it makes a lot of sense for me to optimize for mobile.

For example on my android phone, the YT app shows thumbnails in a fairly big size on home screen like below. But they're still small in the absolute size.

In contrast, on my 23-inch 1080p PC monitor, thumbnails are shown in a little larger (absolute) size, but in a lot lower DPI, as shown below. If you care a lot about PC users, you have to keep in mind that a lot of details in the image will be lost due to the low DPI.
So, let's make the text bigger!

I increased the thickness as well as the size, because a thicker text generally looks better as a title. 
Yes, this looks 10x better, but still far from eye-pleasing…

## Focus

One of the reasons it looks boring is that there's no focus. A well, a wall, fences, trees, HUD, Ars… there are a lot of things on the screen, but none of them really sticks out (maybe Ars). This makes viewers confused as to where to look at. Unless everything is equally important (which is rare), you have to make the important things stand out, or in other words, create contrast.

What's important here? It's the well and Ars!

There are numerous ways to make contrast, but one easy way to 

# General Tips

There are three important aspects to make a good-looking thumbnail; simplicity, contrast, and color scheme. I'll explain them in order, though they are not mutually exclusive.

## Simplicity
When you browse through videos on YT, most people spend only a few seconds, or even less than a second on looking at each thumbnail. We are lazy and ignore details. The whole point of a thumbnail is to convey what the video is about. So keep it simple.
However, simple doesn't mean easy to make, unfortunately. It is so easy to make an ugly or boring picture if you're not careful. You have to carefully adjust the composition.

## Contrast
Contrast is any noticeable difference between elements on the screen. It can be a difference of size, color, brightness, etc. Why is it important? Because a picture without contrast looks either boring or cluttered. Viewers don't know where to look at, and get confused about what's the point of the video. Contrast can guide viewers into looking at the interesting parts of the image.
Here I'll explain a few useful examples.
Color contrast: 
Depth contrast: Even though images are essentially 2D data, you can make viewers feel depth using certain techniques. One of the most basic ones is drop shadow. In photoshop you can
Brightness contrast: 

## Color Scheme

# Misc. Tips
Resolution
YT thumbnails are at maximum shown in 1280x720, so for maximum quality, you should create ones in 1280x720 or bigger.