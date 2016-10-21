## Making demonstration videos

When making a video with DOSBox, use the [https://www.dosbox.com/wiki/Special_Keys CTRL+F5] key to record. Make sure to properly end the recording before closing the emulator to ensure the AVI gets written correctly. OSX users might want to set up a different key because the F-keys are reserved.

To get good quality on Youtube and other places, it's necessary to upscale the content. To keep the pixel art crisp, use nearest neighbor upscaling.

I use the following `ffmpeg` command to upscale a video for Youtube:

    ffmpeg -i in.avi -vf scale=iw\*8:ih\*8 out.mp4

This creates a 4x upscaled video using nearest neighbor.