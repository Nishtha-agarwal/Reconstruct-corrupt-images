# Reconstruct-corrupt-images
Image reconstruction under corruption


Overview:
You are given corrupted images and your task is to reconstruct the corresponding clean images as accurately as possible. The corruptions include a variety of degradations — masking, noise, blur, geometric distortions, and more — applied in varying combinations and strengths.

This is a prediction competition. Your system must take a corrupted image as input and produce a reconstructed image submitted as flattened pixel values in CSV format.

Description:
Each image is corrupted by a random composition of multiple degradation types. The corruption style and severity vary from image to image. Some corruptions affect local regions (masking, patch distortion), others affect global properties (blur, noise, contrast), and some affect geometry (rotation, scaling).

Important: The exact corruption types and severity labels are not provided. You must analyze the training pairs to understand the degradation patterns.

Evaluation:
Your submission is scored using Mean Squared Error (MSE) computed between your reconstructed images and the hidden clean target images. Lower MSE is better (range: 0 to infinity).
