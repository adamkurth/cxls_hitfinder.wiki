# Image Directory Tree

images/
- data/
- labels/
- peaks/
- preprocessed_images/
- processed_images/

# Reformatting Default Images
To reformat the generated h5 images: 
```bash
./scripts/reformat-h5-sh-err-out.sh images/peaks/
```
where peaks is the raw generated h5 directory. 

Note that preprocessed_images is not unused folder.

To process the images and create labels:
```python
python cnn/src/process_images.py
```

This will populate the folders `images/processed_images` and `images/labels`.
