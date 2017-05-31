# What Is The Drentsoft Card Resizer (DCR)?
DCR is a tool to help developers creating digital card games to quickly batch process card textures. If you have multiple card types that need processing into various resolutions this tool should help.
# Why DCR?
Having worked on a couple of card games now I finally got fed up with the workflow for getting cards into a digital version. These are the workflows I've had to use.
## Workflow 1
* Card layout designed in Adobe Illustrator
* Save For Web and Device for each required resolution (in my case 3 resolutions per file)
* If needed go into Windows/Photoshop and rotate the exported images.
## Workflow 2
* Card layout designed in Adobe Illustrator Import into Adobe Indesign, use as template for all cards.
* Export all cards into single PDF document Open each card in Photoshop Save for Web and Device for each required resolution
## General Workflow Issues
Each time the game goes through an iteration this can result in hundreds of operations that can take up to an hour on even a simple game depending on how many resolutions, card types, distractions and easy-to-make mistakes. Generally speaking if you're working on a game that will go to print and a digital version you will have a solid rectangle image created by the publishing app (Illustrator/Indesign) and then will have to add some sort of mask to the exported png/jpg/tif image. You will likely have to do this for every card individually. This is a lot of extra work. I got fed up with this and wanted a little program that could quickly do all these operations for me in as few clicks and with as little typing as possible. That's where DCR comes in.
# How To Use DCR
## Masks
Masks are loaded outside of a specific resize to save having to find the file in your OS every time you create a new job/resolution. This also allows you to keep a list of masks for different shaped cards, maybe some are rectangles with rounded edges and some are hexagonal tile pieces etc.
## Jobs
There are currently two types of job you can process with DCR.
### PDF Jobs
As you may be designing your cards in a program like Adobe InDesign that's designed to output print-ready PDFs, DCR can take a multi-page PDF file and process them in one or more jobs to output the resolutions you need. One thing to note is that PDFs appear to always be saved in 72DPI so some calculations may be needed to get your expected native image resolution. An example would be if you have cards in a poker size, that's 2.5 x 3.5 inches. At the PDFs native DPI of 72 that gives us an output resolution 180 x 252 pixels. Obviously this is likely to be too small to be of use to you when exporting HD textures for a game. Now, if you're using InDesign so you can output to print you'll likely have designed the documents at 300DPI. This would give a native resolution of 750 x 1050 pixels which if you're outputting a 1024 x 1024 texture or even a 512 x 512 will require much less work and look much nicer when output. In reality you don't need to calculate the actual original resolution, you can set any resolution but note that higher resolutions will take longer to process as you're rasterising a vector file.
#### Renaming Pages
By default a PDF will load with the pages named "Page_x" where x is the number of the page. You can rename the pages to get a usable output file name. You can either right click or double left click on a page to open a popup in which you can enter the page's new name. This works on either page list, rendered or ignored. You can add and remove pages from the PDF. Removed pages will not be rendered in the final output. One limitation of PDF jobs is that only one multi-page PDF can be loaded per job so if you have your cards spread across multiple PDFs you may need to use an additional PDF tool to combine them first*, for now you can just copy the job once it's set up, clear the PDF file and load the next PDF file to render them with the same settings. This was done for relative simplicity of the UI. I'm assuming that if you have multiple PDFs they're likely to be of different card types and need different operations. For example in my current game I have 3 decks, 2 portrait and 1 landscape. The landscape cards are in their own InDesign file and therefore get output to a distinct PDF that would need its own processing.

*If this is a popular request I may design a quick combiner tool but I'm assuming if you're using tools like InDesign etc you probably have access to Adobe Acrobat Pro and should be able to combine them in that.
#### Removing Pages From the Job
If you have some images that you don't wish to be processed, maybe you have multiple designs of the same card or have only updated 2 cards since the last iteration you can remove them from the job by adding them to the Pages To Ignore list. You can add/remove pages as you see fit so any accidental removals aren't a big issue.
#### PDF Issues
* One limitation of DCR regarding PDFs is that it uses the Apache PDFBox library which doesn't supply the same colour profiles as Adobe software, as such you may find some colours aren't quite accurate when using files generated from Adobe ICC profiles. In my experience this has been most noticeable with layered gradients.
### Image Job
You may find it easier if you use something like Photoshop or Illustrator to output a master bitmap image in png/jpg/tif format etc at the highest resolution you need then load the files into DCR and set your output modules and batch process them. The image job works much the same way as the PDF job except you can select multiple images at once to load. Currently you cannot rename the files as they're output as I assume most people will name them appropriately as they create the original files.
# Settings
The settings are rather basic, they allow you to choose whether to load an image job and or a PDF job when the UI loads. By default the UI loads with both blank jobs. Settings are saved in a settings.preferences file in the same folder as the jar file, this is created on first run.
# Possible Future Features
* Add ability to rename image files
* Ability to save job presets for specific projects
* Ability to choose which bouding box to use in PDF jobs. Currently it uses the default artbox but others may be useful in some scenarios.

I hope you find DCR a useful, time saving experience.