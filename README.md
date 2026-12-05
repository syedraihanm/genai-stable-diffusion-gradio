## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

## PROBLEM STATEMENT
Traditional image creation requires manual designing skills and considerable time. This project aims to develop an AI-powered image generation application that converts textual descriptions into images using the Stable Diffusion model. The Gradio framework provides an interactive interface for users to enter prompts and view the generated images.

## DESIGN STEPS

### STEP 1: Import Libraries and Configure API
- Import the required Python libraries such as OS, IO, Requests, PIL, Base64, and Gradio.
- Load the Hugging Face API key using the dotenv library.
- Configure the Hugging Face inference endpoint.

### STEP 2: Develop the Image Generation Function
- Define the `get_completion()` function to send text prompts to the Hugging Face API.
- Receive the Base64-encoded image response.
- Decode the response using `base64.b64decode()`.
- Convert the decoded image data into a PIL image using `Image.open()`.

### STEP 3: Create the Gradio Interface
- Define a `generate_image()` function to process user prompts.
- Create an interactive interface using `gr.Interface()`.
- Use `gr.Textbox()` for prompt input and `gr.Image()` to display the generated image.
- Launch the application using `demo.launch(share=True)`.

### PROGRAM:
```python
import os
import io
import requests
import base64
import gradio as gr
from PIL import Image
from dotenv import load_dotenv, find_dotenv

_ = load_dotenv(find_dotenv())

hf_api_key = os.environ['HF_API_KEY']

def get_completion(inputs, parameters=None, ENDPOINT_URL=None):

    if ENDPOINT_URL is None:
        ENDPOINT_URL = os.environ["HF_API_TTI_BASE"]

    headers = {
        "Authorization": f"Bearer {hf_api_key}",
        "Content-Type": "application/json"
    }

    data = {"inputs": inputs}

    if parameters is not None:
        data.update({"parameters": parameters})

    response = requests.post(
        ENDPOINT_URL,
        headers=headers,
        json=data
    )

    if response.status_code != 200:
        raise Exception(f"API Error: {response.text}")

    result = response.json()
    image_data = base64.b64decode(result)

    return Image.open(io.BytesIO(image_data))

prompt = "a cat in a plane"
result = get_completion(prompt)
display(result)

def generate_image(prompt):
    result = get_completion(prompt)
    return result

demo = gr.Interface(
    fn=generate_image,
    inputs=gr.Textbox(label="Enter your image prompt"),
    outputs=gr.Image(label="Generated Image"),
    title="AI Image Generation App",
    description="Generate images from text prompts using Stable Diffusion."
)

demo.launch(share=True)
```
### OUTPUT:
<img width="1736" height="967" alt="Screenshot 2026-12-05 222037" src="https://github.com/user-attachments/assets/6c2f3697-d770-4f69-ad2d-3aff688a9f34" />


### RESULT:
Thus, an interactive AI-based image generation prototype was successfully developed using the Stable Diffusion model and Gradio framework. The application generates images from textual prompts and provides a user-friendly interface for interaction and evaluation.
