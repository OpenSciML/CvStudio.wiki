# Create dataset for detection task

Learn how to build a dataset for detection tasks through PyTorchCV Studio. Once you build the detection dataset, you can use the **Models** module for develop an object detector model.

## Prerequisites

* A set of images to build your object detection dataset.

## Create a new dataset

In PyTorchCV Studio select the first option (Datasets) on the top left.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/datasets_option.png)

1. To create the dataset, click on add button. The **Create New Dataset** dialog box will appear.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/create_new_dataset.png)

2. Enter a name and description (optional) for the dataset and click **OK**.

3. The new dataset will appear in the Datasets window.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/dataset_list_object_detection.png)

4. You have different options to manage the dataset:

* **Delete dataset:** To delete the dataset from application.
* **Edit dataset**: To update the name and description.
* **Refresh dataset**: Refresh the size of the dataset based on the total size of the images associated.
* **Download annotations**: Download the annotations into a json file.

## Add images

1. To add images, double click in the **Dataset**, a new window will open.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/select_dataset.png)

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/dataset_detail_window.png)

2. **Drag and Drop** the files you want to add to the dataset. When the loading process is finished, you should see something like this.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/dataset_images.png)

3. In the dataset window you can:

* Delete an image.
* Zoom in/out an image.
* Edit the annotations associated to the image.
* Double click to add/edit annotations and assign a label.

## Labels and annotations

1. After the selection of the image, you must see a windows like this.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/image_detail.png)

2. In this option you can do:

* Create and edit labels.
* Create, edit and delete annotations.
* Assign labels to bounding boxes.
* Navigate over the data set images.

### Labels

1. In the right panel on tab **Labels** you create the labels for the dataset. To create one, **Right click** over the list and add the label.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/add_label_option.png)

2. The **Create New Label** dialog box will appear. Type a name and choose a color for the label you want to create.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/create_label_and_color.png)

### Annotate images

* You can add/edit annotations and assign labels to a specific image. 
* You can do annotations manually or auto-annotate images with a pretrained model to continue tagging the images by your own.

#### Manually tagging

1. Select the **box** option from the panel on the bottom and draw a box on the region of interest.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/select_box_option.png)

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/draw_box_on_image.png)

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/box_on_image.png)

2. **Right click** on the bounding box and select the label you want to assign.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/assign_label_to_bbox.png)

3. The color of the bounding box must change once you assign the label.

![](https://github.com/haruiz/PytorchCvStudio/blob/master/assets/images/wiki/image_bbox_annotated.png)