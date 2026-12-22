# AI OCR Reader

**Computer vision · Optical character recognition**

[![AI OCR Reader concept showing the source page and recognized text](https://raw.githubusercontent.com/AbdulWasay0/My-Portfolio/main/public/OCR%20Reader%20.png)](https://my-portfolio-self-delta-58.vercel.app/)

I built AI OCR Reader to turn text in photographs into text a person can copy or read with assistive software. The project uses **Python, OpenCV, EasyOCR and PyTorch**.

## From pixels to text

1. **Prepare the image.** OpenCV handles the image before recognition.
2. **Locate text.** The detection stage identifies regions that contain words or lines.
3. **Recognize characters.** EasyOCR uses PyTorch models to turn those regions into text.

A useful way to evaluate this pipeline is to compare a clear page with a photo taken at an angle or in uneven light. If a line disappears, checking whether the detector found it helps distinguish a missed region from an incorrectly recognized word.

In [AI Lens](https://github.com/AbdulWasay0/AbdulWasay0/blob/main/projects/ai-lens.md), OCR serves a second purpose. It gives the voice interface text to read from signs in the user's surroundings.

[Portfolio](https://my-portfolio-self-delta-58.vercel.app/) · [Back to my profile](https://github.com/AbdulWasay0)
