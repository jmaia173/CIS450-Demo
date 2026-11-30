# Final Project

## Description
PrivacyShield is a web app for sharing photos safely. Users upload an image, and it automatically detects faces and blurs, pixelates, or blacks them out. Users can also draw boxes to hide anything else, such as license plates or documents. The app reads hidden EXIF metadata like GPS location and camera details, shows what the photo exposes, and returns a cleaned download.

The code is in `app.py` (Flask + OpenCV, run with the `Dockerfile`). My early prototype script is in `proto/`, and the original course template is in `template/`.

## Design

### Approach
I am building PrivacyShield on top of the provided Flask and Docker template, keeping its structure: a web page served on the port from the `PORT` environment variable, a root route `/`, and OpenCV for the image processing. The app has three parts. First, face detection uses OpenCV's built-in Haar cascade classifier, and each detected region can be blurred, pixelated, or covered with a black box. Second, users can draw their own boxes on the preview to hide anything the detector misses, such as license plates. Third, the Pillow library reads EXIF metadata, and the app reports what the photo reveals (especially GPS location) and returns a cleaned copy without any metadata.

The free Render tier limits the app to 512 MB of RAM and 0.1 CPU, so I chose lightweight methods and designed around those limits. Haar cascades are much cheaper than a neural network. Uploads are resized to at most 1600 pixels on the long edge before processing. Images are processed in memory and never saved to disk, which avoids the template's shared `static/original.jpg` problem and fits a privacy tool that should not keep user photos. I decided not to promise automatic license plate detection because OpenCV's built-in plate cascade is trained on Russian plates, so manual boxes are the more reliable option.

### Prototype findings
I wrote a small prototype script that detects faces with an OpenCV Haar cascade, blurs them, and prints a photo's EXIF metadata including GPS. While setting it up I found that OpenCV 5 no longer includes the Haar `CascadeClassifier` in its main package, so I pinned `opencv-python-headless<5` for the project and used a clean virtual environment. I tested it on 4 of my own photos, and the detector found and blurred the faces in all of them. However, the fixed blur strength I used left faces partly recognizable. Because of this, the final app scales the blur strength to the width of each face and also offers pixelate and black box options, which hide a face more securely than blur. I also noticed that iPhone photos are HEIC files, which OpenCV cannot read, so the final app adds HEIC support with the `pillow-heif` package.

### Implementation
All the code is in `app.py`, and every function and every section inside a function has a comment. The main pieces are:

- `read_metadata`, `dms_to_degrees`, `clean_value`: read EXIF with Pillow, convert GPS degrees/minutes/seconds to decimal degrees, and build the exposure report (risk High, Medium, Low, or None).
- `prepare_image`: opens the upload (JPEG, PNG, or HEIC), fixes the phone rotation with `exif_transpose`, and shrinks it to at most 1600 px.
- `detect_faces`: runs the Haar cascade on an 800 px grayscale copy (`equalizeHist`, scaleFactor 1.1, minNeighbors 5) and maps the boxes back to full size.
- `pad_box`, `hide_region`, `protect_regions`: pad each box, then blur (kernel scales with the box width), pixelate, or black-box it. Strength 1-10 controls how strong the effect is.
- `parse_regions`, `read_options`: clean the boxes and settings that come from the browser (bad JSON, boxes outside the picture, and more than 50 boxes are handled).
- `to_data_uri`: encodes the images as JPEG data for the page. A new JPEG has no EXIF, so the download contains no metadata.
- Routes: `/` (page), `/process` (upload, metadata report, face detection), `/refine` (re-applies hiding with an edited list of boxes, returns JSON), and a 413 handler for files over 8 MB.

**Draw-your-own boxes.** After a photo is processed, the Original preview has a canvas on top of it. Dragging draws a new box, clicking inside a box removes it (useful for a false detection), and "Apply boxes" sends the preview photo plus the box list to `/refine`. The server returns the new protected photo and keeps nothing, so the app stays stateless.

### Findings during implementation
- **Sideways and missed faces.** An iPhone group photo had 4 faces, but only 1 was detected. I first suspected double rotation from `pillow-heif` plus `exif_transpose`, but the original and protected photos had the same orientation as the photo on my phone, so that was not the cause. I then tried, on that same photo: rotated copies at -30, +30, -60, and +60 degrees, the profile-face cascade and its mirror, the `alt` and `alt2` frontal cascades, and a lower `minNeighbors`. None found the missing faces; rotation produced only false boxes, and `alt2` and `minNeighbors` 2 added false hits on the back of a head. The missed faces were cropped at the edge of the photo, looking down, or turned away, which Haar frontal detection cannot handle. Rotation passes would also cost extra CPU on the free tier, so I kept the cheap detector and added the manual boxes.
- **Speed on the free tier.** Running Docker with `--cpus=0.1 --memory=512m`, `/process` took 16.9 s and `/refine` took 2.8 s. Profiling showed that decoding a 12 MP HEIC is the most expensive step (about 0.6 s versus 0.1 s for a JPEG with no CPU limit), while detection and hiding take well under a second. `/refine` is much faster because it skips decoding of the original upload and detection.
- **OpenCV 5.** `opencv-python-headless` is pinned below version 5 because OpenCV 5 removed the Haar `CascadeClassifier`.
- **Fixed blur.** A fixed blur strength left faces recognizable, so the kernel now scales with face width.

### Web links used
- OpenCV Cascade Classifier tutorial: https://docs.opencv.org/4.x/db/d28/tutorial_cascade_classifier.html
- Pillow `Image.getexif` documentation: https://pillow.readthedocs.io/en/stable/reference/Image.html
- pillow-heif (HEIC support): https://github.com/bigcat88/pillow_heif
- Render free tier limits: https://render.com/docs/free
- Flask documentation: https://flask.palletsprojects.com/

### AI usage
I used the Claude chatbot (Anthropic) the whole way through.

**Design phase.** I asked it to suggest project ideas that are useful in the real world and fit Render's free tier, and I chose PrivacyShield from its suggestions. I also asked it to help me write a prototype script for face detection and EXIF reading and a design plan that fits the 512 MB RAM limit. When the prototype failed with a missing `CascadeClassifier` error, I used it to troubleshoot, which led me to the OpenCV version problem.

**Implementation phase.** I gave Claude my course requirements, my `app.py`, `Dockerfile`, and `requirements.txt`, and asked it to work step by step and give me complete files with a comment on every function. It helped me:
- write and revise `app.py`, including the HEIC support, the metadata report, and the three hiding modes;
- diagnose the missed-faces problem by testing rotation, the profile cascades, and other settings on my photo, which showed the cause was not rotation;
- design and write the draw-your-own boxes feature and the `/refine` route, and check the box input from the browser;
- measure which steps are slow on the free tier, and run my code in a test environment (the Flask test client and a headless browser) before I tried it in Docker;
- plan my scrum updates and write this README.

I ran each version in Docker myself, tested it with my own photos, and checked the results before committing. I read and can explain every function.

## Test
I tested the app by running it in Docker (`docker build -t app .`, then `docker run -p 80:80 app`) and opening http://localhost. The timing tests used `docker run --cpus=0.1 --memory=512m -p 80:80 app` to imitate Render's free tier.

### 1. Solo photo
I uploaded a photo of one person. The face was detected and hidden. Result: it worked perfectly.

![Solo photo](media/01-solo-photo.png)

### 2. Group photo with faces forward
I uploaded a group photo where everyone faces the camera. Every face was detected and hidden. Result: it worked perfectly.

![Group photo](media/02-group-forward.png)

### 3. Photo with GPS location (exposure report)
The photo I first tried did not contain a GPS location, so I made a copy of one of my photos with GPS tags added using a short Pillow script (latitude 45.52 N, longitude 122.675 W). The report showed "High exposure" with the message that it shows exactly where the photo was taken, listed the coordinates 45.52, -122.675 with a map link, and said the protected copy contains none of the tags. Result: it worked properly.

![GPS report](media/03-gps-report.png)

### 4. Photo without GPS (exposure report)
I uploaded an iPhone photo that has no GPS location. The report showed "Low exposure" with the message that it shows the camera model and when the photo was taken. It listed the camera maker (Apple), camera model (iPhone 12), software, date taken, date modified, and lens, and it said 46 metadata tags were found in the original file and the protected copy contains none of them. Result: it worked properly, and no location was reported.

![No GPS report](media/01-solo-photo.png)

### 5. The three hiding modes
I protected the same photo with Blur, Pixelate, and Black box. All three modes hid the faces. Result: it worked properly in all three modes.

![Blur](media/01-solo-photo.png)
![Pixelate](media/06-mode-pixelate.png)
![Black box](media/07-mode-box.png)

### 6. Strength slider (3 versus 9)
I protected the same photo with the strength slider at 3 and at 9 in the same mode. Both settings hid the face and the slider changed the effect. Result: it worked properly.

![Strength 3](media/08-strength-3.png)
![Strength 9](01-solo-photo.png)

### 7. iPhone HEIC group photo (known limitation)
I uploaded a HEIC group photo of 4 people with some faces cropped, looking down, or turned away. The HEIC file loaded and the orientation was correct, but the automatic detector found only 1 of the 4 faces. This is a limit of the Haar frontal detector (see Findings during implementation), and it is why the manual boxes exist.

![HEIC missed faces](media/11-manual-boxes.png)

### 8. Draw-your-own boxes
On the same HEIC photo I drew boxes over the missed faces and pressed Apply boxes. The Protected photo updated with all the faces hidden, and the `/refine` request took 2.8 s at 0.1 CPU. The screenshot also shows the request times in the browser's Network tab.

![Manual boxes](media/11-manual-boxes.png)

### 9. Speed on the free-tier limits
With `--cpus=0.1 --memory=512m`, `/process` took 16.9 s and `/refine` took 2.8 s (see the Network tab in the screenshot for test 8). Because the free server is slow, the first upload can take a while.