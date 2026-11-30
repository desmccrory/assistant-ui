## aui-perf nightly record

_12 points · 2026-11-19T04:31:14.259Z to 2026-11-30T04:33:41.377Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 854.46µs | +16.5% |  | 449.05µs | 864.27µs | 12 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.217ms | +15.3% |  | 670.11µs | 1.217ms | 12 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 57.72µs | +14.2% |  | 30.77µs | 58.22µs | 12 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 649.58µs | +7.3% |  | 368.08µs | 666.48µs | 12 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 10.082ms | +4.8% |  | 5.673ms | 10.380ms | 12 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 284.42µs | +11.9% |  | 150.77µs | 284.42µs | 12 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.543ms | +6.8% |  | 1.402ms | 2.627ms | 12 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.982ms | +7.2% |  | 5.633ms | 10.360ms | 12 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.64µs | +14.5% |  | 5.41µs | 10.11µs | 12 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 86.00µs | +23.0% |  | 45.89µs | 86.00µs | 12 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 343.72µs | +24.5% |  | 169.27µs | 343.72µs | 12 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 140.38µs | +67.3% |  | 50.14µs | 140.38µs | 12 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 82.71µs | +90.4% |  | 25.08µs | 82.71µs | 12 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 82.99µs | +99.8% |  | 26.85µs | 83.70µs | 12 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 322.25µs | +6.2% |  | 154.44µs | 322.25µs | 12 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 72.18µs | +4.4% |  | 38.34µs | 77.43µs | 12 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 712.84µs | +18.3% |  | 413.60µs | 712.84µs | 12 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.88µs | +8.0% |  | 5.34µs | 10.45µs | 12 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 84.54µs | +18.2% |  | 47.64µs | 84.54µs | 12 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 762.23µs | +22.5% |  | 385.44µs | 762.23µs | 12 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 6.012ms | +19.5% |  | 3.339ms | 6.049ms | 12 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 24.004ms | +24.1% |  | 13.525ms | 24.004ms | 12 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 348.46µs | +22.2% |  | 198.52µs | 359.72µs | 12 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.291ms | +13.7% |  | 1.949ms | 3.455ms | 12 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.162ms | +18.2% |  | 8.019ms | 13.626ms | 12 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 296.34µs | +13.8% |  | 144.37µs | 296.34µs | 12 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.121ms | -6.1% |  | 1.045ms | 2.259ms | 12 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 68.22µs | +13.0% |  | 33.13µs | 69.92µs | 12 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 712.58µs | +18.4% |  | 345.37µs | 712.58µs | 12 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.733ms | +20.1% |  | 1.860ms | 3.843ms | 12 |
| external-message-conversion › core: external message tool results › 100 matches | 80.62µs | +14.8% |  | 39.67µs | 80.62µs | 12 |
| external-message-conversion › core: external message tool results › 1000 matches | 806.57µs | +14.2% |  | 394.88µs | 806.57µs | 12 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.264ms | +13.4% |  | 2.072ms | 4.273ms | 12 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.17µs | +12.3% |  | 20.91µs | 42.30µs | 12 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 414.65µs | +15.8% |  | 200.48µs | 416.18µs | 12 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.195ms | +18.1% |  | 1.064ms | 2.195ms | 12 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.29µs | +26.5% |  | 0.16µs | 0.29µs | 12 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.47µs | +24.2% |  | 0.26µs | 0.47µs | 12 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.46µs | +13.3% |  | 1.43µs | 2.47µs | 12 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.68µs | +29.0% |  | 0.38µs | 0.68µs | 12 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.49µs | +20.3% |  | 1.68µs | 3.51µs | 12 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 31.74µs | +20.5% |  | 14.72µs | 31.97µs | 12 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 150.18µs | +5.2% |  | 88.94µs | 150.94µs | 12 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 875.81µs | +5.7% |  | 431.86µs | 875.81µs | 12 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.944ms | +6.2% |  | 1.357ms | 2.944ms | 12 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.78µs | -1.5% |  | 97.64µs | 210.03µs | 12 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.866ms | +6.5% |  | 1.811ms | 3.866ms | 12 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 512.19µs | +14.3% |  | 244.73µs | 513.75µs | 12 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 722.40µs | +8.0% |  | 367.27µs | 722.40µs | 12 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.532ms | -7.7% |  | 3.568ms | 8.157ms | 12 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 935.03µs | -2.6% |  | 446.53µs | 959.53µs | 12 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.642ms | +24.5% |  | 10.165ms | 24.642ms | 12 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.732ms | +15.1% |  | 1.745ms | 3.956ms | 12 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.794ms | +12.8% |  | 1.347ms | 2.794ms | 12 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.145ms | +13.6% |  | 1.458ms | 3.145ms | 12 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.392ms | +12.1% |  | 1.639ms | 3.392ms | 12 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.099ms | +13.0% |  | 10.788ms | 21.099ms | 12 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.902ms | +14.2% |  | 12.668ms | 22.902ms | 12 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.617ms | +6.4% |  | 755.75µs | 1.617ms | 12 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.274ms | +12.5% |  | 1.415ms | 3.274ms | 12 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.349ms | +14.9% |  | 5.356ms | 10.349ms | 12 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.188ms | -4.8% |  | 1.159ms | 1.524ms | 12 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.993ms | +14.3% |  | 1.152ms | 1.993ms | 12 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 5.002ms | +5.7% |  | 2.689ms | 5.002ms | 12 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 356.74µs | +15.1% |  | 184.78µs | 356.74µs | 12 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.845ms | +12.7% |  | 1.546ms | 2.851ms | 12 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 302.040ms | +17.6% |  | 149.183ms | 312.966ms | 12 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 13.242ms | +6.6% |  | 7.867ms | 13.543ms | 12 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.27µs | +6.5% |  | 1.18µs | 2.32µs | 12 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 10.27µs | +24.1% |  | 5.40µs | 10.68µs | 12 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 45.54µs | +18.1% |  | 18.49µs | 48.04µs | 12 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.41µs | -3.9% |  | 4.56µs | 7.35µs | 12 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.86µs | -3.9% |  | 13.15µs | 24.21µs | 12 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.58µs | -2.9% |  | 40.55µs | 72.66µs | 12 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 284.61µs | +29.1% |  | 183.03µs | 344.23µs | 12 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.315ms | +26.5% |  | 3.218ms | 7.315ms | 12 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 48.410ms | +37.7% |  | 22.883ms | 48.410ms | 12 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 511.118ms | +37.1% |  | 303.432ms | 511.118ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 655.67µs | +44.6% |  | 252.22µs | 655.67µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 1.004ms | +23.4% |  | 421.34µs | 1.004ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 5.423ms | +42.5% |  | 1.926ms | 5.423ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 666.54µs | +58.8% |  | 260.90µs | 666.54µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.671ms | +11.9% |  | 757.01µs | 1.674ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 17.306ms | +62.2% |  | 7.157ms | 17.306ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 603.17µs | +33.8% |  | 254.45µs | 667.45µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.109ms | -0.4% |  | 538.98µs | 1.197ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 11.092ms | +60.6% |  | 4.495ms | 11.092ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 335.87µs | +71.2% |  | 115.66µs | 335.87µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 552.78µs | +23.7% |  | 256.62µs | 552.78µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.304ms | +1.6% |  | 1.749ms | 3.392ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 24.71µs | +67.1% |  | 9.16µs | 25.72µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 41.11µs | +38.4% |  | 19.49µs | 41.11µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 274.46µs | +5.4% |  | 131.49µs | 306.29µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 672.27µs | +11.5% |  | 293.92µs | 714.62µs | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.206ms | +6.2% |  | 527.96µs | 1.238ms | 12 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 10.490ms | +49.6% |  | 5.162ms | 10.929ms | 12 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 269.08µs | +16.9% |  | 139.67µs | 273.57µs | 12 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.274ms | +9.3% |  | 1.304ms | 2.358ms | 12 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.141ms | +9.4% |  | 640.97µs | 1.191ms | 12 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 320.51µs | +23.9% |  | 170.27µs | 320.51µs | 12 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.608ms | +14.1% |  | 1.481ms | 2.684ms | 12 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.336ms | +14.8% |  | 754.32µs | 1.366ms | 12 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 351.68µs | +7.1% |  | 180.11µs | 351.68µs | 12 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 27.431ms | +25.9% |  | 14.315ms | 27.431ms | 12 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 683.626ms | -19.7% |  | 383.751ms | 850.924ms | 12 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 241.50µs | +24.4% |  | 127.23µs | 241.50µs | 12 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.877ms | +19.6% |  | 1.052ms | 1.901ms | 12 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 959.27µs | +20.0% |  | 534.39µs | 976.37µs | 12 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 210.85µs | +10.7% |  | 100.49µs | 210.85µs | 12 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 988.93µs | +11.3% |  | 491.06µs | 988.93µs | 12 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 234.77µs | +11.4% |  | 114.06µs | 234.77µs | 12 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.022ms | +10.2% |  | 509.25µs | 1.022ms | 12 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.686ms | +15.5% |  | 1.950ms | 3.714ms | 12 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.633ms | +17.2% |  | 2.035ms | 3.717ms | 12 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.634ms | +16.3% |  | 1.871ms | 3.698ms | 12 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.793ms | +20.1% |  | 1.924ms | 3.793ms | 12 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.315ms | +11.8% |  | 1.171ms | 2.350ms | 12 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.460ms | +17.5% |  | 1.765ms | 3.512ms | 12 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.489ms | +19.0% |  | 1.686ms | 3.507ms | 12 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 254.54µs | +4.4% |  | 145.55µs | 305.20µs | 12 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 148.44µs | +26.9% |  | 79.61µs | 148.44µs | 12 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.750ms | +14.9% |  | 911.65µs | 1.825ms | 12 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.062ms | +16.9% |  | 943.48µs | 2.116ms | 12 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.180ms | +14.2% |  | 1.007ms | 2.180ms | 12 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 54.02µs | +23.0% |  | 28.60µs | 54.18µs | 12 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 54.71µs | +22.9% |  | 29.62µs | 54.71µs | 12 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 74.32µs | +13.3% |  | 41.25µs | 74.32µs | 12 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.568ms | +12.2% |  | 764.60µs | 1.600ms | 12 |

informational; points come from different runners of the same class, so read trends, not single deltas.
