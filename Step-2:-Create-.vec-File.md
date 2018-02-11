# What is a .vec File?
.vec files are used as the input to cascade classifier trainers. They contain all of the positive images used in training. To generate .vec files, you have to use the opencv_createsamples tool.
# Two Methods: Generate Samples and Using Natural Data
As explained previously, there are two ways to train cascades, with natural data and generated data. Natural input data is just raw, annotated images, while generated data is created by using the opencv_createsamples tool to create new positive images by randomly rotating cropped positive images on small sections of background. I have found that natural samples are significantly better than generated samples, but generated samples are a great way of first learning how to create cascades. (I know i'm repeating this, its just that it's really important)
## Natural Data
To create your .vec file with natural data,
## Generated Data