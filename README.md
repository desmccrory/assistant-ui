## aui-perf nightly record

_17 points · 2026-11-19T04:31:14.259Z to 2026-12-05T04:29:28.461Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 678.79µs | +6.9% |  | 449.05µs | 864.27µs | 17 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.006ms | +6.5% |  | 670.11µs | 1.217ms | 17 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 45.11µs | -0.7% |  | 30.77µs | 58.22µs | 17 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 523.02µs | +0.1% |  | 364.87µs | 666.48µs | 17 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 8.101ms | -1.6% |  | 5.673ms | 10.380ms | 17 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 218.02µs | -1.8% |  | 150.77µs | 284.42µs | 17 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.019ms | +2.6% |  | 1.402ms | 2.627ms | 17 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 8.073ms | +1.3% |  | 5.633ms | 10.360ms | 17 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.17µs | +7.9% |  | 5.41µs | 10.11µs | 17 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 67.80µs | +8.8% |  | 45.89µs | 86.00µs | 17 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 264.61µs | +8.6% |  | 169.27µs | 343.72µs | 17 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 80.17µs | +15.2% |  | 50.14µs | 140.38µs | 17 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 43.34µs | +18.0% |  | 25.08µs | 82.71µs | 17 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 42.62µs | +10.9% |  | 26.85µs | 83.70µs | 17 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 254.17µs | +11.8% |  | 154.44µs | 322.25µs | 17 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 53.43µs | -7.1% |  | 38.34µs | 77.43µs | 17 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 544.16µs | -1.5% |  | 413.60µs | 712.84µs | 17 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 7.50µs | -3.4% |  | 5.34µs | 10.45µs | 17 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 61.27µs | -1.6% |  | 47.64µs | 84.54µs | 17 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 593.16µs | +9.5% |  | 385.44µs | 762.23µs | 17 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.147ms | +15.1% |  | 3.339ms | 6.049ms | 17 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 20.197ms | +16.5% |  | 13.525ms | 24.004ms | 17 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 294.66µs | +15.9% |  | 198.52µs | 359.72µs | 17 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.842ms | +12.1% |  | 1.949ms | 3.455ms | 17 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.328ms | +15.6% |  | 8.019ms | 13.626ms | 17 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 221.20µs | -1.0% |  | 144.37µs | 296.34µs | 17 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.733ms | -11.0% |  | 1.045ms | 2.259ms | 17 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 50.49µs | -5.5% |  | 33.13µs | 70.66µs | 17 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 508.84µs | -3.0% |  | 345.37µs | 721.09µs | 17 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.703ms | -1.6% |  | 1.860ms | 3.843ms | 17 |
| external-message-conversion › core: external message tool results › 100 matches | 60.54µs | -3.3% |  | 39.67µs | 81.73µs | 17 |
| external-message-conversion › core: external message tool results › 1000 matches | 614.74µs | -0.6% |  | 394.88µs | 822.04µs | 17 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.199ms | -3.3% |  | 2.072ms | 4.273ms | 17 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 32.33µs | -0.0% |  | 20.91µs | 42.96µs | 17 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 303.87µs | -1.4% |  | 200.48µs | 416.18µs | 17 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.631ms | +1.6% |  | 1.064ms | 2.208ms | 17 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.21µs | +6.6% |  | 0.16µs | 0.29µs | 17 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.37µs | +1.4% |  | 0.26µs | 0.47µs | 17 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.14µs | +16.8% |  | 1.43µs | 2.47µs | 17 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.49µs | +5.4% |  | 0.38µs | 0.68µs | 17 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.49µs | -5.9% |  | 1.68µs | 3.51µs | 17 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 22.95µs | -4.8% |  | 14.72µs | 31.97µs | 17 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 115.88µs | -14.6% |  | 88.94µs | 150.94µs | 17 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 607.86µs | -18.8% |  | 431.86µs | 875.81µs | 17 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.118ms | -19.0% |  | 1.357ms | 2.944ms | 17 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 161.23µs | -18.1% |  | 97.64µs | 210.03µs | 17 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.745ms | -18.5% |  | 1.811ms | 3.866ms | 17 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 390.19µs | -6.4% |  | 244.73µs | 513.75µs | 17 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 509.82µs | -13.7% |  | 367.27µs | 723.77µs | 17 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 6.113ms | -18.6% |  | 3.568ms | 8.157ms | 17 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 737.91µs | -16.7% |  | 446.53µs | 959.53µs | 17 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 16.285ms | -9.7% |  | 10.165ms | 24.642ms | 17 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.748ms | -4.6% |  | 1.745ms | 3.956ms | 17 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.944ms | -12.2% |  | 1.347ms | 2.794ms | 17 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.331ms | -11.1% |  | 1.458ms | 3.170ms | 17 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.468ms | -10.6% |  | 1.639ms | 3.392ms | 17 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 17.110ms | -2.5% |  | 10.788ms | 21.869ms | 17 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 17.875ms | -5.9% |  | 12.668ms | 23.102ms | 17 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.026ms | -28.4% |  | 755.75µs | 1.617ms | 17 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.121ms | -20.0% |  | 1.415ms | 3.274ms | 17 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.497ms | -5.5% |  | 5.356ms | 10.349ms | 17 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.413ms | +10.1% |  | 1.159ms | 1.524ms | 17 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.484ms | -6.8% |  | 1.152ms | 1.993ms | 17 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.179ms | -12.3% |  | 2.689ms | 5.002ms | 17 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 256.55µs | +0.9% |  | 184.78µs | 356.74µs | 17 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.186ms | +6.7% |  | 1.546ms | 2.851ms | 17 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 211.122ms | -5.0% |  | 149.183ms | 312.966ms | 17 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 10.871ms | +12.9% |  | 7.645ms | 13.543ms | 17 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.88µs | +8.0% |  | 1.18µs | 2.32µs | 17 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.77µs | +57.9% |  | 5.40µs | 10.68µs | 17 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 37.76µs | +24.5% |  | 18.49µs | 48.04µs | 17 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 7.34µs | +16.7% |  | 4.56µs | 7.35µs | 17 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.28µs | +14.4% |  | 13.15µs | 24.21µs | 17 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 72.57µs | +19.7% |  | 40.55µs | 72.66µs | 17 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 265.40µs | +26.7% |  | 183.03µs | 344.23µs | 17 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.571ms | -10.9% |  | 3.218ms | 7.315ms | 17 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 30.269ms | +8.4% |  | 22.883ms | 48.410ms | 17 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 394.258ms | +19.7% |  | 290.236ms | 511.118ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 497.83µs | +19.8% |  | 252.22µs | 689.03µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 754.32µs | +6.8% |  | 421.34µs | 1.004ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.258ms | -14.5% |  | 1.926ms | 5.423ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 527.57µs | +13.2% |  | 260.90µs | 666.54µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.154ms | -12.2% |  | 757.01µs | 1.674ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 11.557ms | +24.0% |  | 7.157ms | 17.306ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 472.55µs | +20.1% |  | 254.45µs | 667.45µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 852.07µs | -9.5% |  | 538.98µs | 1.197ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.579ms | +20.7% |  | 4.495ms | 11.092ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 269.60µs | +44.4% |  | 115.66µs | 335.87µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 444.52µs | +11.2% |  | 256.62µs | 552.78µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.858ms | +4.2% |  | 1.749ms | 3.680ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 12.83µs | -2.8% |  | 9.16µs | 25.72µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 27.36µs | +2.0% |  | 19.49µs | 41.96µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 205.61µs | -12.3% |  | 131.49µs | 306.29µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 450.56µs | -7.8% |  | 293.92µs | 714.62µs | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 809.37µs | -19.9% |  | 527.96µs | 1.238ms | 17 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.291ms | -0.4% |  | 5.162ms | 10.929ms | 17 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 199.42µs | -1.7% |  | 139.67µs | 273.57µs | 17 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.797ms | -2.5% |  | 1.304ms | 2.358ms | 17 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 900.91µs | -1.4% |  | 640.97µs | 1.191ms | 17 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 241.84µs | +3.7% |  | 170.27µs | 320.51µs | 17 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.150ms | +4.9% |  | 1.481ms | 2.684ms | 17 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.079ms | +5.6% |  | 754.32µs | 1.366ms | 17 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 267.34µs | -14.3% |  | 180.11µs | 351.68µs | 17 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 20.777ms | +7.7% |  | 14.315ms | 27.431ms | 17 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 468.767ms | -37.9% |  | 383.751ms | 850.924ms | 17 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 188.08µs | +10.0% |  | 127.02µs | 241.50µs | 17 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.562ms | +13.3% |  | 1.036ms | 1.901ms | 17 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 800.31µs | +14.7% |  | 525.94µs | 976.37µs | 17 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 165.77µs | -6.4% |  | 100.49µs | 210.85µs | 17 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 776.75µs | -8.2% |  | 491.06µs | 988.93µs | 17 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 182.69µs | -5.2% |  | 114.06µs | 234.77µs | 17 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 816.48µs | -6.2% |  | 509.25µs | 1.022ms | 17 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.697ms | -7.0% |  | 1.950ms | 3.798ms | 17 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.767ms | +0.6% |  | 2.035ms | 3.808ms | 17 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.691ms | -1.0% |  | 1.871ms | 3.740ms | 17 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.690ms | -7.1% |  | 1.924ms | 3.817ms | 17 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.722ms | -7.0% |  | 1.171ms | 2.385ms | 17 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.526ms | -8.0% |  | 1.765ms | 3.512ms | 17 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.547ms | -4.3% |  | 1.686ms | 3.507ms | 17 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 194.95µs | +6.7% |  | 145.55µs | 305.20µs | 17 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 108.13µs | -1.4% |  | 79.61µs | 148.44µs | 17 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.334ms | -7.0% |  | 911.65µs | 1.825ms | 17 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.394ms | -6.1% |  | 943.48µs | 2.116ms | 17 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.476ms | -8.7% |  | 1.007ms | 2.180ms | 17 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 38.79µs | +5.2% |  | 28.60µs | 54.18µs | 17 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 40.49µs | +2.9% |  | 29.62µs | 54.71µs | 17 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 54.02µs | -1.8% |  | 41.25µs | 74.32µs | 17 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.124ms | -14.3% |  | 764.60µs | 1.600ms | 17 |

informational; points come from different runners of the same class, so read trends, not single deltas.
