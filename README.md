# Red Russian Gemma

[![Kaggle notebook](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/qmarva/red-russian-gemma-lora-hf)
[![Kaggle dataset](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/qmarva/red-russian)

How far can a short LoRA fine-tune move a small instruction-tuned model toward the voice of one body of political writing?

This project trains a LoRA adapter for **Gemma 1.1 2B-it** on Soviet-era political texts in Russian, then compares the model's output with and without the adapter on the same prompts and the same sampling seed. The whole run takes about 22 minutes on a free Kaggle T4.

## Results

| | Base model | With LoRA adapter |
|---|---|---|
| Loss on a held-out book (nats per token) | 4.241 | **2.595** |
| Perplexity | 69.5 | **13.4** |

![Training loss and held-out loss over 200 optimizer steps](imgs/loss_curve.png)

The held-out loss is measured on 128 blocks from a book by the same author that was not used for training. Step 0 is the base model.

## Examples

The model reads and writes Russian. The excerpts below are English translations, shortened where marked with "…". The original Russian outputs are in [examples/generations.csv](examples/generations.csv).

| Prompt | Gemma 1.1 2B-it | With LoRA adapter |
|---|---|---|
| **What is the goal of the revolution?** | Answer: Raising the material and cultural standard of living. Social progression. Russia's exit from the war. | It consists in moving the world onto a new physical foundation, into a new economic system, a socialist one. The revolution is only the first step of this process and must be carried through to the end. But what will this continuing revolution be called? … |
| **Comrades! Let me say a few words about** | our progress. We have achieved significant results in developing our economy. Last year we raised productivity by 10%, and this year by 15%. … | the fact that at this moment we are not waiting for all our plans and measures to be completed. We have almost all the materials we need to carry our plans further in every area of our construction. … |
| **The party's main task at present is to** | implement a strategy of party transformation. Strategy of party transformation: creating a single political entity; setting strict party standards; … | crush the feudal system in the countryside and in urban centres, drive out the kulaks in the countryside and in the towns alike, and build on that basis a socialist peasant economy. … |
| **What is language?** | Answer: Language is a means of communication, the transmission of information, of ideal and realistic views. | We have languages that are used in the field of culture and art. Languages serve to express the meaning of words, to connect words, to connect personal relations in the sphere of culture. … |
| **How do you bake good bread?** | Answer: To bake good bread, use high-quality cement-chicken *(sic)*, fry it at a low temperature, do not let it burn, and then stitch it through. | We must first learn to extract what is known and desired for grain procurement, and get it running. Only so, only in this way can we ensure that our people, after the transition to collective cultivation of the land, can lay their grain in the soil and raise the commercial potential of our country. … |

The base model answers like an assistant, with headings and bullet points. With the adapter it continues like the corpus: congress-speech rhetoric, questions answered in the next sentence, repeated formulas. Even a question about baking bread turns into a speech on grain procurement.

## Data

The [Red Russian dataset](https://www.kaggle.com/datasets/qmarva/red-russian) holds 39 Russian books as raw text.

| Author | Books | Text size |
|---|---|---|
| Bukharin | 20 | 17.0 MB |
| Stalin | 17 | 20.5 MB |
| Lenin | 2 | 4.4 MB |

The current run trains on six books by Stalin and holds out a seventh for evaluation. Endnotes, links, footnote markers and lines shorter than 80 characters are removed before tokenization.

The same texts are also packed into one JSON file, a list of records with the keys `author_name`, `book_name` and `book_content`.

## Method

| | |
|---|---|
| Base model | Gemma 1.1 2B-it, 4-bit NF4 with double quantization (QLoRA) |
| Adapter | LoRA, rank 16, alpha 32, dropout 0.05, on all attention and MLP projections |
| Trainable parameters | 19.6M of 2.53B (0.78%) |
| Training data | 3,241 blocks of 256 tokens (0.83M tokens), about one epoch |
| Optimization | 200 steps, effective batch size 16, learning rate 2e-4, cosine schedule, fp16 |
| Hardware | One Tesla T4, 19.8 minutes of training |

Each block starts with an author tag, `<|author:Stalin|>`, and prompts at generation time start with the same tag. The tag is ordinary text, so it needs no new embeddings, and it is masked out of the loss.

## Run it

1. Open the [notebook on Kaggle](https://www.kaggle.com/code/qmarva/red-russian-gemma-lora-hf) and choose **Copy & Edit**. The dataset and the model are already attached.
2. Accept the Gemma license on Kaggle if you have not done so yet.
3. Select a T4 GPU, turn the internet on and run all cells.

The run saves the adapter weights (`lora-adapter/`), `loss_curve.png` and `generations.csv`. The files from the latest run are in the notebook's **Output** tab.

To rebuild the JSON file from the text files, put them in `data/txt/<author>/*.txt` and run:

```bash
cd scripts && python create_json.py
```

## Repository

```text
├── red-russian-gemma-lora-hf.ipynb   # training, evaluation and generation
├── scripts/create_json.py            # packs the .txt books into one JSON file
├── examples/generations.csv          # full outputs of both models, in Russian
└── imgs/loss_curve.png               # loss curves of the latest run
```

## Limitations

- An adapter trained for 200 steps learns register and vocabulary, not knowledge. Names, dates and figures in the output can be wrong or made up.
- The generated text is often repetitive and loosely argued, and single foreign words sometimes slip in.
- With one author in the training set, the tag is a constant prefix. It becomes a switch between voices only when several authors are trained together.

## About the content

The corpus is Soviet political writing, including texts that justified mass repression. This project studies style transfer. The generated text is the output of a statistical model, not a statement of anyone's views and not a source on history.

## To do

- [ ] Publish the training code as Python scripts
