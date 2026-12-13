## aui-perf nightly record

_25 points · 2026-11-19T04:31:14.259Z to 2026-12-13T04:34:37.133Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 848.47µs | +40.2% |  | 449.05µs | 864.27µs | 25 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.198ms | +33.1% |  | 670.11µs | 1.217ms | 25 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 56.27µs | +21.0% |  | 30.77µs | 58.22µs | 25 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 642.55µs | +25.1% |  | 364.87µs | 666.48µs | 25 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 10.022ms | +26.3% |  | 5.673ms | 10.380ms | 25 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 281.51µs | +24.1% |  | 150.77µs | 284.42µs | 25 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.522ms | +15.1% |  | 1.402ms | 2.627ms | 25 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.924ms | +17.7% |  | 5.633ms | 10.360ms | 25 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.63µs | +31.8% |  | 5.41µs | 10.11µs | 25 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 85.87µs | +42.2% |  | 45.89µs | 86.00µs | 25 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 339.10µs | +42.3% |  | 169.27µs | 343.72µs | 25 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 138.93µs | +100.5% |  | 50.14µs | 140.38µs | 25 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 81.75µs | +124.7% |  | 25.08µs | 82.71µs | 25 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 81.50µs | +123.3% |  | 26.85µs | 83.70µs | 25 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 314.34µs | +43.6% |  | 154.44µs | 322.25µs | 25 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 74.62µs | +35.1% |  | 38.34µs | 77.43µs | 25 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 669.67µs | +21.9% |  | 413.60µs | 712.84µs | 25 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.75µs | +30.8% |  | 5.34µs | 10.45µs | 25 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 82.07µs | +40.3% |  | 47.64µs | 84.54µs | 25 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 755.92µs | +40.3% |  | 385.44µs | 762.23µs | 25 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.988ms | +35.0% |  | 3.339ms | 6.049ms | 25 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.494ms | +36.7% |  | 13.525ms | 24.004ms | 25 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 348.29µs | +40.6% |  | 198.52µs | 359.72µs | 25 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.320ms | +34.5% |  | 1.949ms | 3.455ms | 25 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.180ms | +34.0% |  | 7.824ms | 13.626ms | 25 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 276.80µs | +29.0% |  | 144.37µs | 296.34µs | 25 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.186ms | +18.4% |  | 1.045ms | 2.259ms | 25 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 68.22µs | +24.6% |  | 33.13µs | 70.66µs | 25 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 696.33µs | +35.5% |  | 345.37µs | 721.09µs | 25 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.636ms | +37.1% |  | 1.860ms | 3.843ms | 25 |
| external-message-conversion › core: external message tool results › 100 matches | 80.26µs | +30.0% |  | 39.67µs | 81.73µs | 25 |
| external-message-conversion › core: external message tool results › 1000 matches | 799.04µs | +31.7% |  | 394.88µs | 822.04µs | 25 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.167ms | +26.8% |  | 2.072ms | 4.273ms | 25 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 42.86µs | +36.3% |  | 20.91µs | 42.96µs | 25 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 420.72µs | +44.3% |  | 200.48µs | 420.72µs | 25 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.218ms | +38.4% |  | 1.064ms | 2.218ms | 25 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs | +48.4% |  | 0.16µs | 0.29µs | 25 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.46µs | +31.1% |  | 0.26µs | 0.47µs | 25 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.44µs | +34.6% |  | 1.43µs | 2.47µs | 25 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.66µs | +48.0% |  | 0.37µs | 0.68µs | 25 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.55µs | +41.3% |  | 1.68µs | 3.55µs | 25 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 32.09µs | +39.1% |  | 14.72µs | 32.09µs | 25 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 141.30µs | +9.2% |  | 88.94µs | 150.94µs | 25 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 798.81µs | +13.4% |  | 431.86µs | 875.81µs | 25 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.810ms | +16.5% |  | 1.357ms | 2.944ms | 25 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.66µs | +9.8% |  | 97.64µs | 210.03µs | 25 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.656ms | +15.8% |  | 1.811ms | 3.866ms | 25 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 498.60µs | +32.5% |  | 244.73µs | 513.75µs | 25 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 719.83µs | +24.0% |  | 367.27µs | 723.77µs | 25 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.925ms | +10.9% |  | 3.568ms | 8.157ms | 25 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 932.63µs | +4.3% |  | 446.53µs | 959.53µs | 25 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.160ms | +41.6% |  | 10.165ms | 24.642ms | 25 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.631ms | +33.8% |  | 1.745ms | 3.956ms | 25 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.764ms | +25.5% |  | 1.347ms | 2.794ms | 25 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.083ms | +26.5% |  | 1.458ms | 3.170ms | 25 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.356ms | +26.6% |  | 1.639ms | 3.392ms | 25 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.962ms | +32.2% |  | 10.788ms | 21.962ms | 25 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.989ms | +28.2% |  | 12.668ms | 23.139ms | 25 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.509ms | +13.8% |  | 755.75µs | 1.617ms | 25 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.173ms | +29.7% |  | 1.415ms | 3.274ms | 25 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.106ms | +30.9% |  | 5.356ms | 10.349ms | 25 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.166ms | -6.2% |  | 1.159ms | 1.524ms | 25 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.961ms | +31.8% |  | 1.152ms | 2.002ms | 25 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.789ms | +3.8% |  | 2.689ms | 5.349ms | 25 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 324.98µs | +31.4% |  | 184.78µs | 356.74µs | 25 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.634ms | +27.8% |  | 1.541ms | 2.851ms | 25 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 295.675ms | +36.6% |  | 149.183ms | 312.966ms | 25 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.623ms | +22.5% |  | 7.645ms | 13.543ms | 25 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.24µs | +35.3% |  | 1.18µs | 2.32µs | 25 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.32µs | +57.0% |  | 5.40µs | 10.68µs | 25 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 39.14µs | +32.1% |  | 18.49µs | 48.04µs | 25 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.43µs | +7.8% |  | 4.56µs | 7.35µs | 25 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.45µs | +21.5% |  | 13.15µs | 24.21µs | 25 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.69µs | +10.2% |  | 40.55µs | 72.66µs | 25 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 268.04µs | +34.0% |  | 183.03µs | 344.23µs | 25 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.075ms | +32.2% |  | 3.218ms | 7.315ms | 25 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 48.057ms | +69.3% |  | 22.883ms | 48.410ms | 25 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 471.094ms | +43.6% |  | 290.236ms | 511.118ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 631.86µs | +50.0% |  | 252.22µs | 718.94µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 930.02µs | +22.1% |  | 421.34µs | 1.004ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.645ms | +2.2% |  | 1.926ms | 5.423ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 606.92µs | +23.9% |  | 260.90µs | 666.54µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.536ms | +18.5% |  | 757.01µs | 1.674ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 14.520ms | +55.7% |  | 7.157ms | 17.306ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 624.17µs | +42.4% |  | 254.45µs | 677.16µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.193ms | +23.8% |  | 538.98µs | 1.301ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 9.020ms | +39.9% |  | 4.495ms | 11.092ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 318.32µs | +62.5% |  | 115.66µs | 335.87µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 548.91µs | +38.2% |  | 256.62µs | 613.34µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.274ms | +22.4% |  | 1.749ms | 3.680ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 24.32µs | +85.5% |  | 9.16µs | 25.72µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 41.01µs | +54.9% |  | 19.49µs | 41.96µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 260.57µs | +15.8% |  | 131.49µs | 306.29µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 732.19µs | +54.1% |  | 293.92µs | 758.37µs | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.128ms | +10.4% |  | 527.96µs | 1.238ms | 25 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 9.276ms | +46.4% |  | 5.162ms | 10.929ms | 25 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 260.05µs | +27.0% |  | 139.67µs | 273.57µs | 25 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.211ms | +20.4% |  | 1.304ms | 2.358ms | 25 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.125ms | +20.0% |  | 640.97µs | 1.191ms | 25 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 317.60µs | +36.4% |  | 170.27µs | 320.51µs | 25 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.584ms | +29.9% |  | 1.481ms | 2.684ms | 25 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.310ms | +27.1% |  | 754.32µs | 1.366ms | 25 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 348.03µs | +20.4% |  | 180.11µs | 351.68µs | 25 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.455ms | +38.8% |  | 14.315ms | 27.431ms | 25 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 658.718ms | -12.7% |  | 383.751ms | 850.924ms | 25 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 236.23µs | +43.0% |  | 126.38µs | 241.50µs | 25 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.850ms | +38.2% |  | 1.036ms | 1.901ms | 25 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 951.70µs | +36.7% |  | 525.94µs | 976.37µs | 25 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 208.99µs | +20.6% |  | 100.49µs | 210.85µs | 25 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 977.47µs | +18.7% |  | 491.06µs | 988.93µs | 25 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 230.69µs | +21.3% |  | 114.06µs | 234.77µs | 25 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.013ms | +18.0% |  | 509.25µs | 1.022ms | 25 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.589ms | +30.3% |  | 1.950ms | 3.798ms | 25 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.617ms | +34.6% |  | 2.035ms | 3.808ms | 25 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.551ms | +36.3% |  | 1.871ms | 3.740ms | 25 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.758ms | +37.5% |  | 1.924ms | 3.817ms | 25 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.219ms | +16.2% |  | 1.171ms | 2.385ms | 25 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.442ms | +30.5% |  | 1.765ms | 3.512ms | 25 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.414ms | +28.2% |  | 1.686ms | 3.507ms | 25 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 248.52µs | +37.3% |  | 145.55µs | 305.20µs | 25 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 150.40µs | +45.4% |  | 79.61µs | 150.40µs | 25 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.812ms | +32.7% |  | 911.65µs | 1.825ms | 25 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.944ms | +28.1% |  | 943.48µs | 2.116ms | 25 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.059ms | +23.5% |  | 1.007ms | 2.186ms | 25 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 53.88µs | +46.7% |  | 28.60µs | 54.82µs | 25 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 54.15µs | +37.8% |  | 29.62µs | 55.03µs | 25 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 72.33µs | +33.6% |  | 41.25µs | 74.32µs | 25 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.564ms | +23.6% |  | 764.60µs | 1.600ms | 25 |

informational; points come from different runners of the same class, so read trends, not single deltas.
