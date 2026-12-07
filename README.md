# Product Marketing Prompts

Prompts for developing a short product-video ad from a verified product brief. The collection includes a source prompt and a detailed, fact-checked storyboard prompt.

![How to use a prompt: get the collection, open a full Markdown prompt, add the requested context, and verify the response](docs/images/how-to-use.svg)

## Prompt catalog

| Prompt | Use it for |
| --- | --- |
| [Short-form product ad](prompts/marketing/short-form-product-ad.md) | Creating a seven-scene, 30-second storyboard with visual direction, captions, voice-over, sound cues, and a claim-evidence check. |
| [Original master ad prompt](prompts/originals/master_ad_prompt.md) | Reviewing the original high-contrast tech-promo concept and its pacing, visual, audio, and scene structure. The original contains creative directions that must be checked against product facts and accessibility needs. |

## How to use

### Clone or download

Install Git, open a terminal, and run:

```powershell
git clone https://github.com/RugerDiv/product-marketing-prompts.git
cd product-marketing-prompts
```

To update your local copy later, run this inside the `product-marketing-prompts` folder:

```powershell
git pull origin main
```

Without Git, open this repository on GitHub and choose **Code > Download ZIP**.

On Windows, run Git commands in PowerShell or the VS Code integrated terminal; in VS Code, open the cloned `product-marketing-prompts` folder with **File > Open Folder**. On Android with Termux, install Git with `pkg update` and `pkg install git`, then run the same clone and update commands from the Termux shell. These Markdown prompts do not install or render a video.

### Use a prompt

These are Markdown prompt files; they do not generate or render a video by themselves.

1. Open `prompts/marketing/short-form-product-ad.md` for a fact-checked seven-scene storyboard, or `prompts/originals/master_ad_prompt.md` to review the original creative brief.
2. Copy the entire prompt file and paste it into a new AI chat.
3. Fill in the verified product features, limitations, brand assets, approved offer, URL, and platform requirements.
4. Check every claim and visual against the actual product before producing or publishing the ad. Use the adapted storyboard prompt when unsupported claims need to be avoided.

The detailed prompt does not invent testimonials, prices, guarantees, performance claims, or backend behavior. It asks for missing evidence or leaves a placeholder instead. Keep on-screen text readable, provide captions, and avoid effects that could impair viewers.

## Related collections

See the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections) for software, academic-writing, productivity, and chess prompts.

## License

Prompt text is released under the MIT License. See [LICENSE](LICENSE).
