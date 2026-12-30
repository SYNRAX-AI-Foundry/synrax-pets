# Two trials with the same masks

1. Check progress on Overview. Choose **Add dataset to project library** if
   the files are already cached. Browse photos in Gallery and explore labels
   in Data Explorer. Open Annotation Studio → Annotation Browser for reference
   masks, or Annotation Studio → Overview for the study. If model access
   is missing, ask the host operator to check the study runtime.
2. Use Oxford's trainval and test lists for membership only. Sort image IDs
   in each split by SHA-256 of the UTF-8 string `pets-v1:` plus the ID.
   Start with 40 trainval images and 20 test images. Hide filenames and labels
   from reviewers. Keep all patches from one photo in the same split.
3. Choose a training photo. Place the point inside the pet and select
   **Suggest with SlimSAM**. Paint missing areas and erase background.
   You can also use arrow keys and Enter. **Confirm animal mask** saves
   the orange area. Discard a draft to start over. Repeat across photos.
   Select **Train and test animal detector** when you have clear examples.
4. Freeze DINOv3. Resize the entire photo to 224 by 224 without cropping.
   Save one feature per 16 by 16 patch. Fit a linear classifier for animal
   versus background using patches with at least 80% or at most 20% mask
   coverage respectively. Skip mixed patches.
5. Return to each confirmed photo and choose **Save cat** or **Save dog**.
   Include both species. Choose **Train and test both classifiers**.
   Reuse the confirmed animal patches and fit a second linear classifier
   for cat versus dog. At test time average species probabilities over
   predicted animal patches. Count an empty prediction as a missed image.
6. Freeze predictions before opening Oxford labels. Score animal intersection
   over union on the test trimaps (1 pet, 2 background, ignore 3). Report
   species accuracy per photo and a confusion matrix. Save split IDs, model
   revisions, preprocessing, seed and classifier settings with each result.
   Switch between the photo, score overlay and Oxford reference. The overlay
   samples the reference at patch resolution; scoring uses full trimaps.
   Review the results before another run replaces the displayed report.
   Repeated checks on the same test set are for teaching. Avoid using them
   to tune the model and then claiming an independent accuracy estimate.

## Offline study runner

An operator can run this from the matching SYNRAX source checkout with
Python 3.13, Pillow, PyYAML, PyTorch and Transformers with DINOv3 support.
Use the local development project ID only on an isolated development host.

```sh
python -m development.pet_study PETS_REPO DOWNLOAD_CACHE DINO_DIRECTORY results.json --local-project PROJECT_UUID
```

The model directory must contain the approved weights as `model.safetensors`
and both configuration files. The runner checks archive and weight digests.
It reads the latest saved `animal` paint masks and Review answers. It fits
nearest-centroid linear heads on normalized features and uses a sigmoid
on each difference in squared distances. Scores are uncalibrated.
Use examples from both species. The output includes human annotations;
keep it private and choose a fresh output path each time.
