**Kiara.py**

**Dependencies:**

The script utilizes the following libraries:

**textwrap**: for text formatting
**google.generativeai**: Google's Generative AI library
**IPython.display**: for displaying Markdown and images in Jupyter notebooks
**PIL.Image**: for handling images
**pyttsx3**: a text-to-speech conversion library
**OpenCV**: for video handling

**Description:**

Kiara is a ChatBot that seamlessly integrates various files, consolidating all preceding components (Gemini Pro Vision (Video Processing), Gemini Pro Vision, Gemini Pro chat, Gemini Pro). The result is an advanced interactive chatbot featuring six specialized models, each serving a unique purpose:

- Kiara TLDR: A text model
- Kiara VITA: A text + vision model(IMG)
- Kiara VLDR: A voice model
- Kiara VIVA: A voice + vision model
- Kiara VIVA (V): Voice + Vision Model(VID)
- Kiara VITA (V): Text + Vision Model(VID)

Each model is meticulously crafted to fulfill specific roles, enhancing the chatbot's versatility and user-friendliness. This integration enables users to seamlessly leverage various functionalities within a unified chatbot environment.

**How it Works:**

The script first initializes the text-to-speech engine and sets the voice property. Then it prints the available models and asks the user to choose one.

Depending on the user's choice, the script configures the Generative AI library with the appropriate API key and initializes the chosen model.

For the text models (Kiara TLDR and Kiara VLDR), the script enters a loop where it takes input from the user, generates a response using the model, and then prints the response. For the voice model (Kiara VLDR), the response is also spoken out loud using the text-to-speech engine.

For the vision models (Kiara VITA and Kiara VIVA), the script also opens an image file and includes it in the input to the model. The response from the model is then printed and, for the voice + vision model (Kiara VIVA), also spoken out loud.

If the script encounters a `FileNotFoundError`, it handles it by printing an error message.

**Usage:**

To use the script, simply run it in a Python environment where the required libraries are installed. When prompted, enter the name of the model you want to chat with. Then enter your messages when prompted. The script will print (and possibly speak) the model's responses.