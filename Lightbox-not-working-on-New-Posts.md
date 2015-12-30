If images added to new posts are not opening in the lightbox, the most common cause is that **the images are not linked**.

Without links, there is nothing for visitors to click on to launch the lightbox.  See [WordPress' official documentation on specifying links when inserting images from the media library](http://codex.wordpress.org/Inserting_Images_into_Posts_and_Pages#Image_Link).

**Tip:** WordPress remembers your last setting when inserting an image from the media library.  As a result, if you insert an image without a link, subsequent images will also not be linked unless you re-enable linking.

**Note:** [Image linking is disabled by default since WordPress 4.4](https://core.trac.wordpress.org/changeset/33729), so you may need to re-enable image linking after updating from an earlier version before you insert your images.

Once the links are added to the images, the linked images should be displayed in the lightbox as in your other posts.