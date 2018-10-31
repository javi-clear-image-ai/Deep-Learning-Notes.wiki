# Training a model with [Detectron](https://github.com/facebookresearch/Detectron):

_Let's start with some introductory links:_

**From: Detectron - FAQ (Frequent Asked Questions)**
[FAQ)](https://github.com/facebookresearch/Detectron/blob/master/FAQ.md#q-how-do-i-use-detectron-to-train-a-model-on-a-custom-dataset)

Q: How do I use Detectron to train a model on a custom dataset?

A: If possible, we strongly recommend that you first convert the custom dataset annotation format to the COCO API json format. Then, add your dataset to the dataset catalog so that Detectron can use it for training and inference. If your dataset cannot be converted to the COCO API json format, then it's likely that more significant code modifications will be required. If the dataset you're adding is popular, please consider making the converted annotations publicly available; If code modifications are required, please consider submitting a pull request.


**And Citing @Vladimir Ilin comment on the next issue:**
[transform from pascal voc format to coco format for object detection only with custom data](https://github.com/facebookresearch/Detectron/issues/209#issuecomment-433452976)
"Add info about your datasets (paths to directories and json files) to file dataset_catalog.py and then specify datasets names in the config file (.yml) in TRAIN.DATASETS and TEST.DATASETS.
You can specify a value of TRAIN.SNAPSHOT_ITERS. It's a model checkpoint period and as said in core/config.py it depends on number of GPUs. I used only 1 GPU and also decreased the value to save a model more frequently.
And when you will run inference (it may or not be automatically after training) it will take names of classes from dummy_datasets.py so I changed it to get my class names on images." 

### So, basically, these are 4 basic steps required in order to train a Custom Dataset using Detectron:
- Dataset Conversions if needed: We need to convert the data set to COCO format. In our case, we had Pascal_Voc format, so we converted it to coco (check [here](https://github.com/soumenpramanik/Convert-Pascal-VOC-to-COCO)  and [here ](https://github.com/CivilNet/Gemfield/blob/master/src/python/pascal_voc_xml2json/pascal_voc_xml2json.py) ... We still need to check if they do bboxes only or also the masks).
- Dataset needs to be separated into Train-Valid-Test for Annotations and images. We will need to create 3 folders with the images and three files with the annotations for each folder.

- Change 2 files:
     - Create a [configuration file:](https://github.com/facebookresearch/Detectron/tree/master/configs/getting_started). Just copy one, change its name and modify it with your own necessities, call it for example: _clear_image.yaml_  

`MODEL:
  TYPE: generalized_rcnn
  CONV_BODY: FPN.add_fpn_ResNet50_conv5_body
  NUM_CLASSES: 81                                ### change number of classes to N + 1
  FASTER_RCNN: True
NUM_GPUS: 1                                      ### select the number of GPUs used
SOLVER:
  WEIGHT_DECAY: 0.0001
  LR_POLICY: steps_with_decay
  BASE_LR: 0.0025
  GAMMA: 0.1
  MAX_ITER: 60000
  STEPS: [0, 30000, 40000]
  # Equivalent schedules with...
  # 1 GPU:
  #   BASE_LR: 0.0025
  #   MAX_ITER: 60000
  #   STEPS: [0, 30000, 40000]
  # 2 GPUs:
  #   BASE_LR: 0.005
  #   MAX_ITER: 30000
  #   STEPS: [0, 15000, 20000]
  # 4 GPUs:
  #   BASE_LR: 0.01
  #   MAX_ITER: 15000
  #   STEPS: [0, 7500, 10000]
  # 8 GPUs:
  #   BASE_LR: 0.02
  #   MAX_ITER: 7500
  #   STEPS: [0, 3750, 5000]
FPN:
  FPN_ON: True
  MULTILEVEL_ROIS: True
  MULTILEVEL_RPN: True
FAST_RCNN:
  ROI_BOX_HEAD: fast_rcnn_heads.add_roi_2mlp_head
  ROI_XFORM_METHOD: RoIAlign
  ROI_XFORM_RESOLUTION: 7
  ROI_XFORM_SAMPLING_RATIO: 2
TRAIN:
  WEIGHTS: https://s3-us-west-2.amazonaws.com/detectron/ImageNetPretrained/MSRA/R-50.pkl
  DATASETS: ('coco_2014_train',)              ### 'custom_dataset_train'
  SCALES: (500,)
  MAX_SIZE: 833
  BATCH_SIZE_PER_IM: 256
  RPN_PRE_NMS_TOP_N: 2000  # Per FPN level
TEST:
  DATASETS: ('coco_2014_minival',)            ### 'custom_dataset_valid'
  SCALE: 500
  MAX_SIZE: 833
  NMS: 0.5
  RPN_PRE_NMS_TOP_N: 1000  # Per FPN level
  RPN_POST_NMS_TOP_N: 1000
OUTPUT_DIR: .`

     - Modify the [_dataset_catalog.py_](https://github.com/facebookresearch/Detectron/blob/master/detectron/datasets/dataset_catalog.py) as well. _Remember to save a backup dataset_catalog.py before editing_
`...
# Available datasets
_DATASETS = {    
    'coco_2014_train': {                                                ### **'custom_dataset_train'**
        _IM_DIR:
            _DATA_DIR + '/coco/coco_train2014',                         ### data/custom/custom_train_images
        _ANN_FN:
            _DATA_DIR + '/coco/annotations/instances_train2014.json'    ### data/custom/custom_annotations_train
    },
    'coco_2014_val': {                                                  ### **'custom_dataset_train'**
        _IM_DIR:
            _DATA_DIR + '/coco/coco_val2014',                           ### etc ... just add some lines with your
        _ANN_FN:                                                        ### images and annotations locations
            _DATA_DIR + '/coco/annotations/instances_val2014.json'
    },
    'coco_2014_minival': {
        _IM_DIR:
            _DATA_DIR + '/coco/coco_val2014',
        _ANN_FN:
            _DATA_DIR + '/coco/annotations/instances_minival2014.json'
    },
    'coco_2014_valminusminival': {
        _IM_DIR:
            _DATA_DIR + '/coco/coco_val2014',
        _ANN_FN:
            _DATA_DIR + '/coco/annotations/instances_valminusminival2014.json'
    },   
}`

- Run scripts. From the terminal, the basic training would be something like: 
> $ python2 tools/train_net.py \
    --cfg configs/getting_started/tutorial_1gpu_e2e_faster_rcnn_R-50-FPN.yaml \
    OUTPUT_DIR /tmp/detectron-output
With your custom data should be:
> $ python2 tools/train_net.py \
    --cfg configs/**_clear_image.yaml_**  \
    OUTPUT_DIR /tmp/detectron-output

