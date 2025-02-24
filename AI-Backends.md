There are currently three options to use as an AI backend to play Sentient Sims.

* [Sentient Sims Uncensored AI](https://github.com/guspuffygit/sentient-sims-app/wiki/AI-Backends#sentient-sims-uncensored-ai) (Patreon)
* [Local/Remote AI](https://github.com/guspuffygit/sentient-sims-app/wiki/AI-Backends#localremote-ai-self-hosted) (Free, requires RTX 3090/4090 GPU)
* [Gemini]()  (Pay-as-you-go
* [OpenAI](https://github.com/guspuffygit/sentient-sims-app/wiki/AI-Backends#openai) (Pay-as-you-go)

## Sentient Sims Uncensored AI
The Sentient Sims Uncensored AI was a service created to provide an uncensored and privacy focused AI service to use with the Sentient Sims mod.

Players sometimes find that ChatGPT/OpenAI has overbearing censorship and will refuse to write about certain scenarios. In addition, OpenAI will use or look at data sent to them to train or ban players if their requests go against the [OpenAI terms of service](https://openai.com/policies/usage-policies).

To use the Sentient Sims Uncensored AI you will need to subscribe via Patreon. To setup look at [Patreon Setup](https://github.com/guspuffygit/sentient-sims-app/wiki/Patreon-Setup)


## Local/Remote AI (Self Hosted/Free)
If you would like to run the Sentient Sims Uncensored AI locally, you can do so if you have the proper hardware to do so. Easiest and most recommended is using an RTX 3090/4090 GPU. This large GPU is required because of how AI inference works using large amounts of VRAM.

Sentient Sims is compatible with KoboldAI API backends, so any version of KoboldAI ([United-Branch](https://github.com/henk717/KoboldAI)/[0cc4m](https://github.com/0cc4m/KoboldAI)/[Koboldcpp](https://github.com/LostRuins/koboldcpp)) can be used as a backend.

Koboldcpp can be used to offload some of the model to your CPU/memory instead of all in the GPU in case you have a smaller GPU. This makes the model incredibly slow to respond so your mileage may vary.

The current model used with Sentient Sims is [MythoMax-L2-13B-GPTQ](https://huggingface.co/TheBloke/MythoMax-L2-13B-GPTQ). Other models could be used in place of this, but this requires code changes to the sentient-sims-app to change the prompt formatting. I am constantly testing different models and this model has been the best so far to use.

## Gemini
Google Gemini is a good option if you want to translate to any of the languages that Google Gemini supports. Gemini also supports a large context.

If you want to use Gemini, follow the Gemini documentation for creating an API key.
https://ai.google.dev/gemini-api/docs/api-key

## OpenAI
Open AI is the service behind ChatGPT. The mod uses the Open AI API and uses the same model that runs ChatGPT.

You will need to create or have an account with OpenAI in order to use the mod.

Creating an API Key with Open AI allows the mod to use the API to generate just like ChatGPT but inside the Sims.

Your API key is a secret and is never sent to Sentient Sims and stays local to your computer.

[Setup OpenAI](https://github.com/guspuffygit/sentient-sims-app/wiki/Setup-OpenAI)

### OpenAI Free Trial
OpenAI offers a free trial of their API, but the limits on it are so restrictive that it makes the mod unplayable. You can try this, but you will get errors.

### OpenAI Pay-as-you-go cost
Players of the mod have reported very low cost per month when playing using OpenAI. It is usually $1-$3 a month even for heavy players.

In order to prevent yourself from spending too much money, set a SOFT/HARD spending limit on your account. This will prevent you from going over a certain dollar amount on accident. Most players set their HARD limit to $5 and never hit it.

A SOFT limit will notify you via email once you hit that amount.

A HARD limit will throw errors and stop you from making more requests once you hit this amount to prevent you from overspending on accident.

Set your soft/hard limit here:
https://platform.openai.com/account/billing

## Other AIs
There are many other services that could be used as an AI backend. I have investigated novelai and some others to be added as options but I haven't added them yet.

If you want to contribute and add an AI backend to the mod, the app that handles the requests is open source and I welcome contributions!

If you have questions about contributing please visit the [Discord](https://discord.com/invite/JTjbydmUAp).