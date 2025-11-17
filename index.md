
---
layout: default
title: Project 3 – Bananas, Boxes, and Beyond
---

<link rel="stylesheet" href="{{ '/assets/css/style.css' | relative_url }}">

<!-- Tiny extras to style dropdowns and captions nicely -->
<style>
  details { 
    margin: 16px 0; 
  }

  details > summary {
    list-style: none;
    cursor: pointer;
    padding: 10px 12px;
    border-radius: 12px;
    background: rgba(16,18,39,0.55);
    border: 1px solid rgba(255,255,255,0.06);
    color: #FFC857;
    font-weight: 700;
  }

  details[open] > summary {
    box-shadow: 0 0 18px rgba(255,200,87,0.25);
  }

  /* Banana image styling */
  .banana-img {
    border-radius: 16px;
    box-shadow: 
      0 10px 30px rgba(6,7,18,0.6),
      0 0 0 1px rgba(255,255,255,0.06),
      0 0 24px rgba(255,200,87,0.35);
    transition: transform .25s ease, box-shadow .25s ease;
  }

  .banana-img:hover {
    transform: scale(1.015);
    box-shadow: 
      0 14px 36px rgba(6,7,18,0.65),
      0 0 42px rgba(255,200,87,0.45),
      0 0 22px rgba(255,240,180,0.35) inset;
  }

  .banana-caption {
    color: #FFC857;
    font-style: italic;
    opacity: .9;
    text-align: center;
    margin-top: 6px;
  }

  .hr { 
    height: 1px; 
    margin: 24px auto; 
    max-width: 900px;
    background: linear-gradient(
      90deg,
      transparent,
      rgba(255,200,87,.5),
      transparent
    ); 
  }

  @keyframes bananaPulse {
    0%   { filter: drop-shadow(0 0 0px rgba(255,200,87,0.0)); transform: scale(1); }
    50%  { filter: drop-shadow(0 0 8px rgba(255,200,87,0.7)); transform: scale(1.08); }
    100% { filter: drop-shadow(0 0 0px rgba(255,200,87,0.0)); transform: scale(1); }
  }

  .banana-icon {
    display: inline-block;
    animation: bananaPulse 2.5s ease-in-out infinite;
  }
</style>


# Project 3 – Bananas, Boxes, and Beyond  
_Object Detection, Non-Maximum Suppression, and Zero-Shot HOI_

Welcome to the **banana edition** of Project 3.

This site walks through:

- **Part 1:** Training a lightweight **banana detector**  
- **Part 2:** Implementing and analyzing **Non-Maximum Suppression (NMS)**  
- **Part 3:** Zero-shot **Human–Object Interaction (HOI)** reasoning
- **all parts are organized into clickable dropdown menus, just click the summary for more info**

---

## <span class="banana-icon">🍌</span> Banana Menu

<div style="text-align:center; margin: 1.5rem 0;">
  <a href="#part1" style="margin:0 1rem; display:inline-block;">
    <img src="images/intactbananaondesk.png" width="130">
    <div>Part 1 – Detection</div>
  </a>
  <a href="#part2" style="margin:0 1rem; display:inline-block;">
    <img src="images/airbornbanana.png" width="130">
    <div>Part 2 – NMS</div>
  </a>
  <a href="#part3" style="margin:0 1rem; display:inline-block;">
    <img src="images/manonhorse.jpg" width="130">
    <div>Part 3 – HOI</div>
  </a>
</div>

---

<a name="part1"></a>

# Part 1 — Banana Detection

## Dataset Overview

- 1000 training images  
- 100 validation images  
- Each contains **exactly one banana**  
- Bounding boxes provided in CSV format

The dataset is simple and controlled, which becomes important later.

---

## Training Runs & Reasoning

### **Run 1 — LR = 0.001, Epochs = 10**

<details>
<summary>Interpretation & Reasoning<span class="banana-icon">🍌</span> clickable</summary></summary>

- Validation loss showed **spikes at epochs 2 and 8**, indicating instability.  
- By epoch 10, both losses were trending downward, suggesting the model still had room to learn.  
- This led to the decision to try a **lower learning rate** and **more epochs** for Run 2.
</details>

<img src="images/10epoch,001learnrateTrainLoss.png" width="300">
<img src="images/10epoch,001learnrateBoxLoss.png" width="300">

---

### **Run 2 — LR = 0.0005, Epochs = 20**

<details>
<summary>Interpretation & Reasoning<span class="banana-icon">🍌</span> clickable</summary></summary>

- Lower LR produced **smoother validation behavior**, but…  
- After epoch ~15, validation loss began **oscillating and regressing**.  
- This indicated **overfitting**—training loss continued dropping, but validation loss didn’t improve.  
- Decision: For Run 3, use **early stopping** around epoch 15–16 and slightly adjust LR.
</details>

<img src="images/20epoch,0005learnrateTrainLoss.png" width="300">
<img src="images/20epoch,0005learnrateBoxLoss.png" width="300">

---

### **Run 2.5 — Reinitialized Model**

<details>
<summary>Why this run existed<span class="banana-icon">🍌</span> clickable</summary></summary>

- Run 2 accidentally continued training from Run 1’s weights.  
- Run 2.5 reinitialized properly and produced cleaner, more instructive results.  
- It confirmed the “best epoch” zone was ~15.
</details>

<img src="images/run2andahalftrainval.png" width="300">
<img src="images/run2andahalfBox.png" width="300">

---

### **Run 3**

<details>
<summary>Interpretation & Reasoning<span class="banana-icon">🍌</span> clickable</summary>

- LR = 0.0007 and Epochs = 15 perfectly recreated the best performance from 2.5.  
- Validation loss was at its best at 13 epochs and didnt quite reach the peak that the previous run had at 16 epochs.
- this indicates a better model lies in the previous learning rate at 16 epochs rather then 20  
</details>

<img src="images/15epoch,0007learnrateTrainLoss.png" width="300">
<img src="images/15epoch,0007learnrateBoxLoss.png" width="300">

---

### **Run 4**

<details>
<summary>Interpretation & Reasoning<span class="banana-icon">🍌</span> clickable</summary></summary>

- LR = 0.0005 and Epochs = 16 perfectly recreated the best performance from 2.5.  
- Validation loss was stable, with the lowest point near epoch ~15–16.  
- This demonstrated:
  - Proper LR tuning  
  - The importance of model reinitialization  
  - The impact of early stopping  
</details>

<img src="images/16epoch,0005learnratetrainvalLossbestrun.png" width="300">
<img src="images/16epoch,0005learnrateBoxLossbestrun.png" width="300">

---
## banana results

<img src="images/5Bananas.png" width="300">

---
## Custom Image Results

<details>
<summary>Success & Failure Modes<span class="banana-icon">🍌</span> clickable</summary></summary>

###  **Detected correctly**
- Banana on desk  
- Clean full banana with clear curvature  
- Well-lit frontal views

###  **Failures**
1. **Airborne banana** — too much motion blur  
2. **Partially peeled** — shape changes too much  
3. **Fully peeled** — color & texture differ dramatically  
4. **Occlusion** — thumbs-up hand blocked the shape  
5. **Banana in PC case** — unusual lighting + reflective surfaces

### Why these failures occur:
- The model learned one specific banana distribution: *yellow, curved, intact, centered*.  
- Any deviation in color, shape, or illumination breaks the learned pattern.  
</details>

<img src="images/intactbananaondesk.png" width="300">
<img src="images/airbornbanana.png" width="300">
<img src="images/fullypeeledbanana.png" width="300">
<img src="images/partiallypeeledbanana.png" width="300">
<img src="images/pcbanana.png" width="300">
<img src="images/thumbsupinfrontofbanana.png" width="300">

---

<a name="part2"></a>

# Part 2 — Non-Maximum Suppression (NMS)

## Why NMS Exists

<details>
<summary>Conceptual Purpose<span class="banana-icon">🍌</span> clickable</summary></summary>

Object detectors predict many overlapping bounding boxes for the same object.  
NMS filters them by:

1. Sorting by confidence  
2. Keeping the highest-scoring box  
3. Removing all boxes that overlap significantly (IoU threshold)  

Without NMS, detection results would be cluttered and unusable.
</details>

---

## Custom NMS vs Torchvision NMS

<details>
<summary>Comparative Findings<span class="banana-icon">🍌</span> clickable</summary></summary>

- The custom NMS implementation produced **the exact same kept indices** as Torchvision NMS.  
- This confirms the correctness of the implementation.  

However, the dataset made comparison tricky—because:
- Each image usually has **only one banana**  
- The model itself often predicted **only one bounding box**

So to meaningfully demonstrate NMS behavior, **synthetic overlapping boxes** were added.
</details>

<img src="images/visualizenmsonvalimage.png" width="300">
<img src="images/customvstorchvision.png" width="300">

---

## When NMS Fails

<details>
<summary>Limitations<span class="banana-icon">🍌</span> clickable</summary>

- If two objects overlap heavily (bananas stacked), NMS may delete legitimate boxes.  
- If IoU threshold is too low, NMS becomes overly aggressive.  
- If too high, it removes too little, resulting in clutter.

NMS is simple and efficient, but not perfect.
</details>

---

<a name="part3"></a>

# Part 3 — Zero-Shot Human–Object Interaction (HOI)

## Summary of Images Used

- Man riding motorcycle  
- Person sitting on bed in motel room  
- Person holding an umbrella + protest sign  
- Mounted police officer  
- Person riding a bicycle  

<img src="images/manonhorse.jpg" width="300">
<img src="images/bike.jpg" width="300">
<img src="images/motorcycle.jpg" width="300">
<img src="images/sittingonbed.jpg" width="300">
<img src="images/manwithumbrella.jpg" width="300">

---

## Strengths of HOI Zero-Shot VLM Reasoning

<details>
<summary>What worked well<span class="banana-icon">🍌</span> clickable</summary>

The model reliably produced HOIs such as:

- `<ride motorcycle>`  
- `<ride bicycle>`  
- `<ride horse>`  
- `<hold umbrella>`  
- `<sit on bed>`  

These involve **clear physical geometry** and **obvious object affordances**.
</details>

---

## Failure Modes

<details>
<summary>What the model struggled with<span class="banana-icon">🍌</span> clickable</summary>

### Subtle intent
- Failed to infer `<watch television>`  
- Humans infer this because of gaze direction + body orientation.

### Role-based interactions
- Mounted police image:  
  - Model predicted `<ride horse>`  
  - But missed `<patrol>` or `<police engagement>`  
- VLMs struggle with institutional or social roles.

### Text-dependent HOIs
- Umbrella protest sign:  
  - Detected `<carry sign>`  
  - Could not interpret small text  
  - HOIs involving reading remain extremely challenging

These failures highlight limits in commonsense reasoning and semantic integration.
</details>

---

## Impact of Better Prompting

<details>
<summary>What improved<span class="banana-icon">🍌</span> clickable</summary>

Adding instructions like:

> “List up to 8 HOIs. Be specific—e.g., <ride police horse>, <hold water bottle>, <wear racing suit>.”

This made the model more expressive:

- Added descriptors like “racing suit,” “standing on wet street,” etc.  
- Captured secondary HOIs (e.g., `<rest against pillows>`)  

But:

- It still avoided hidden intent  
- It still missed social roles  
- It still could not read tiny text  

Prompts helped breadth but not depth.
</details>

---

# Final Takeaways

<details open>
<summary>High-Level Summary<span class="banana-icon">🍌</span> clickable</summary>

This project explored the pipeline from **raw pixels → bounding boxes → object interactions**.

### Key results:

- Faster R-CNN trained extremely well on a simple, uniform dataset  
- Hyperparameter tuning demonstrated understanding of LR, epochs, overfitting, and early stopping  
- NMS was fully understood + replicated  
- VLM-based HOI showed both impressive strengths and clear limitations  

What began as bananas ended with reasoning about complex human interactions.
</details>
