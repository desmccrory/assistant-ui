## aui-perf nightly record

_16 points · 2026-11-19T04:31:14.259Z to 2026-12-04T04:29:28.909Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 859.37µs | +27.6% |  | 449.05µs | 864.27µs | 16 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.207ms | +20.2% |  | 670.11µs | 1.217ms | 16 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 56.75µs | +23.1% |  | 30.77µs | 58.22µs | 16 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 645.33µs | +21.4% |  | 364.87µs | 666.48µs | 16 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 10.043ms | +22.0% |  | 5.673ms | 10.380ms | 16 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 281.09µs | +26.5% |  | 150.77µs | 284.42µs | 16 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.516ms | +22.0% |  | 1.402ms | 2.627ms | 16 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.972ms | +21.5% |  | 5.633ms | 10.360ms | 16 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.56µs | +17.1% |  | 5.41µs | 10.11µs | 16 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 85.81µs | +26.2% |  | 45.89µs | 86.00µs | 16 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 341.00µs | +28.2% |  | 169.27µs | 343.72µs | 16 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 137.67µs | +65.0% |  | 50.14µs | 140.38µs | 16 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 81.23µs | +82.6% |  | 25.08µs | 82.71µs | 16 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 81.50µs | +91.4% |  | 26.85µs | 83.70µs | 16 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 309.99µs | +16.4% |  | 154.44µs | 322.25µs | 16 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 74.27µs | +35.4% |  | 38.34µs | 77.43µs | 16 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 681.82µs | +23.9% |  | 413.60µs | 712.84µs | 16 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.02µs | +30.3% |  | 5.34µs | 10.45µs | 16 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 81.98µs | +30.3% |  | 47.64µs | 84.54µs | 16 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 748.18µs | +24.1% |  | 385.44µs | 762.23µs | 16 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.984ms | +17.0% |  | 3.339ms | 6.049ms | 16 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.554ms | +16.5% |  | 13.525ms | 24.004ms | 16 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 346.66µs | +18.3% |  | 198.52µs | 359.72µs | 16 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.269ms | +11.2% |  | 1.949ms | 3.455ms | 16 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.129ms | +10.9% |  | 8.019ms | 13.626ms | 16 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 284.59µs | +30.8% |  | 144.37µs | 296.34µs | 16 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.196ms | +50.1% |  | 1.045ms | 2.259ms | 16 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 70.66µs | +39.5% |  | 33.13µs | 70.66µs | 16 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 721.09µs | +41.7% |  | 345.37µs | 721.09µs | 16 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.782ms | +39.0% |  | 1.860ms | 3.843ms | 16 |
| external-message-conversion › core: external message tool results › 100 matches | 81.73µs | +38.7% |  | 39.67µs | 81.73µs | 16 |
| external-message-conversion › core: external message tool results › 1000 matches | 822.04µs | +37.1% |  | 394.88µs | 822.04µs | 16 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.260ms | +36.2% |  | 2.072ms | 4.273ms | 16 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 42.96µs | +36.4% |  | 20.91µs | 42.96µs | 16 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 415.95µs | +38.2% |  | 200.48µs | 416.18µs | 16 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.208ms | +38.9% |  | 1.064ms | 2.208ms | 16 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs | +28.4% |  | 0.16µs | 0.29µs | 16 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.47µs | +25.0% |  | 0.26µs | 0.47µs | 16 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.46µs | +13.0% |  | 1.43µs | 2.47µs | 16 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.67µs | +33.6% |  | 0.38µs | 0.68µs | 16 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.45µs | +34.2% |  | 1.68µs | 3.51µs | 16 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 31.56µs | +31.4% |  | 14.72µs | 31.97µs | 16 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 141.63µs | +20.1% |  | 88.94µs | 150.94µs | 16 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 819.80µs | +32.5% |  | 431.86µs | 875.81µs | 16 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.822ms | +32.7% |  | 1.357ms | 2.944ms | 16 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.42µs | +28.2% |  | 97.64µs | 210.03µs | 16 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.642ms | +32.1% |  | 1.811ms | 3.866ms | 16 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 510.05µs | +29.9% |  | 244.73µs | 513.75µs | 16 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 723.77µs | +44.3% |  | 367.27µs | 723.77µs | 16 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.507ms | +22.9% |  | 3.568ms | 8.157ms | 16 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 931.36µs | +25.3% |  | 446.53µs | 959.53µs | 16 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.287ms | +44.7% |  | 10.165ms | 24.642ms | 16 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.585ms | +30.0% |  | 1.745ms | 3.956ms | 16 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.755ms | +42.4% |  | 1.347ms | 2.794ms | 16 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.170ms | +35.6% |  | 1.458ms | 3.170ms | 16 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.345ms | +34.8% |  | 1.639ms | 3.392ms | 16 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.869ms | +29.2% |  | 10.788ms | 21.869ms | 16 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 23.102ms | +25.7% |  | 12.668ms | 23.102ms | 16 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.536ms | +47.9% |  | 755.75µs | 1.617ms | 16 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.212ms | +48.0% |  | 1.415ms | 3.274ms | 16 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.181ms | +34.0% |  | 5.356ms | 10.349ms | 16 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.182ms | -12.1% |  | 1.159ms | 1.524ms | 16 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.791ms | +23.1% |  | 1.152ms | 1.993ms | 16 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.720ms | +8.3% |  | 2.689ms | 5.002ms | 16 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 331.40µs | +26.7% |  | 184.78µs | 356.74µs | 16 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.675ms | +22.2% |  | 1.546ms | 2.851ms | 16 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 301.039ms | +35.9% |  | 149.183ms | 312.966ms | 16 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.655ms | +15.9% |  | 7.645ms | 13.543ms | 16 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.26µs | +19.3% |  | 1.18µs | 2.32µs | 16 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.56µs | -2.7% |  | 5.40µs | 10.68µs | 16 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 43.68µs | +9.0% |  | 18.49µs | 48.04µs | 16 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.42µs | -12.6% |  | 4.56µs | 7.35µs | 16 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.50µs | -6.9% |  | 13.15µs | 24.21µs | 16 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.78µs | -13.6% |  | 40.55µs | 72.66µs | 16 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 273.29µs | +12.2% |  | 183.03µs | 344.23µs | 16 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.219ms | +49.9% |  | 3.218ms | 7.315ms | 16 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 47.140ms | +37.0% |  | 22.883ms | 48.410ms | 16 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 491.721ms | +22.6% |  | 290.236ms | 511.118ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 689.03µs | +38.4% |  | 252.22µs | 689.03µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 990.65µs | +30.9% |  | 421.34µs | 1.004ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.648ms | +44.4% |  | 1.926ms | 5.423ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 637.62µs | +32.5% |  | 260.90µs | 666.54µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.491ms | +25.0% |  | 757.01µs | 1.674ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 16.217ms | +17.5% |  | 7.157ms | 17.306ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 562.01µs | +17.1% |  | 254.45µs | 667.45µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.134ms | +34.2% |  | 538.98µs | 1.197ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 8.223ms | -7.1% |  | 4.495ms | 11.092ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 312.75µs | +15.6% |  | 115.66µs | 335.87µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 539.42µs | +17.2% |  | 256.62µs | 552.78µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.680ms | +28.3% |  | 1.749ms | 3.680ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 23.09µs | +64.6% |  | 9.16µs | 25.72µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 41.96µs | +52.4% |  | 19.49µs | 41.96µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 278.83µs | +37.4% |  | 131.49µs | 306.29µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 709.17µs | +56.7% |  | 293.92µs | 714.62µs | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.148ms | +36.4% |  | 527.96µs | 1.238ms | 16 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.255ms | -17.7% |  | 5.162ms | 10.929ms | 16 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 262.52µs | +28.8% |  | 139.67µs | 273.57µs | 16 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.243ms | +24.3% |  | 1.304ms | 2.358ms | 16 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.132ms | +23.9% |  | 640.97µs | 1.191ms | 16 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 312.46µs | +27.2% |  | 170.27µs | 320.51µs | 16 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.561ms | +19.0% |  | 1.481ms | 2.684ms | 16 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.306ms | +19.9% |  | 754.32µs | 1.366ms | 16 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 348.67µs | +30.1% |  | 180.11µs | 351.68µs | 16 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.494ms | +23.7% |  | 14.315ms | 27.431ms | 16 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 668.548ms | +39.1% |  | 383.751ms | 850.924ms | 16 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 238.19µs | +25.8% |  | 127.02µs | 241.50µs | 16 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.865ms | +17.9% |  | 1.036ms | 1.901ms | 16 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 961.02µs | +19.7% |  | 525.94µs | 976.37µs | 16 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 210.00µs | +27.9% |  | 100.49µs | 210.85µs | 16 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 975.14µs | +28.4% |  | 491.06µs | 988.93µs | 16 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 230.81µs | +28.2% |  | 114.06µs | 234.77µs | 16 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.008ms | +25.8% |  | 509.25µs | 1.022ms | 16 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.798ms | +41.3% |  | 1.950ms | 3.798ms | 16 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.808ms | +38.6% |  | 2.035ms | 3.808ms | 16 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.740ms | +42.1% |  | 1.871ms | 3.740ms | 16 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.817ms | +43.9% |  | 1.924ms | 3.817ms | 16 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.385ms | +39.9% |  | 1.171ms | 2.385ms | 16 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.340ms | +32.0% |  | 1.765ms | 3.512ms | 16 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.418ms | +35.2% |  | 1.686ms | 3.507ms | 16 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 254.35µs | +27.6% |  | 145.55µs | 305.20µs | 16 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 144.66µs | +33.2% |  | 79.61µs | 148.44µs | 16 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.720ms | +30.3% |  | 911.65µs | 1.825ms | 16 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.965ms | +34.1% |  | 943.48µs | 2.116ms | 16 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.080ms | +35.7% |  | 1.007ms | 2.180ms | 16 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 54.18µs | +36.5% |  | 28.60µs | 54.18µs | 16 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 54.02µs | +30.8% |  | 29.62µs | 54.71µs | 16 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 71.73µs | +28.9% |  | 41.25µs | 74.32µs | 16 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.532ms | +36.0% |  | 764.60µs | 1.600ms | 16 |

informational; points come from different runners of the same class, so read trends, not single deltas.
