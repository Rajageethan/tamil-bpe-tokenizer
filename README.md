# Tamil BPE Tokenizer

Byte-pair-encoding tokenizers for Tamil, trained on 2.3M Tamil sentences
(dataset: AnanthZeke/tamil_sentences_sample) with Hugging Face Tokenizers.
Vocabulary sizes: 8K and 16K.

## Results

Average tokens per sentence on 2,000 held-out sentences
(never seen during training). Lower is better.

| Tokenizer      | Tokens/sentence | Reduction vs GPT-4 |
|----------------|-----------------|--------------------|
| GPT-4 (cl100k) | 141.6           | 0.0%               |
| mBERT          | 39.2            | 72.3%              |
| XLM-RoBERTa    | 30.0            | 78.8%              |
| Mine 8K        | 23.7            | 83.2%              |
| Mine 16K       | 21.1            | 85.1%              |

## Usage

    from tokenizers import Tokenizer
    tok = Tokenizer.from_file("tamil_bpe_16k.json")
    ids = tok.encode("தமிழ் மொழி இனிமையானது.").ids
    print(tok.decode(ids))

## Notes

- Round-trips exactly on the held-out sample, except that a space at the
  very start of a sentence is dropped when decoding.
- Characters never seen in training become `<unk>`, so this tokenizer is not byte-safe.
- Compared against general multilingual tokenizers, so the gap partly
  reflects that this one is Tamil-only.