# Task 8: Training a Vision Transformer

## Goal

In Task 7 you implemented a Vision Transformer (ViT) from scratch. In this task you will train it on a real image dataset on Nautilus, then analyze how it performs. By the end you should be able to:

- Train a ViT configuration one of the dataset options
- Compare the trained ViT against the CNN you built in Task 5

## Code Structure

Use your ViT `model.py` from Task 7 together with the training pipeline from Task 5. The main addition is the ViT code from Task 7, although you may want to update the training parameters by: increasing epochs, adding a learning rate scheduler, or weight regularization.  

## Task

### 1. Choose a dataset

Pick **one** of the image datasets from Task 5:

| **Dataset**     | **torchvision class** |
|-----------------|-----------------------|
| CIFAR-100       | `CIFAR100`            |
| STL-10          | `STL10`               |
| Oxford-IIIT Pet | `OxfordIIITPet`       |

Using the same dataset as your Task 5 CNN makes the comparison in your write-up much easier.

### 2. Choose a ViT configuration

Pick **one** configuration. The first three rows come from Table 1 of the ViT paper; ViT-Ti and ViT-S are smaller variants that are common in later work.

| **Model** | **Layers (`depth`)** | **Hidden size D (`embed_dim`)** | **MLP size (`mlp_dim`)** | **Heads (`num_heads`)** | **Params (approx.)** |
|-----------|----------------------|---------------------------------|--------------------------|-------------------------|----------------------|
| ViT-Ti    | 12                   | 192                             | 768                      | 3                       | 5.7M                 |
| ViT-S     | 12                   | 384                             | 1536                     | 6                       | 22M                  |
| ViT-B     | 12                   | 768                             | 3072                     | 12                      | 86M                  |

You also need to choose a **patch size** and an **input resolution** that suit your dataset. For example, a 16 x 16 patch on a 32 x 32 CIFAR image gives only 4 patches, which is far too few. Smaller images need smaller patches (e.g. 4 x 4 on CIFAR-100). Remember that halving the patch size multiplies the number of tokens by 4, and the cost of attention grows with the square of the number of tokens.

Larger models are not automatically better here. Choose a configuration you can train in a reasonable time on Nautilus.

### 3. Train on Nautilus

Train your model on Nautilus. As proof, include the logs from your training pod:

- The output of `kubectl get pods`, showing your pod's name and status
- The output of `kubectl logs <pod-name>`, showing training running for several epochs with the loss and accuracy visible

Add these to your submission as screenshots of your terminal.

### Rules

- Use your own ViT from Task 7. **No pretrained weights and no pre-built architectures** (e.g. `torchvision.models`, `timm`, Hugging Face).
- Train only on the training split. Report accuracy on the official test split; never train or tune directly on it.
- Everything else is allowed: data augmentation, learning-rate warmup and schedules, weight decay, dropout, label smoothing, or whatever you come up with.

## Submission

Submit a single `.zip` file containing:

1. All four code files (`main.py`, `train.py`, `data.py`, `model.py`)
2. Your Nautilus pod logs (screenshots or a text file)
3. A short write-up (around a page) covering:
    - **Setup:** your dataset, ViT configuration, patch size, input resolution, and key training hyperparameters (optimizer, learning rate, batch size, epochs, augmentation), plus the random seed you used
    - **Results:** your final test accuracy, and a plot of training and test loss/accuracy over epochs
    - **Analysis:**
        - How does your ViT compare to the CNN you trained in Task 5 on accuracy, training time, and number of parameters?
        - What changes did you make to the training procedure, if none were made justify why. 
        - Any challenges you may have faced during this task such as running the code on nautilus, getting the model to converge, tuning hyperparameters, etc. 
