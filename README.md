# Image Steganography — Hiding Text Inside an Image

A Python project that hides a secret text message inside an image using a
security key, so the image looks visually unchanged but carries hidden data
that can only be read back out with the correct key.

## How it works

The script reads an image with OpenCV and, for each character of your
secret message, does this:

1. Takes the character's ASCII value
2. XORs it with the ASCII value of one character from your security key (the key repeats/cycles if it's shorter than the message)
3. Writes that result directly into one pixel's color channel value

To decode, the same key is used to XOR the pixel values back and rebuild
the original characters — matching keys produce the original text; wrong
keys fail the check and nothing is revealed.

This is a simple **XOR substitution cipher applied to pixel values**, not
bit-level LSB steganography — it hides data by altering full pixel values
rather than just their least significant bit.

## What's in this repo

| File | What it is |
|---|---|
| `project1.ipynb` | Main notebook — encode and decode logic |
| `Encrypt_img.jpg` | Example output — an image with hidden text embedded |

## How to run

1. Open `project1.ipynb` in Jupyter Notebook
2. **Before running:** change the image path in the code to point to an image on your own machine
   ```python
   x = cv2.imread(r"path\to\your\image.jpg")
   ```
3. Run the cell — it will prompt you for:
   - A security key (e.g. `123`)
   - The text you want to hide (e.g. `hello everyone`)
4. It saves the result as `Encrypt_img.jpg`
5. It then prompts you to extract: enter `999` to confirm, then re-enter the same security key
6. If the key matches, it prints the hidden text back out

## Requirements

```
opencv-python
```

```bash
pip install opencv-python
```

## Limitations

- Encode and decode currently happen in the same run — the script keeps the key and message in memory rather than reading them back out of the image file alone
- The image needs enough pixels to hold the whole message (one pixel channel per character)
- No error handling yet for short security keys or oversized messages

## Why this matters (cybersecurity angle)

Steganography is relevant to real security work in two directions:
- **Offense/privacy**: hiding data without drawing attention, unlike encryption which visibly looks like gibberish
- **Defense/forensics**: understanding how data gets hidden in files helps with detecting hidden payloads during digital forensics and malware analysis

## Note

Educational project. Don't use this to hide or exfiltrate data without authorization.
