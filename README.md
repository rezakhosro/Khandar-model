# Khandar model files / فایل‌های مدل خواندار

This repository only hosts the **model files and sample pages** used by [Khandar](https://farazheh.com/bina/) (called Bina until January 2027),
the Persian OCR section of Farazheh. Khandar runs entirely in the visitor's browser; the page downloads these
files from a pinned commit and checks their size and SHA-256 before use.
The Khandar application itself is not in this repository.

این مخزن فقط فایل‌های مدل و صفحه‌های نمونهٔ «خواندار» (نام پیشین: بینا) را نگه می‌دارد. خود برنامه در این مخزن نیست.

## Model

**Bina 0.4 Microscopy** by **رضا سیار** (Reza Sayar, [Reza2kn](https://huggingface.co/Reza2kn/Bina-0.4-Microscopy)),
licence **CC BY-NC 4.0** (attribution, non-commercial). The files are unmodified copies of the original:
<https://huggingface.co/Reza2kn/Bina-0.4-Microscopy>, pinned commit `78886cef0ba985b47f9807a0a059f60be94087bc`.
Farazheh did not train this model. To cite it or learn how it was made, please go to the author's page.

## Files

| File | Size | SHA-256 |
|---|---|---|
| `model/reader.onnx` | 32,591,463 B | `59033bc388a3b02387dc23593b62bc8af0eef0e5076d309ae2ffb53381e3a512` |
| `model/det_main.onnx` | 2,858,861 B | `19834986995b2445d4242b4ddf691568fd9c62f23ad639310f460f8f839122b4` |
| `model/vocab.json` | 20,007 B | `d4330d46b65dca6f328fa6191bf02240c819ad83d9216bd9c78c13de895048dc` |

## Licences

See [LICENSE.md](LICENSE.md) (model, printed samples and handwriting samples have different licences). Names and logos: [TRADEMARKS.md](TRADEMARKS.md).

مدل: رضا سیار · طراحی و توسعهٔ خواندار: خسرو رضا — فاراژه
