# Collective Image Lab

![Collective Image Lab: 2,979 images arranged by similarity, then a shared collection opened, zoomed into and annotated](media/collective-image-lab-demo.gif)

*First, 2,979 Christmas thumbnails from YouTube, opened from one JSON file and arranged by similarity. Then a shared collection from **Collections**: arranged, zoomed into and annotated (loading sped up). See also the [version 1.0.0 demo](https://github.com/user-attachments/assets/0eb84e1a-dcc1-441d-99d1-5bdc64c4a5a7).*

Collective Image Lab arranges **up to 3,000 images** in your browser: by colour and layout, by what is pictured, by hue, or by their metadata. Load your own images or open a shared collection, zoom in, and annotate what you find. It was made for the Digital Methods Labs at King's College London, as a hands-on way into what "similarity" means to different methods.

Everything runs in your browser; the page uploads nothing.

## Visualising metadata

![Collective Image Lab: 795 YouTube thumbnails positioned by date and views, then grouped by video category and tags, annotated, and arranged as a bee swarm by views](media/collective-image-lab-metadata.gif)

*795 Christmas thumbnails from YouTube with their metadata. First by date and views; then by video category and tags, where an image with several tags appears in each group; last, a bee swarm by views.*

**Metadata** gives each image a place on X and Y from the columns of your own data: dates, numbers, categories, tags, or words in a text. See [how it works](#metadata).

Made with ♡ & ✨ by Janna Joceli Omena
Background image: Paweł Czerwiński, Unsplash.

## How to cite

If you use Collective Image Lab in your research or teaching, please cite the version used:

> Omena, J. J. (2026). *Collective Image Lab* (Version 2.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24206570

This DOI covers all versions and opens the latest one. Each version also has its own DOI, listed on that page (version 1.0.0: https://doi.org/10.5281/zenodo.24206571).

GitHub's **Cite this repository** button (from `CITATION.cff`) gives the reference in other formats.

## Changes since 2.0.0

- **Clearer groups in Similarity and Content.** With the earlier settings, a varied collection of a few hundred images filled an even disc. The new settings are described under [Similarity](#similarity--t-sne). Arrangements made with version 2.0.0 or earlier are not directly comparable with new ones.
- **Repeated images** are compared once, and the canvas shows how many images are unique.
- **The Lab stays on Similarity** when a file brings metadata. Choose Metadata when you want it.
- **More than 3,000 images:** choose the first 3,000 or a random 3,000, for your own images and for published collections.
- **New collections:** "What is Christmas? I YouTube 2026", with 700 video thumbnails, and a second version with 3,819 images, where a video appears once for every search result it came up in.

## What's new in 2.0.0

- **Metadata arrangement:** choose a column for X and one for Y, and every image moves to its place. Leave one side empty for a bee swarm.
- **Columns are recognised** as dates, numbers, lengths of time, categories, tags or text, in many formats. **Check how the columns were read** shows the result and lets you change it.
- **Images and metadata together:** open a JSON file or an enhanced CSV from [ImgNetMaker](https://jannajoceli.github.io/imgnetmaker/), or add a CSV to a folder of images. The Lab finds the column that names the files.
- **Images with several tags** appear in every group they belong to. Point at one to see all its copies.
- **Move images** and **Annotate** work here too. Each choice of columns keeps its own annotations.
- **Save layout** adds the two chosen columns.

## What's new in 1.1.0

- **Up to 3,000 images** in Similarity, Content and Hue (before: 500 in Hue, 250 in Similarity and Content).
- **JSON files:** open a whole collection from one file with the images as data URLs. [ImgNetMaker](https://jannajoceli.github.io/imgnetmaker/) makes it from a folder or a CSV of image links.
- **Clusters stay as computed.** Images keep their t-SNE positions, overlaps included.
- **A closer look:** zoom in until one image fills the canvas, point at an image to bring it forward, or drag images aside with **Move images**.
- **Annotate** with circles, freehand lines and text, saved with the picture and in the layout file.
- **Undo**, one step at a time.
- Donating images now sits in **Collections**, where shared images are.

## Licence

The original Collective Image Lab software code and associated documentation are released under the **MIT License**. See [LICENSE](LICENSE). Copyright (c) 2026 Janna Joceli Omena.

This software licence **does not extend to contributed images or third-party materials**:

- **Student-contributed images** in published collections are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**, with attribution to "5AAVC200 Digital Methods, King's College London". See [collection information](info.md).
- **The background photograph** is credited to Paweł Czerwiński (Unsplash) and is subject to its applicable image licence.
- **Collections gathered from platforms or websites**, where present, are not under CC BY 4.0. The Lab says so when one is opened.
- **External libraries, pretrained models and other third-party components** remain subject to their respective licences and terms.

## URLs

- Public lab: https://jannajoceli.github.io/collective-image-lab/

- Tutorial: https://jannajoceli.github.io/collective-image-lab/tutorial.html

- Video: [https://youtu.be/GIaSSKGoiKo](https://youtu.be/GIaSSKGoiKo)

## Capacity

The recommended supported capacity is **3,000 images per collection/canvas**:

- **Hue:** up to 3,000.
- **Similarity:** up to 3,000. It compares every image with every other, so very
  large collections take around 20 seconds or more.
- **Content:** up to 3,000. A model reads every image first, so the first run can
  take a few minutes for large collections.
  The first use in a session also needs a network connection, to download the
  small pretrained model that reads each image's content.
- **Metadata:** up to 3,000 images. Images with several tags are shown more than once and count once.
- **Lab uploads:** a folder, a JSON file with the images as data URLs (opens faster),
  a CSV, or single images, up to 3,000 in all.
- **Larger collections:** the Lab asks whether to use the **first 3,000** images or a
  **random 3,000**. "First" follows the order of the JSON or CSV file, or the file names
  of a folder. "Random" is a sample from the whole collection, and the same collection
  always gives the same sample. The choice is shown under the collection's name.

The JSON file can be made with [ImgNetMaker](https://jannajoceli.github.io/imgnetmaker/)
from a folder or a CSV of image links. Any list of records in which one field
holds an image as a data URL also works, for example:

```json
{"images": [{"name": "a.jpg", "data": "data:image/jpeg;base64,...", "metadata": {"date": "2026-12-24", "tags": "tree,snow"}}]}
```

`metadata` is optional.

JPEG, PNG, WebP and GIF files are accepted. GIF animations remain animated for
viewing; Hue and Similarity are calculated from a representative static frame.

## How a collection becomes shared

Each participant's Lab runs only in that participant's browser. The seminar lead
cannot automatically access those local images. Participants must submit their
chosen originals through the donation form in **Collections** (or send them to the lead by another
agreed method). At the end of the session, the lead downloads the submissions
into one folder and passes it through the authorised publication workflow. The
public **Collections** view then lists the published collection.

New collections receive a timestamp ID automatically, while the chosen name is
shown in the public collection browser. Collections are ordered by creation
time, newest first, without being tied to lab days or class times.

## How the image arrangements work

### Similarity · t-SNE

**Similarity** uses **t-distributed Stochastic Neighbor Embedding (t-SNE)**, a dimensionality-reduction technique designed to visualise relationships in high-dimensional data.

Each image is represented numerically by the Lab. t-SNE compares these representations and creates a two-dimensional map that tries to preserve **local neighbourhoods**: images that are more similar in the original feature space tend to appear closer together, while less similar images tend to separate.

The resulting clusters can therefore be used for **exploratory analysis**: look for groups of images, recurring visual characteristics, unusual neighbours and outliers.

A t-SNE map should not, however, be read as a precise geographical map of similarity. It is particularly useful for examining **which images become neighbours**, but the exact distances between clusters, their relative sizes and their overall positions should be interpreted cautiously. t-SNE is also stochastic, so repeated runs can produce somewhat different layouts while preserving similar local relationships.

In the Collective Image Lab, images are shown at their t-SNE positions, so thumbnails in dense clusters overlap. Pushing them apart would dissolve the clusters. To see what lies underneath, zoom in (distances grow faster than thumbnails), point at an image to bring it forward, or switch on **Move images** and drag it aside. Moved images are marked in the file from **Save layout**, so the computed arrangement and the reader's changes stay distinguishable.

**Annotate** adds circles, freehand lines and text to the canvas. They are part of the picture from **Save view**, and the `annotation` column in **Save layout** names the circles or closed shapes each image falls inside.

**In short:**
`image features → similarity relationships → t-SNE → 2D neighbourhood map`

**Supported capacity:** up to **3,000 images**. The layout runs in the background of the page. Attraction uses each image's nearest neighbours, as in van der Maaten (2014); repulsion is computed exactly over all pairs.

**Settings, for Similarity and Content:** perplexity 8 (22 up to version 2.0.0), 700 iterations, early exaggeration 12 for the first 200. After that the attraction stays slightly stronger than in standard t-SNE, by a factor of 1.5 for Similarity and 1.8 for Content (1 is standard; see Böhm, Berens & Kobak, 2022). This makes groups more compact. It also makes the gaps between them look larger than the differences between the images are, so read a gap as a prompt to look closer, not as a measurement. Content vectors are scaled to the same length first, so they are compared by direction (cosine distance).

**What this changes:** in a test with 700 YouTube thumbnails, we counted how many of each image's 10 closest matches in the original features were also among its 10 closest on the canvas. Content went from 34% to 37%, Similarity from 25% to 23%. Most close matches are therefore not next to each other in any single map: run the arrangement again, and open the images, before drawing a conclusion.

**Repeated images:** Similarity and Content compare each unique image once and put its copies in the same position, on top of each other. Otherwise the nearest neighbours of an image would mostly be its own copies. The canvas then shows a note such as "3,000 images, 727 unique".

### Content · MobileNet embeddings

**Content** also uses t-SNE, but changes what goes into it. Where **Similarity** describes each image purely by colour — a 12×12 grid of pixel values plus a hue histogram — **Content** instead passes each thumbnail through **MobileNet**, a small convolutional neural network pretrained to recognise a broad vocabulary of everyday objects and scenes. Rather than reading MobileNet's final classification (its best guess at "cat" or "flower"), the Lab takes the layer just before that decision: a roughly 1,000-dimension description of what the network noticed in the image. That description, not a colour histogram, is what t-SNE then maps into two dimensions.

The practical difference shows up in what counts as a "neighbour." Two images with a similar colour palette but very different subjects — a portrait shot against green foliage, say, and a photograph of a forest — can end up close together under **Similarity**, because it never looks past colour. Under **Content**, they are far more likely to separate, because the underlying representation is closer to *what is depicted* than *what colour it is*. Conversely, images that look quite different in palette but share a subject (two portraits under different lighting, say) are more likely to end up as neighbours.

Content is therefore useful for asking a different question than Similarity does:

> **Which images resemble one another in subject and composition, independent of colour palette?**

Comparing **Similarity** and **Content** side by side on the same collection is a way of making that distinction concrete: the same images, organised by two different notions of "alike," rarely produce the same map.

The model (a few megabytes) is downloaded from a public CDN the first time Content is used in a session; after that, everything runs locally in the browser, the same as Similarity and Hue — images are not sent anywhere to compute this. Because of that one-time download, the first Content run in a session needs a network connection and takes a little longer than later runs or than Similarity.

**In short:**
`image → MobileNet (pretrained CNN) → content embedding → t-SNE → 2D neighbourhood map`

**Supported capacity:** up to **3,000 images**.

### Hue

**Hue** arranges images according to their dominant colour hue rather than their similarity across multiple visual features.

Hue describes the basic colour family of a colour, such as red, yellow, green, cyan, blue or magenta. It can be represented as a position around a circular colour wheel from 0° to 360°. Images with related hues are therefore positioned near one another according to this colour dimension.

Unlike t-SNE, Hue is not attempting to discover clusters or multidimensional similarities. It deliberately asks a much simpler question:

> **How does this image collection organise itself when colour becomes the organising principle?**

This can make colour patterns, repetitions, transitions and contrasts within a collection immediately visible. Comparing **Similarity** and **Hue** is therefore also methodologically useful: the same image collection can produce very different visual structures depending on which feature is used to organise it.

**In short:**
`image → colour measurement → hue → colour-based arrangement`

**Supported capacity:** Hue can arrange up to **3,000 images**.

### Metadata

**Metadata** does not look at the images at all. It places each one by what your data says about it, so patterns in the collection can be read against dates, platforms, authors or topics.

**Bringing the metadata in**

- **Already together:** a JSON file or an enhanced CSV from ImgNetMaker holds the images and their data. The JSON file has sharper images.
- **A folder and a CSV:** the Lab looks for the column that names the files: a file name, an ID that is part of the file name, or a link that ends in it. **Check the matching** shows which images found a row, and lets you choose another column. A folder that contains its own CSV is matched at once.

**Choosing the positions**

| Column | What happens |
| ------ | ------------ |
| Date, number, length of time | A scale. **By value** keeps real distances; **In order** gives each image the same space. Very uneven numbers, such as views, use a logarithmic scale. |
| Category | One group for each category. Beyond 13, the nine largest are shown and the rest are joined as "other". |
| Tags | One group for each tag you list, starting with the most common. An image with several tags appears in each group. |
| Text | One group for each word you list. Only whole words count. |
| Nothing | A bee swarm: images gather along the other axis. |

Inside a group, and across a bee swarm, images are only spread out so that they can be seen: that distance has no meaning. Images with no value stay in a strip of their own. Images that no longer fit side by side overlap; use **Move images** to look underneath, and press **Run** to put them back.

**In short:**
`image + its row of data → two columns → X and Y`

**Supported capacity:** up to **3,000 images**.

### Reading the four arrangements

The arrangements should be understood as different ways of *making a collection observable*:

| Arrangement    | Organising principle                                    | Useful for exploring                                                | Max images |
| -------------- | -------------------------------------------------------- | -------------------------------------------------------------------- | ---------- |
| **Similarity** | Relationships between colour/pixel-based representations | Neighbourhoods, clusters, colour-driven visual affinities, outliers  | 3,000      |
| **Content**    | Relationships between MobileNet content embeddings        | Neighbourhoods based on subject and composition, independent of colour | 3,000      |
| **Hue**        | Colour hue                                                | Colour patterns, gradients, repetition and contrast                  | 3,000      |
| **Metadata**   | Two columns of your data                                  | Change over time, uneven attention, groups by category, tag or word   | 3,000      |


### References

* van der Maaten, L. & Hinton, G. (2008). *Visualizing Data using t-SNE*. **Journal of Machine Learning Research, 9**, 2579–2605.
* van der Maaten, L. (2014). *Accelerating t-SNE using Tree-Based Algorithms*. **Journal of Machine Learning Research, 15**, 3221–3245.
* Böhm, J.N., Berens, P. & Kobak, D. (2022). *Attraction-Repulsion Spectrum in Neighbor Embeddings*. **Journal of Machine Learning Research, 23**(95), 1–32.
* Wattenberg, M., Viégas, F. & Johnson, I. (2016). *How to Use t-SNE Effectively*. **Distill, 1**(10). DOI: 10.23915/distill.00002.
* Sandler, M., Howard, A., Zhu, M., Zhmoginov, A. & Chen, L.-C. (2018). *MobileNetV2: Inverted Residuals and Linear Bottlenecks*. **CVPR 2018**, 4510–4520.
* Howard, A.G. et al. (2017). *MobileNets: Efficient Convolutional Neural Networks for Mobile Vision Applications*. arXiv:1704.04861.
* MDN Web Docs. *HSL colour notation* and *Hue*. Mozilla Developer Network.
