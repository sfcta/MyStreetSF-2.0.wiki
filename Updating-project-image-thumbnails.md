The citywide project thumbnails are not stored in the portal database, and therefore must be manually imported into the website. There is an script which does this for you, but the script must be run manually; it currently can't be set to run automatically, for a few obscure technical reasons.

## Set up your local computer before running the script

1. [Set up a local copy of the site itself](https://github.com/sfcta/MyStreetSF-2.0/wiki/How-to-build-MyStreetSF) for editing.

2. Install the [GraphicsMagick](http://www.graphicsmagick.org/) command-line image editing tool. GM takes care of cropping, resizing, and saving each photo as a compressed JPEG image. There are a few different ways to install GM:
   - If you are using the "WSL" Windows Subsystem for Linux, type `sudo apt install graphicsmagick` and you're done.
   - Otherwise install the latest release from the [GraphicsMagick](http://www.graphicsmagick.org/) website.
   - I think on Mac you can probably get it from homebrew.

3. Make sure you can run GM from the commandline; try typing `gm` to test. If it isn't found you need to add the GM binary folder to your system path. 

4. In the project folder, edit the bash script in `scripts/crop-project-photos.sh` -- at the top of the file is a line with `SRC_FOLDER` which must be changed to point to your source folder path that contains the full-size images. Note that this is a BASH script, not a Windows batch file, so it is expecting Unix-style paths.
   - For example, if my images are all in `C:\Users\Billy\Desktop\images` then I change the line to
     - `SRC_FOLDER=/c/Users/Billy/Desktop/images`

With that edit completed, you should now be able to run the script.

## Running the image cropping script

1. Open up Bash terminal. On regular Windows the easiest way to get there is to run `Git Bash` from your start menu, assuming that you installed Git for Windows. On WSL and on Mac, you are already at a bash prompt when you open a Terminal/WSL window.

2. cd into the SCRIPT subfolder of your local MyStreet copy -- for me this is 
   - `cd ~/MyStreetSF-2.0/scripts`

3. Run the script! In just a few seconds, this should store all the new thumbnails in `~/MyStreetSF-2.0/project-thumbnails`
   - `./crop-project-photos.sh`

4. Review your changes locally at http:localhost:8080  -- if you quit the dev server, restart it with `npm run dev` first.

5. If everything looks good, you can now check those into Git 
   ```bash
   cd ..
   git add . 
   git commit -m "new thumbnails!"
   git push   
   ```

6. And finally, deploy the site. Note the `--force docs` is required, because we set Git up to deliberately ignore the built-site folder 'docs'. You have to --force it to really really push the built files to the live site. Only do this if you mean it! ;-) 
   ```bash
   npm run build
   git add --force docs
   git push
   ```

That was fun!





