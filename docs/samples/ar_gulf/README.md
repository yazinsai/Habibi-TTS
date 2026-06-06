# Gulf Arabic TTS samples

Generated with this repo's `habibi-tts_infer-cli` using the `Unified` model and
`SAU` dialect ID. Bahrain is not a separate dialect ID in Habibi-TTS, so the
Bahraini-style sample uses the repo's SAU-Gulf reference prompt.

## Generated files

| File | Style | Generated text |
| --- | --- | --- |
| `bahraini_gulf_arabic.wav` | Bahraini / Gulf Arabic | `شلونك؟ اليوم بنروح السوق وبعدين نقعد على البحر شوي.` |
| `saudi_najdi_arabic.wav` | Saudi Najdi Arabic | `وش أخبارك؟ ترى الجو اليوم زين ونبي نطلع نتقهوى مع الشباب.` |
| `saudi_hijazi_arabic.wav` | Saudi Hijazi Arabic | `إيش رأيك نروح جدة بكرة ونتعشى هناك مع الأصحاب؟` |

## Reference prompts

The prompt WAVs in `reference_prompts/` were extracted from the
`SWivid/Habibi` benchmark dataset and match the prompt examples documented in
`src/habibi_tts/assets/README.md`.

| File | Dataset row | Dataset dialect | Reference text |
| --- | ---: | --- | --- |
| `reference_prompts/sau_gulf_prompt.wav` | 10 | `SAU-Gulf` | `وين تو الناس متى تصحى ومتى تفطر وتغير يبيلك ساعة يعني بالله تروح الشغل الساعة عشره` |
| `reference_prompts/sau_najdi_prompt.wav` | 93 | `SAU-Najdi` | `تكفى طمني انا اليوم ماني بنايم ولا هو بداخل عيني النوم الين اتطمن عليه` |
| `reference_prompts/sau_hijazi_prompt.wav` | 103 | `SAU-Hijazi` | `ابغاك تحقق معاه بس بشكل ودي لانه سلطان يمر بظروف صعبة شوية` |

## Reproduction notes

Each sample was generated with:

```bash
habibi-tts_infer-cli \
  --model Unified \
  --dialect SAU \
  --ref_audio <reference-prompt.wav> \
  --ref_text "<matching reference text>" \
  --gen_text "<sample text>" \
  --output_dir docs/samples/ar_gulf \
  --output_file <sample-output.wav> \
  --nfe_step 16 \
  --device cpu
```
