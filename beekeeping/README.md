# Can a small AI model spot the queen bee?

*An AI case study in beekeeping by Andraž*

On one of the photos I tested, my model gave me six places to look for the queen. I only wanted one.

The box with the highest score was the one that matched. So I tried a simple change. What if I only showed the best guess for each photo?

| Six suggestions | No suggestions |
| --- | --- |
| ![Bees on dark comb with the marked queen at the top left](frame-2630.jpg) | ![Bees on light comb with the queen to the left of centre](frame-2414.jpg) |
| The highest score went to the bee with the small red mark in the top left corner. | The label puts the queen about a quarter of the way in from the left, halfway down. The model missed her. |

## Why I ran it locally

I wanted a beekeeper to be able to take a photo of a frame and zoom straight in on the bee worth checking, even without a signal at the hive.

I used YOLOv8n, a small object detector. I trained it in the cloud on Modal, but the trained weights are only **6.3 MB**. Once I had the model and the software installed, I could run it on my PC without uploading the photos. On a Ryzen 7 2700X CPU, the median prediction took **0.17 seconds** per image after the first run. That timing starts with the photo already loaded.

## How many boxes did I actually need?

I combined two datasets and ended up with 14 categories, including bees, queens, queen cells and Varroa mites. For this test I only looked at queens. I ran all 688 test images through the model. Just 21 had a queen labelled, one per image.

I tried three ways of displaying the same predictions.

| What I’d show on screen | Boxes to check | Labelled queens found | Labelled queens missed |
| --- | ---: | ---: | ---: |
| Every box scoring at least 0.10 | 47 | 14 | 7 |
| Only the top box if it scored at least 0.10 | 21 | 14 | 7 |
| Only the top box if it scored at least 0.50 | 10 | 10 | 11 |

**I could remove 26 boxes and still find the same 14 queens.** Raising the score cutoff to 0.50 also got rid of four correct suggestions. So I’d keep the lower cutoff and show one place to zoom in.

Of the seven misses at 0.10, four photos got no suggestion. In the other three, the best box didn’t overlap the label enough to count. One came close, with an overlap score of 0.48 against my cutoff of 0.50. The model also suggested a queen in four images that had no queen label.

## What I’d try at the hive

I’d keep the original photo on screen and let the beekeeper tap the box to zoom in. If the model came up empty, I’d leave the photo as it was. The second photo above is exactly why I wouldn’t put “No queen” on the screen.

I’d test this next with fresh phone photos from different hives. Some queens in these photos have a coloured mark on their back. I’d like to see how often the model finds an unmarked queen and whether the suggestion actually saves the beekeeper time.

### Test details

I used one pass per photo at an input size of 960 pixels. I counted a match when the overlap between the predicted box and the labelled box covered at least half their combined area (IoU ≥ 0.50). The 21 queen photos were only 224 × 224 pixels each. This was a test on saved images, so the results tell me very little about a live inspection or how fast it would run on a phone.

The [results by image](queen-results.csv) include every test image with a queen label or a queen prediction at 0.10. The other 663 had neither. I picked the display settings after seeing these results, so I’d want to check them on new photos.

I used [Bees v5 by Andrew Hofer](https://universe.roboflow.com/andrew-hofer-1qh7e/bees-ytrmp/dataset/5) and [Insects in Beehive v2 by Anannya](https://universe.roboflow.com/anannya-c7n8q/insects-in-beehive), both under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The two photos are unchanged test images from Bees v5 (IMG_2630 and IMG_2414).
