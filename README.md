## aui-perf nightly record

_30 points · 2026-11-19T04:31:14.259Z to 2026-12-18T04:29:16.075Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 857.29µs | +44.1% |  | 442.84µs | 864.27µs | 30 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.195ms | +40.3% |  | 670.11µs | 1.217ms | 30 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 55.15µs | +54.4% |  | 30.77µs | 58.22µs | 30 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 635.00µs | +63.9% |  | 364.87µs | 666.48µs | 30 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.912ms | +64.0% |  | 5.646ms | 10.380ms | 30 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 271.72µs | +64.2% |  | 150.77µs | 284.42µs | 30 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.466ms | +66.8% |  | 1.402ms | 2.627ms | 30 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.782ms | +63.4% |  | 5.601ms | 10.360ms | 30 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.67µs | +43.1% |  | 5.34µs | 10.11µs | 30 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 86.00µs | +50.1% |  | 44.41µs | 86.00µs | 30 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 341.38µs | +49.8% |  | 169.27µs | 343.72µs | 30 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 138.64µs | +129.6% |  | 50.14µs | 140.38µs | 30 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 79.11µs | +157.5% |  | 24.39µs | 82.71µs | 30 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 80.34µs | +146.3% |  | 25.83µs | 83.70µs | 30 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 312.29µs | +47.1% |  | 150.23µs | 322.25µs | 30 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 74.40µs | +54.6% |  | 38.34µs | 77.43µs | 30 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 663.58µs | +37.0% |  | 372.31µs | 712.84µs | 30 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.72µs | +48.8% |  | 5.19µs | 10.45µs | 30 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 80.66µs | +47.7% |  | 42.71µs | 84.54µs | 30 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 732.96µs | +62.2% |  | 370.14µs | 762.23µs | 30 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.985ms | +56.9% |  | 3.290ms | 6.049ms | 30 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.677ms | +58.8% |  | 13.144ms | 24.004ms | 30 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 347.18µs | +64.7% |  | 193.34µs | 359.72µs | 30 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.276ms | +59.4% |  | 1.898ms | 3.455ms | 30 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.171ms | +63.6% |  | 7.366ms | 13.626ms | 30 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 273.06µs | +18.1% |  | 137.85µs | 296.34µs | 30 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.029ms | +39.2% |  | 804.68µs | 2.259ms | 30 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 69.35µs | +55.9% |  | 33.13µs | 70.66µs | 30 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 714.05µs | +57.8% |  | 338.42µs | 721.09µs | 30 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.709ms | +52.4% |  | 1.860ms | 3.843ms | 30 |
| external-message-conversion › core: external message tool results › 100 matches | 81.03µs | +47.5% |  | 38.08µs | 81.73µs | 30 |
| external-message-conversion › core: external message tool results › 1000 matches | 817.46µs | +45.7% |  | 391.73µs | 822.04µs | 30 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.300ms | +41.3% |  | 2.053ms | 4.300ms | 30 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.64µs | +45.1% |  | 20.24µs | 42.96µs | 30 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 415.94µs | +49.3% |  | 195.14µs | 420.72µs | 30 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.180ms | +46.4% |  | 1.033ms | 2.218ms | 30 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.27µs | +49.8% |  | 0.15µs | 0.29µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.46µs | +49.7% |  | 0.25µs | 0.47µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.44µs | +52.3% |  | 1.43µs | 2.47µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.66µs | +69.8% |  | 0.35µs | 0.68µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.60µs | +51.8% |  | 1.65µs | 3.60µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 32.67µs | +61.0% |  | 14.72µs | 32.67µs | 30 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 148.07µs | +27.0% |  | 85.95µs | 150.94µs | 30 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 846.43µs | +26.4% |  | 431.86µs | 875.81µs | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.818ms | +42.4% |  | 1.352ms | 2.944ms | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.46µs | +74.1% |  | 97.18µs | 210.03µs | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.802ms | +46.1% |  | 1.766ms | 3.866ms | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 493.96µs | +39.8% |  | 244.73µs | 513.75µs | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 722.64µs | +42.6% |  | 357.67µs | 723.77µs | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.274ms | +25.1% |  | 3.523ms | 8.157ms | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 931.39µs | +93.3% |  | 440.63µs | 959.53µs | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.227ms | +56.7% |  | 10.165ms | 24.642ms | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.721ms | +53.8% |  | 1.739ms | 3.956ms | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.740ms | +51.8% |  | 1.347ms | 2.794ms | 30 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.068ms | +52.6% |  | 1.458ms | 3.170ms | 30 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.351ms | +51.5% |  | 1.639ms | 3.392ms | 30 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.863ms | +60.7% |  | 10.788ms | 21.962ms | 30 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 23.129ms | +55.2% |  | 12.382ms | 23.139ms | 30 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.489ms | +31.0% |  | 755.75µs | 1.617ms | 30 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.182ms | +60.1% |  | 1.415ms | 3.274ms | 30 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.093ms | +50.4% |  | 5.241ms | 10.349ms | 30 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.182ms | -13.7% |  | 1.151ms | 1.524ms | 30 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.932ms | +29.6% |  | 1.152ms | 2.002ms | 30 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.681ms | +23.6% |  | 2.689ms | 5.349ms | 30 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 319.39µs | +44.6% |  | 181.67µs | 356.74µs | 30 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.583ms | +40.7% |  | 1.515ms | 2.851ms | 30 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 294.260ms | +53.7% |  | 148.351ms | 312.966ms | 30 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.381ms | +38.1% |  | 7.645ms | 13.543ms | 30 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.22µs | +61.9% |  | 1.17µs | 2.32µs | 30 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.21µs | +51.1% |  | 5.35µs | 10.68µs | 30 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 39.59µs | +37.7% |  | 17.96µs | 48.04µs | 30 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.43µs | +36.2% |  | 3.92µs | 7.35µs | 30 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.33µs | +26.5% |  | 13.15µs | 24.21µs | 30 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.51µs | +35.9% |  | 40.55µs | 72.66µs | 30 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 275.35µs | +36.9% |  | 177.88µs | 344.23µs | 30 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 6.887ms | +50.0% |  | 3.218ms | 7.315ms | 30 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 45.706ms | +57.6% |  | 22.738ms | 48.410ms | 30 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 469.198ms | +41.8% |  | 285.637ms | 511.118ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 636.60µs | +75.3% |  | 243.52µs | 718.94µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 878.87µs | +28.1% |  | 398.17µs | 1.004ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.349ms | +34.6% |  | 1.926ms | 5.423ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 602.65µs | +69.4% |  | 260.90µs | 666.54µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.495ms | +25.6% |  | 681.43µs | 1.674ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 15.363ms | +63.7% |  | 6.798ms | 17.306ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 580.64µs | +55.5% |  | 254.45µs | 677.16µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.157ms | +38.6% |  | 538.98µs | 1.301ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 8.293ms | +35.3% |  | 3.913ms | 11.092ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 320.56µs | +110.2% |  | 115.66µs | 335.87µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 543.16µs | +48.3% |  | 226.47µs | 613.34µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.603ms | +47.6% |  | 1.502ms | 3.680ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 23.31µs | +102.6% |  | 8.86µs | 25.72µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 41.42µs | +81.7% |  | 18.99µs | 41.96µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 267.41µs | +33.9% |  | 131.49µs | 306.29µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 710.87µs | +78.5% |  | 283.86µs | 758.37µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.081ms | +18.2% |  | 526.91µs | 1.238ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 10.454ms | +73.5% |  | 3.820ms | 10.929ms | 30 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 258.11µs | +55.9% |  | 139.67µs | 273.57µs | 30 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.217ms | +47.4% |  | 1.284ms | 2.358ms | 30 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.117ms | +46.9% |  | 640.97µs | 1.191ms | 30 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 307.94µs | +65.0% |  | 169.29µs | 320.51µs | 30 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.543ms | +55.4% |  | 1.481ms | 2.684ms | 30 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.286ms | +54.7% |  | 754.32µs | 1.366ms | 30 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 346.14µs | +38.7% |  | 180.11µs | 351.68µs | 30 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.220ms | +50.0% |  | 13.426ms | 27.431ms | 30 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 666.415ms | -0.9% |  | 372.567ms | 850.924ms | 30 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 231.39µs | +73.7% |  | 126.20µs | 241.50µs | 30 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.836ms | +67.4% |  | 1.036ms | 1.901ms | 30 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 933.65µs | +67.5% |  | 525.94µs | 976.37µs | 30 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 209.87µs | +28.6% |  | 98.24µs | 210.85µs | 30 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 981.31µs | +27.1% |  | 466.98µs | 988.93µs | 30 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 231.28µs | +34.2% |  | 112.60µs | 234.77µs | 30 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.014ms | +32.2% |  | 495.45µs | 1.022ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.543ms | +49.5% |  | 1.937ms | 3.798ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.554ms | +46.5% |  | 2.035ms | 3.808ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.508ms | +49.6% |  | 1.871ms | 3.740ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.667ms | +66.9% |  | 1.775ms | 3.817ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.226ms | +42.6% |  | 1.169ms | 2.385ms | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.300ms | +54.4% |  | 1.765ms | 3.512ms | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.369ms | +55.5% |  | 1.686ms | 3.507ms | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 249.36µs | +6.5% |  | 145.55µs | 305.20µs | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 143.23µs | +50.6% |  | 79.61µs | 150.40µs | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.741ms | +56.7% |  | 911.65µs | 1.825ms | 30 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.975ms | +51.4% |  | 943.48µs | 2.116ms | 30 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.107ms | +52.5% |  | 1.007ms | 2.186ms | 30 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 53.76µs | +71.3% |  | 28.60µs | 54.82µs | 30 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 53.74µs | +57.3% |  | 29.62µs | 55.03µs | 30 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 70.76µs | +25.9% |  | 40.73µs | 74.32µs | 30 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.533ms | +42.2% |  | 764.60µs | 1.600ms | 30 |

informational; points come from different runners of the same class, so read trends, not single deltas.
