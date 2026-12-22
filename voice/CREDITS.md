# Ȥrk's voice files

These files let Ȥrk write down what you say on your own device, with no key and no Internet once they are downloaded.
The app fetches them once, checks each one's fingerprint, and keeps them on the device.

- `encoder-*.bin`, `decoder-*.bin`, `words-0.bin`: "Canary 180M Flash" by NVIDIA, licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), from <https://huggingface.co/nvidia/canary-180m-flash>.
  Changes: converted and made smaller (int8) by the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project, then cut into slices.
- `wasm-0.bin`: [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) 1.31.1, (c) Microsoft Corporation, MIT License.

The small network that hears "Hey Ȥrk" ships inside the app. It was trained by the Ȥrk Team with
[Multilingual Spoken Words](https://mlcommons.org/datasets/multilingual-spoken-words/) (CC BY 4.0), FLEURS (Google, CC BY 4.0),
Speech Commands (Google, CC BY 4.0) and voices made with Piper and Kokoro.
