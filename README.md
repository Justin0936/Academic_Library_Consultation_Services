[English](README.md) | [繁體中文](README.zh-TW.md)

# AI Reference Librarian

**Design and Evaluation of an AI Librarian Expert System on the Dify Open-Source Platform for Academic Library Consultation Services**
Tsang-Pin Wu | Advisor: Sun-Yuan Hsieh | In-Service Master Program of Artificial Intelligence and Information Systems, Department of Computer Science and Information Engineering, National Cheng Kung University | 2026

A library AI reference-consultation system built with Retrieval-Augmented Generation (RAG), implemented on the [Dify](https://dify.ai) open-source low-code platform, and evaluated automatically with the [RAGAS](https://github.com/explodinggradients/ragas) framework across Faithfulness, Answer Relevancy, Context Precision, and Context Recall — supplemented by an expert evaluation from ten senior librarians and a user-satisfaction survey covering 64 real interactions. This is the open-source release accompanying an NCKU master's thesis.

> The thesis document itself is not yet public.

## System in Operation

The screenshots below come from the live test kiosk at NCKU Library and the Dify backend, showing the system's actual deployment and usage. Real production domains/internal IPs and background patrons visible in the kiosk photos, as well as non-public documents and an unrelated colleague's project visible in some backend screenshots, have been pixelated.

| | |
|---|---|
| ![Kiosk hardware](assets/screenshots/kiosk_hardware.jpg) Kiosk hardware (Main Library site, "AI Librarian under testing") | ![Kiosk in use](assets/screenshots/kiosk_in_use.jpg) Live usage at the kiosk |
| ![Book search example](assets/screenshots/demo_book_search.jpg) Catalog search example ("harry potter") | ![DVD/e-resource search example](assets/screenshots/demo_dvd_search.jpg) AV collection and e-resource database search example |
| ![Opening hours example](assets/screenshots/demo_opening_hours.png) Opening-hours query example | ![Usage analytics](assets/screenshots/usage_analytics.png) Backend usage analytics (past 12 months: 440 conversations, 360 active users) |
| ![Real-time info example](assets/screenshots/demo_director_query.png) Real-time information query example (current library director, demonstrating live knowledge-base updates) | ![Book-not-found guidance example](assets/screenshots/demo_book_not_found.png) Guidance example for when a book can't be found |
| ![Workflow execution trace](assets/screenshots/workflow_trace.png) Dify workflow node execution trace (knowledge retrieval, LLM, code-execution nodes, etc.) | ![Knowledge base collections](assets/screenshots/knowledge_base_collections.png) Knowledge base collection settings (Baseline/Variant A/Proposed comparison) |
| ![Dify workspace app list](assets/screenshots/dify_workspace_apps.png) Dify workspace application list | |

## Structure Map

| Folder | Contents |
|---|---|
| [`dify_workflow/`](dify_workflow/README.md) | De-identified Dify workflow exports (main version + reference-desk-shift variant) |
| [`deployment/`](deployment/README.md) | Dify self-hosting deployment config (`docker-compose.yaml`, the official standard template) |
| [`data/`](data/README.md) | RAGAS evaluation data, de-identified survey responses |
| [`ragas_evaluation/`](ragas_evaluation/README.md) | RAGAS evaluation pipeline code (Stage 1 generation + Stage 2 evaluation, Gemini and OpenAI judges) |

**`paper/` (the thesis document) and `data/golden_dataset/` (the golden dataset) are not published in this release** — the original files remain on the author's local machine.

## License

This project uses dual licensing:

- **Documentation, datasets** → [CC BY 4.0](LICENSE-DOCS)
- **Code** (Dify workflows, RAGAS evaluation code) → [Apache License 2.0](LICENSE-CODE)

## Acknowledgments

This system is built and operated on top of the open-source project [Dify](https://github.com/langgenius/dify), which is licensed under the Apache License 2.0. We gratefully acknowledge the contributions of the original Dify author team.

## Pre-Release To-Do

- [ ] Decide whether/when to add the thesis document back
- [ ] Decide whether/when to add the golden dataset back
- [ ] Rotate all plaintext credentials (including a Google API key hardcoded in source code)
- [ ] Confirm the production Dify deployment does not still use the official default passwords/keys shown in `docker-compose.yaml`
- [ ] Confirm whether it's acceptable for the "real-time information query example" screenshot to retain the library director's real name
- [ ] Assess whether/how to publish the two additional Dify variants ("for web" and "for standalone")
- [ ] Run one more full-text grep scan before `git add` to confirm no residual sensitive strings
