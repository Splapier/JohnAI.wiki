The modularity of the LLM system allows for any LLM that is in some way compatible with the chosen backend engine (e.g. VLLM) to be used and even fine-tuned and then used.

# LLM Fine-Tuning

<details>
<summary>ExLLamaV2 Fine-Tuning</summary>
:warning: This is very old guide. Whether it works anymore is uncertain. New paradigm is **VLLM**, **ExLLamaV2** has been basically dropped. 

## Fine-tuning
[Unsloth](https://github.com/unslothai/unsloth) is used for the fine-tuning portion.

### Dataset preparation
#### CSV file requirements
The **.csv** is expected to have the columns as follows:
`user, character, context, conversation_id`

**user**: This is the actual user prompt -- e.g. Do you edge?
**character**: This is the LLM response -- e.g. Yes, yes I do indubitably.
**context**: Any context information -- e.g. Edging is a highly competitive sport OR John: What should we talk about?
**conversation_id**: An **int** value which is used to build the full longer conversations for the dataset -- assumes each row with the same ID is part of the same conversation

#### CSV to PARQUET creation
In **dataset_utils.py**, the following constants need to be set to your values:
**BASE_PATH**: The base path to where your dataset will reside in
**CSV_PATH**: BASE_PATH + <your actual .csv file name>
**MODEL_PATH**: This is the to be fine-tuned base model path (huggingface or local directory) -- used for applying correct chat template
**CHARACTER_JSON_PATH**: JSON file that contains `instructions`
**MAX_TURNS**: How many turns to keep in memory -- keep to the same value as what would be used in practice

From the dataset, 3 parquet files are made:
1. Clean one that just saves the CSV to Parquet
2. Fine-tuning parquet dataset with the auto chat template pre-applied
3. Quantization calibration dataset for ExlLamaV2

### Unsloth based fine-tuning
In the `finetune.py` file, the following constants need to be set to your desired model's values:
**FINETUNING_MODE**: `language` or `vision` -- vision assumes your model is vision capable AND that your dataset is structured correctly for it
**MODEL_ID**: This is the to be fine-tuned model -- usually use an unsloth's available models if possible
**DATASET_PATH**: Path to your fine-tuning dataset.parquet file
**OUTPUT_DIR**: Where to save temp files during fine-tuning
**SAVE_DIR**: Where to save final merged fine-tuned model to

## Quantization
:information_source: Assumes ExllamaV2 was installed via the wheel -- Works but still WIP guide

```
python -m exllamav2.conversion.convert_exl2 -i LLM_Wizard/qwen2.5-vl-finetune-merged -o LLM_Wizard/exl2_out -b 4.0 -hb 6 -c LLM_Wizard/dataset/exllama_calibration.parquet -l 2040 -r 100 -ss 0
```

The **mr** and possibly the **ml** flags need to be set differently to fit be able to fit your data.
```
python -m exllamav2.conversion.convert_exl2 -i LLM_Wizard/qwen2.5-vl-finetune-merged -o LLM_Wizard/exl2_out -c LLM_Wizard/dataset/exllama_calibration.parquet -nr -l 100 -r 10 -mr 3 -b 8.0

```

## Inference
:exclamation: FOR EXLLAMAV2, YOU MAY NEED TO EDIT THE MODEL CONFIG.JSON AND REMOVE THE OTHER ROPE_SCALING TYPES AND ONLY KEEP THE MROPE

text_gen_test.py currently works as the inference script. #May have been deprecated. Make your own.
</details>


# Huggingface Cache Cleaning
1. Install
```
uv pip install huggingface_hub["cli"]
```

2. Run
```
huggingface-cli delete-cache
```

3. Select model(s) to delete from cache.
