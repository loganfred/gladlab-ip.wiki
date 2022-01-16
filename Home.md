# gladlab-ip wiki

The goal of this software is to streamline the tedious process of manually
cropping fungal microscopy z-stacks in the `.nd2` format.

## rationale

The workflow generally involves creating a max projection of the full z-stack
to get the general shape of the hyphae, drawing a couple ROIs, cropping them,
and filling the negative space with a suitable pixel value.

The messy, organic structures in play means that a human is still needed to
manually determine the ROIs, but the remainder of the process could be
automated.

## installation and set up

At least for now, the software shown is controlled using a command-line
interface. It uses the Anaconda distribution of Python to simplify the process
of downloading the correct dependencies.

1. Download the entire codebase.
2. Download the Anaconda Navigator.
3. Use the `environment.yml` file to obtain the correct python version and dependencies.
4. Open an instance of the conda virtual environment.
5. Launch the appropriate commands as explained below.

## explanation of workflow

The software is split into three distinct actions.

1. Prior computation of the thumbnails.
2. Drawing the ROIs
3. Batch cropping the images based on the ROIs.

Each of these actions are supported by a separate subcommand. You can get the
usage information by entering the following command.

```
(glad) > ./main.py -h
usage: main.py [-h] {thumbs,draw,postprocess} ...

positional arguments:
  {thumbs,draw,postprocess}

optional arguments:
  -h, --help            show this help message and exit
```

**NOTE:** Typically users should type `python main.py` instead of simply
`./main.py` as shown above. Subsequent examples will include the python
command. The command format shown above and in the usage printouts reflects how
it would be used on a Mac or Linux machine. Windows users should be sure to
include the python command.

The workflow is:

### 1. Use the `thumbs` command to generate thumbnails

The `.nd2` microscopy files in question are giant in resolution and filesize.
The idea behind a separate thumbnail generation step is that you can kick off
this operation ahead-of-time so that using the drawing application later will
be much more responsive. The drawing application can compute thumbnails
as-needed, but working with such large files can lead to 5-10 second load-times
for new images.

The thumbnails discussed here are, by default, 1/4 the XY resolution of the
originals. They are max-projections, so that only one image represents the full
XYZ footprint of the actual data (which can be several gigabytes). Running this
utility generates `*.json` files in the same folder as the original images.

Here is the usage information for the `thumbs` utility.

```
usage: main.py thumbs [-h] [-s SIZE] [-c CHANNEL] [-f] [-v] folder

Use this utility to pre-compute thumbnails. While the draw utility will run without this step, it will be
dramatically slower. This step can take a long time (minutes) depending on the size of the folder.

positional arguments:
  folder                Folder with nd2 files

optional arguments:
  -h, --help            show this help message and exit
  -s SIZE, --size SIZE
  -c CHANNEL, --channel CHANNEL
                        Numeric representation of the channel to be used. Commonly 0 or 1. Use -1 (default) for all
                        available channels.
  -f, --force
  -v, --verbose
```

By convention, arguments shown in brackets [] are optional.


```
python main.py thumbs -s 512 -c 1 --force --verbose ../FISH_wil/
```

The above command would create 512x512 images of channel 1 from the directory
of `*.nd2` files `../FISH_wil/`. These images are stored in a larger `.json`
structure that also contains metadata and other information that is used in the
drawing web app.

**NOTE:** By default the utility uses the 0 channel and creates 512x512 images. It
assumes a 1:1 aspect ratio. It was tested with 2048x2048 images and even
scaling (e.g.  512x512 is 1/4 of native 2048x2048). Importantly, the drawing
application looks for 512x512 images by default, so it is not advised to change
the scaling to something different.

### 2. Use the `draw` command to start a ROI session

The draw utility is a web application that is used to display thumbnails of max
projections and draw ROIs.

Here is the usage information for the `draw` utility.

```
usage: main.py draw [-h] [-p PORT] [-t] [-v] folder

Use this utility to draw ROI selections. Afterward, click the 'export' button to download a json file that will be
used with the 'postprocess' utility.

positional arguments:
  folder                Folder with nd2 files

optional arguments:
  -h, --help            show this help message and exit
  -p PORT, --port PORT
  -t, --tablet
  -v, --verbose
```

Use the `--tablet` flag if you intend to use a tablet (e.g. iPad with Apple
Pencil) for creating the ROIs. Without this flag, the webapp will not be open
to the local network and the QR code link will not work. For security reasons,
the default is to restrict the application to only the current computer.
Likewise, you can change the PORT (e.g. `http://<IP>:PORT`) if you want.

If the webapp does not load by default, you can always access it by going to
the following link:

http://localhost:8080

Where 8080 might change if that port is already in use or if you specified the
`--port` argument.

Within the webapp, select images on the right, change the channel and/or size
if needed, then hit the update button. This will populate the image on the
canvas.

You can draw on the image. Pressing the `clear` button will undo all the
drawings on the current image. Importantly, if you have opened a separate image
and made drawings on that image, those will still persist.

When all the ROIs have been drawn, click the `export` button to download a file
that contains all the information about the ROIs you have selected. This file
is taken as an input into the `postprocess` utility.

**NOTE:** currently tablet mode, accessed through the QR code present behind the
`tablet mode` button, does not synchronize with the computer. You will need to
start from scratch with drawing ROIs. For now, you will need to press the
`export` button on the tablet and manually move the `export.json` file that
downloads back onto the computer.

### 3. Use the `postprocess` command to execute all the cropping

Since the cropping operations will be conducted on the giant, original images,
these operations can take a while. For this reason there is a separate command
to start postprocessing so that you can do other things while the operation is
going on.

Here is the usage information for the postprocess command

```
usage: main.py postprocess [-h] [-d DEST] [-a] [-v] file

Use this utility to convert a downloaded json using the 'draw' utility into a series of cropped TIFF images.

positional arguments:
  file                  JSON file of export data

optional arguments:
  -h, --help            show this help message and exit
  -d DEST, --dest DEST  output folder
  -a, --all-channels    Crop ROIs for all available channels regardless of which ones were used to select the max
                        projection
  -v, --verbose
```

Use the `export.json` file obtained from the previous `draw` step for this
operation. It is often the case that users want draw a single ROI on one channel and have that be used to create an identical ROI on all other channels. Use the `-a` or `-all-channels` flag for this.

**NOTE:** at present, the negative space around the lasso is replaced with the
image `mean()`.