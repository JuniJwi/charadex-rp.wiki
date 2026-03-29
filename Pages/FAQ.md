> [!IMPORTANT]
> Unfortunately, I'm not offering 1 on 1 troubleshooting at this time.
> 
> If there's an issue, please submit an [issue](https://github.com/JuniJwi/charadex-rp/issues) using the issue template.

# General

## What is the difference between "Charadex" and "Charadex: RP"?
> **Charadex** was developed for closed and open species masterlist tracking, and light ARPG (Art Roleplay Game) mechanics. It heavily features traits, rarities, and character adoption.
> 
> **Charadex: RP** uses Charadex as a base, but is focused towards roleplay groups. There are no traits, but there are expanded character profiles, relationships, and a lore catalogue.

## Will you set this up for me?
> I do not have the bandwidth to set up Charadex sites for people. However, I've tried my best to be thorough with the documentation.
> 
> Despite this, I will say that extensive customization of the site will require knowledge of HTML, CSS, and potentially Javascript. A great source of free tutorials and information for these languages is available at [w3schools](https://www.w3schools.com/).

## How do I manage image hosting?
> That's a tricky question.
> 
> First, **do NOT rely purely on toyhou.se to host your site's images**! When you host images on one domain (toyhou.se, in this case) to display them in another domain, this puts a drain on the first domain's resources and traffic, making it more expensive to host and serve.
> 
> I would recommend using a dedicated file host like Google Drive or [filegarden](https://filegarden.com/) to host your images.
>
> Or, you can put images into your site's folders and link them from there. Serving images from the same domain is actually better for your own traffic and resources, too! Remember that your site's files can be accessed through the url, so an image in a folder like `assets/bg-image.png` can be accessed at the url `https://.../assets/bg-image.png`. Adding folders adds to the path of the URL. An image in `assets/banners/january-event-banner.png` (done by adding a 'banners' folder to 'assets') can be linked to with `https://.../assets/banners/january-event-banner.png`.
> 
> Having said all that... this is more doable for banners or informational graphics. Your users or players may use toyhou.se images for their character profiles and you can't fully control your playres. It may be the most convenient and accessible to use toyhou.se images, which is understandable. But at the very least, please try to keep your **main site assets** like meta images, background images, prompt banners, etc. hosted from within your own project or with one of the alternatives.