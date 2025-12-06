# Vision–Language Model (ViT + LLaMA) — From Scratch in PyTorch  
*A minimal LLaVA-style image captioning model*

This notebook implements a small but fully functional **Vision-Language Model (VLM)** that generates captions from images.  
It combines a **Vision Transformer (ViT)** for visual encoding with a **LLaMA-style causal language model** for text generation.

The goal is to show, in a clear and educational way, how modern multimodal systems such as **LLaVA, MiniGPT-4, Flamingo, BLIP-2**, etc., fuse images and text inside a transformer architecture.

##  What This Notebook Demonstrates

### **1. Vision Encoding with a ViT**
- Images are split into patches  
- Patches are embedded and processed by transformer layers  
- The **CLS token** is extracted as the global image representation  

### **2. Aligning Vision and Language Spaces**
The ViT embedding is projected through a **linear layer** to match the LLaMA embedding dimension.  
This makes the image act as the **first token** in a text sequence.

### **3. Language Modeling with a LLaMA-Style Decoder**
A small LLaMA-like transformer:
- embeds text tokens  
- performs autoregressive next-token prediction  
- generates captions conditioned on the image  

### **4. Multimodal Fusion**
The projected image embedding is concatenated with token embeddings:

This allows the language model to “see” the image and the prompt simultaneously.

### **5. Preparing a Multimodal Dataset**
The notebook shows how to:
- decode Base64-encoded images  
- apply image preprocessing  
- tokenize captions  
- create training pairs for autoregressive learning  

### **6. End-to-End Training Loop**
You train the full system (ViT + projector + LLaMA) using:
- Adam optimizer  
- teacher forcing  
- cross-entropy loss  
- validation loop  

### **7. Caption Generation for New Images**
Given an image and a prompt like:
the model generates natural language descriptions.

## 🌟 Inspiration
[![Inspiration](https://img.shields.io/badge/Inspiration-Uygarkurt%20VLM-blue)](https://github.com/uygarkurt/VLM-PyTorch)
[![Dataset](https://img.shields.io/badge/Dataset-simple--image--captions-yellow)](https://huggingface.co/datasets/uygarkurt/simple-image-captions)

