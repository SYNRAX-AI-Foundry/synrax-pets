# Oxford Pets

Import this blueprint as a new project for each trial. Use the same Git commit
for comparable trials. Leave all boxes clear to defer downloads, or choose
files when you import. Revisit Project settings to download or check files.
Requires a SYNRAX host with project downloads, image batches and approved sources.
After both dataset downloads finish, refresh setup and choose **Add 40 images
to Gallery**. Each fresh import uses the same sample and starts with no answers.

The six files total 1.01 GB. Allow about 1.20 GB for extracted data and
weights, plus 0.81 GB if keeping both archives. Features, runtime libraries
and outputs need extra space. Follow the [experiment guide](docs/guide.md).
In **Project settings → Project setup**, open **Oxford Pets study** after
adding the photos. Check model readiness, confirm masks and save species
there. Each training button starts a separate CPU run. Importing never trains.

## Sources

- Parkhi, Vedaldi, Zisserman and Jawahar, *Cats and Dogs*, CVPR 2012.
  [Oxford-IIIT Pet](https://www.robots.ox.ac.uk/~vgg/data/pets/):
  [images](https://thor.robots.ox.ac.uk/~vgg/data/pets/images.tar.gz) and
  [annotations](https://thor.robots.ox.ac.uk/~vgg/data/pets/annotations.tar.gz).
- [SlimSAM](https://huggingface.co/Zigeng/SlimSAM-uniform-50) and
  [DINOv3](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m):
  `model.safetensors` at the revisions in `synrax.yaml`. Obtain DINOv3
  access from Meta before use. Keep credentials outside the project.
  An operator must approve the sources and the offline study runtime.
  The guided study uses a fixed ViT-S/16 configuration and RGB preprocessing.
