## aui-perf nightly record

_31 points · 2026-11-19T04:31:14.259Z to 2026-12-19T04:28:18.828Z · latest runner: INTEL(R) XEON(R) PLATINUM 8573C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 697.55µs | +28.0% |  | 442.84µs | 864.27µs | 31 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.029ms | +32.7% |  | 670.11µs | 1.217ms | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 48.70µs | +39.2% |  | 30.77µs | 58.22µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 569.38µs | +48.4% |  | 364.87µs | 666.48µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.035ms | +54.1% |  | 5.646ms | 10.380ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 248.47µs | +52.6% |  | 150.77µs | 284.42µs | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.318ms | +60.7% |  | 1.402ms | 2.627ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 8.729ms | +50.9% |  | 5.601ms | 10.360ms | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.33µs | +32.0% |  | 5.34µs | 10.11µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 68.66µs | +29.2% |  | 44.41µs | 86.00µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 267.02µs | +27.0% |  | 169.27µs | 343.72µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 81.40µs | +48.1% |  | 50.14µs | 140.38µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 42.07µs | +45.9% |  | 24.39µs | 82.71µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 40.41µs | +28.7% |  | 25.83µs | 83.70µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 284.87µs | +44.9% |  | 150.23µs | 322.25µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 67.86µs | +45.0% |  | 38.34µs | 77.43µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 606.81µs | +34.9% |  | 372.31µs | 712.84µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 8.75µs | +37.1% |  | 5.19µs | 10.45µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 68.31µs | +31.1% |  | 42.71µs | 84.54µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 606.42µs | +37.9% |  | 370.14µs | 762.23µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 4.901ms | +32.5% |  | 3.290ms | 6.049ms | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 19.019ms | +31.4% |  | 13.144ms | 24.004ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 278.15µs | +36.8% |  | 193.34µs | 359.72µs | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.751ms | +39.1% |  | 1.898ms | 3.455ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 10.653ms | +36.2% |  | 7.366ms | 13.626ms | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 245.55µs | +14.3% |  | 137.85µs | 296.34µs | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.927ms | +12.7% |  | 804.68µs | 2.259ms | 31 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 59.80µs | +41.0% |  | 33.13µs | 70.66µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 599.73µs | +42.3% |  | 338.42µs | 721.09µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.068ms | +34.1% |  | 1.860ms | 3.843ms | 31 |
| external-message-conversion › core: external message tool results › 100 matches | 68.94µs | +28.7% |  | 38.08µs | 81.73µs | 31 |
| external-message-conversion › core: external message tool results › 1000 matches | 698.45µs | +30.2% |  | 391.73µs | 822.04µs | 31 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.645ms | +26.6% |  | 2.053ms | 4.300ms | 31 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 36.00µs | +29.5% |  | 20.24µs | 42.96µs | 31 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 348.88µs | +33.5% |  | 195.14µs | 420.72µs | 31 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.835ms | +30.9% |  | 1.033ms | 2.218ms | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.22µs | +27.0% |  | 0.15µs | 0.29µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.38µs | +23.3% |  | 0.25µs | 0.47µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.11µs | +33.5% |  | 1.43µs | 2.47µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.52µs | +35.0% |  | 0.35µs | 0.68µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.90µs | +25.1% |  | 1.65µs | 3.60µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 25.90µs | +27.6% |  | 14.72µs | 32.67µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 143.31µs | +23.9% |  | 85.95µs | 150.94µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 836.84µs | +31.3% |  | 431.86µs | 875.81µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.759ms | +38.1% |  | 1.352ms | 2.944ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 210.11µs | +76.6% |  | 97.18µs | 210.11µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.573ms | +40.2% |  | 1.766ms | 3.866ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 447.03µs | +30.1% |  | 244.73µs | 513.75µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 646.61µs | +24.3% |  | 357.67µs | 723.77µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 8.099ms | +40.3% |  | 3.523ms | 8.157ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 974.02µs | +100.4% |  | 440.63µs | 974.02µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 19.401ms | +33.1% |  | 10.165ms | 24.642ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.191ms | +36.2% |  | 1.739ms | 3.956ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.428ms | +36.2% |  | 1.347ms | 2.794ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.753ms | +39.8% |  | 1.458ms | 3.170ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.008ms | +35.6% |  | 1.639ms | 3.392ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 18.913ms | +41.3% |  | 10.788ms | 21.962ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 19.787ms | +35.0% |  | 12.382ms | 23.139ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.503ms | +36.1% |  | 755.75µs | 1.617ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.861ms | +51.8% |  | 1.415ms | 3.274ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 8.763ms | +38.1% |  | 5.241ms | 10.349ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.246ms | -14.6% |  | 1.151ms | 1.524ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.766ms | +26.7% |  | 1.152ms | 2.002ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.672ms | +23.0% |  | 2.689ms | 5.349ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 286.73µs | +42.3% |  | 181.67µs | 356.74µs | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.433ms | +45.2% |  | 1.515ms | 2.851ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 248.408ms | +35.7% |  | 148.351ms | 312.966ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 11.629ms | +40.9% |  | 7.645ms | 13.543ms | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.98µs | +59.4% |  | 1.17µs | 2.32µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 7.44µs | +37.3% |  | 5.35µs | 10.68µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 35.47µs | +36.2% |  | 17.96µs | 48.04µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.67µs | +41.5% |  | 3.92µs | 7.35µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 21.09µs | +38.4% |  | 13.15µs | 24.21µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 64.46µs | +40.4% |  | 40.55µs | 72.66µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 212.77µs | +14.5% |  | 177.88µs | 344.23µs | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 5.707ms | +34.3% |  | 3.218ms | 7.315ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 32.183ms | +24.7% |  | 22.738ms | 48.410ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 369.354ms | +22.1% |  | 285.637ms | 511.118ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 451.43µs | +30.6% |  | 243.52µs | 718.94µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 817.27µs | +22.4% |  | 398.17µs | 1.004ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.828ms | +24.6% |  | 1.926ms | 5.423ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 426.50µs | +5.4% |  | 260.90µs | 666.54µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.352ms | +21.3% |  | 681.43µs | 1.674ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.640ms | +19.5% |  | 6.798ms | 17.306ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 397.14µs | +16.3% |  | 254.45µs | 677.16µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.074ms | +30.6% |  | 538.98µs | 1.301ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.970ms | +26.0% |  | 3.913ms | 11.092ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 211.39µs | +30.3% |  | 115.66µs | 335.87µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 418.15µs | +18.0% |  | 226.47µs | 613.34µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.951ms | +31.0% |  | 1.502ms | 3.680ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 14.10µs | +29.3% |  | 8.86µs | 25.72µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 28.82µs | +28.8% |  | 18.99µs | 41.96µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 246.41µs | +29.7% |  | 131.49µs | 306.29µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 524.81µs | +36.5% |  | 283.86µs | 758.37µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.018ms | +26.1% |  | 526.91µs | 1.238ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.677ms | +18.4% |  | 3.820ms | 10.929ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 223.10µs | +41.8% |  | 139.67µs | 273.57µs | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.011ms | +40.8% |  | 1.284ms | 2.358ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.015ms | +40.3% |  | 640.97µs | 1.191ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 254.77µs | +46.2% |  | 169.29µs | 320.51µs | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.290ms | +48.0% |  | 1.481ms | 2.684ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.163ms | +49.3% |  | 754.32µs | 1.366ms | 31 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 326.48µs | +33.4% |  | 180.11µs | 351.68µs | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 21.969ms | +31.9% |  | 13.426ms | 27.431ms | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 825.528ms | +26.1% |  | 372.567ms | 850.924ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 188.73µs | +45.0% |  | 126.20µs | 241.50µs | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.515ms | +43.0% |  | 1.036ms | 1.901ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 795.04µs | +47.2% |  | 525.94µs | 976.37µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 191.81µs | +29.7% |  | 98.24µs | 210.85µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 896.79µs | +27.5% |  | 466.98µs | 988.93µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 208.03µs | +34.1% |  | 112.60µs | 234.77µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 927.54µs | +24.3% |  | 495.45µs | 1.022ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.044ms | +36.2% |  | 1.937ms | 3.798ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.056ms | +34.4% |  | 2.035ms | 3.808ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.956ms | +34.4% |  | 1.871ms | 3.740ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.099ms | +43.8% |  | 1.775ms | 3.817ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.973ms | +36.8% |  | 1.169ms | 2.385ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.758ms | +28.6% |  | 1.765ms | 3.512ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.802ms | +31.8% |  | 1.686ms | 3.507ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 221.00µs | +5.6% |  | 145.55µs | 305.20µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 116.40µs | +21.6% |  | 79.61µs | 150.40µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.492ms | +29.9% |  | 911.65µs | 1.825ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.773ms | +44.4% |  | 943.48µs | 2.116ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.847ms | +43.0% |  | 1.007ms | 2.186ms | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 43.86µs | +47.8% |  | 28.60µs | 54.82µs | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 44.28µs | +36.1% |  | 29.62µs | 55.03µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 65.32µs | +36.2% |  | 40.73µs | 74.32µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.316ms | +27.2% |  | 764.60µs | 1.600ms | 31 |

informational; points come from different runners of the same class, so read trends, not single deltas.
