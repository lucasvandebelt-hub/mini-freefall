But first:

Support Mini Freefall

Mini Freefall is an open-source project that is freely available to everyone. If you appreciate the project and would like to support its continued development, you are welcome to make a donation.

Your support is greatly appreciated and helps me continue working on Mini Freefall and future projects. Donations are entirely voluntary, and the project remains free to use.

Donate via TipeeeStream
https://www.tipeeestream.com/lucas-van-de-belt/

Thank you for your support.

— Lucas

# 🚀 Mini-Freefall

Mini-Freefall is an open-source AI desktop assistant powered by Google Gemini and inspired by ChatGPT Skydive. It brings AI assistance to your desktop through a graphical interface.

Whether you're exploring AI, working on a project, or looking for an assistant you can run on your own computer, Mini-Freefall gives you a starting point.

## ✨ Getting started

Mini-Freefall runs locally on your computer and uses the Google Gemini API to provide AI responses. You'll need Python, the project dependencies, and your own Gemini API key.

### Requirements

- Windows
- Python and `pip`
- A Google account eligible to use the Gemini API
- An internet connection

### 1. Download Mini-Freefall

Download the latest ZIP file from the **Releases** section of this repository.

Right-click the ZIP file and select **Extract All**. Then open the extracted project folder containing `gui.py`.

### 2. Open Command Prompt

In the project folder, click the address bar at the top of Windows File Explorer. Type `cmd` and press **Enter**.

Command Prompt will open directly in the project folder.

### 3. Install dependencies

Run the following command:

```bash
py -m pip install -r requirements.txt
```

### 4. Set up your Gemini API key

Mini-Freefall requires your own Google Gemini API key. A key is not included with the download.

1. Visit [Google AI Studio](https://aistudio.google.com/apikey).
2. Sign in with an eligible Google account.
3. Create an API key.
4. Configure the key in Mini-Freefall.

> **Keep your API key private.** Never share it or upload it to GitHub.

Google Gemini API usage is subject to Google's eligibility requirements, rate limits, and pricing. Free-tier usage may be available.

### 5. Launch Mini-Freefall

Run:

```bash
py gui.py
```

The Mini-Freefall interface should now appear on your desktop.

## 🛠️ Troubleshooting

**The `py` command is not recognized.**  
Check that Python is installed. You can download it from [python.org](https://www.python.org/downloads/).

**Dependencies fail to install.**  
Make sure Command Prompt is open in the project folder containing `requirements.txt`, then try the installation command again.

**The application cannot connect to Gemini.**  
Check your internet connection and confirm that your API key is configured correctly. Google API eligibility requirements, rate limits, and pricing may also apply.

## 🤝 Contributing

Mini-Freefall is an open-source project, and contributions are welcome. You can help by reporting bugs, suggesting improvements, improving documentation, or contributing code.

Please use the repository's **Issues** section for bug reports and suggestions.

## 📣 Feedback

Have an idea or found a problem? Open an issue and share the details. Feedback helps make Mini-Freefall better.

## ℹ️ Disclaimer

Mini-Freefall is an independent project inspired by ChatGPT Skydive. It is not affiliated with OpenAI or Google.

---

**This is just the beginning. 🚀**
