Welcome to the ulb-groundtruth-eval-odem-* wiki!

## Using the ground truth for training of OCR models

### Note

Most of the documentation here can also be used for other ULB ground truth:
- https://github.com/ulb-sachsen-anhalt/ulb-groundtruth-eval-odem-lat
- https://github.com/ulb-sachsen-anhalt/ulb-groundtruth-eval-odem-other

### Statistics

The GT data set contains 1026 pages with 39823 text lines.

### Image download

Either get the asset 
`ger.ocrd.zip` from https://github.com/ulb-sachsen-anhalt/ulb-groundtruth-eval-odem-ger/releases/tag/v1.0.0 or use OCR-D to download the images.
```
wget https://github.com/ulb-sachsen-anhalt/ulb-groundtruth-eval-odem-ger/releases/download/v1.0.0/ger.ocrd.zip
unzip ger.ocrd.zip
# images are now in data/OCR-D-IMG
```

or
```
cd data/*
ocrd workspace validate -a
# images are now in data/*/OCR-D-IMG
```

**Note**: the image names and their location does not fit the image names in the PAGE XML files.

Try to clean the image names in the PAGE XML files:
```
cd data/*/GT-PAGE
# Remove prefix MAX/ from image names.
perl -pi -e s/MAX.// *.xml
# Replace PNG images by JPEG images.
perl -pi -e s/png/jpg/ *.xml
perl -pi -e 's/urn.*_urn/urn/' *.xml
for xml in *.xml; do fn=${xml/.gt.xml/.jpg}; grep -q $fn $xml || echo $fn; id=$(echo $fn | sed s/+/:/g); id=${id/_ger.jpg/}; dl=$(git grep -A1 $id ../mets.xml|grep -o 'IMG_MAX_[0-9]*'); ln -sv ../OCR-D-IMG/$dl.jpg $fn; done
```

**Note**: The image heights are larger than the values given in the PAGE XML files, maybe because the images contain a footer which was not part of the original images.

### Extract lines
```
mkdir -p gt; for xml in $(find data/*/GT-PAGE -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

**Note**: Two text lines could not be extracted because the first one does not have any text on the line level, although there is text at the word level while the second one does not have any text:
- data/ger/GT-PAGE/urn+nbn+de+gbv+3+1-724074-p0061-4_ger.jpg_line_1650867207157_649.txt
- data/ger/GT-PAGE/urn+nbn+de+gbv+3+1-792620-p1008-8_ger.jpg_line_1692090011811_943.txt

## GT-Analyse und -Aufwertung

### Transcription differences found by Tesseract OCR
verſicheit / verſichert, ſchamrorh, Deutſchen / deutſchen, meinemSegen / meinem Segen, LP / LP.
Jdee / Idee, Jhr / Ihr, Jch / Ich, Jſraeliten / Iſraeliten, Jngber / Ingber (Ingwer?)
Gaͤnſe ⸗ Stall / Gaͤnſe⸗Stall, 1Joh / 1 Joh, baldigeZuruͤckkunfft / baldige Zuruͤckkunfft,
Galtlaͤa / Galilaͤa

### Zu prüfen
glaͤubten / glaubten, ſieng / fieng, dielen / dieſen, und / unnd
D. / H.

ober / oder