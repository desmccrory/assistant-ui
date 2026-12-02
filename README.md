## aui-perf nightly record

_14 points · 2026-11-19T04:31:14.259Z to 2026-12-02T04:37:42.235Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 570.59µs | +5.3% |  | 449.05µs | 864.27µs | 14 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 803.90µs | +4.7% |  | 670.11µs | 1.217ms | 14 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.98µs | -3.2% |  | 30.77µs | 58.22µs | 14 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 376.73µs | +1.0% |  | 364.87µs | 666.48µs | 14 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.865ms | +0.6% |  | 5.673ms | 10.380ms | 14 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 159.00µs | +2.4% |  | 150.77µs | 284.42µs | 14 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.458ms | +2.1% |  | 1.402ms | 2.627ms | 14 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.808ms | +1.4% |  | 5.633ms | 10.360ms | 14 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.43µs | +3.8% |  | 5.41µs | 10.11µs | 14 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 55.45µs | +6.1% |  | 45.89µs | 86.00µs | 14 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 219.45µs | +5.4% |  | 169.27µs | 343.72µs | 14 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 56.60µs | +1.3% |  | 50.14µs | 140.38µs | 14 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 31.31µs | +4.7% |  | 25.08µs | 82.71µs | 14 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.79µs | +1.4% |  | 26.85µs | 83.70µs | 14 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 198.29µs | -4.2% |  | 154.44µs | 322.25µs | 14 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 46.40µs | +4.4% |  | 38.34µs | 77.43µs | 14 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 501.53µs | +4.4% |  | 413.60µs | 712.84µs | 14 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.45µs | +6.0% |  | 5.34µs | 10.45µs | 14 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 50.81µs | -1.3% |  | 47.64µs | 84.54µs | 14 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 442.73µs | +2.8% |  | 385.44µs | 762.23µs | 14 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.676ms | +1.1% |  | 3.339ms | 6.049ms | 14 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.471ms | +2.1% |  | 13.525ms | 24.004ms | 14 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 207.97µs | +2.1% |  | 198.52µs | 359.72µs | 14 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.039ms | +3.8% |  | 1.949ms | 3.455ms | 14 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.119ms | +1.1% |  | 8.019ms | 13.626ms | 14 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 214.83µs | +3.1% |  | 144.37µs | 296.34µs | 14 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.403ms | +10.0% |  | 1.045ms | 2.259ms | 14 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 42.50µs | +2.1% |  | 33.13µs | 69.92µs | 14 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 431.33µs | +3.8% |  | 345.37µs | 712.58µs | 14 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.340ms | +4.7% |  | 1.860ms | 3.843ms | 14 |
| external-message-conversion › core: external message tool results › 100 matches | 53.65µs | +2.1% |  | 39.67µs | 80.62µs | 14 |
| external-message-conversion › core: external message tool results › 1000 matches | 540.76µs | +2.6% |  | 394.88µs | 806.57µs | 14 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.883ms | +4.0% |  | 2.072ms | 4.273ms | 14 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.35µs | +4.5% |  | 20.91µs | 42.30µs | 14 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 266.37µs | +5.2% |  | 200.48µs | 416.18µs | 14 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.453ms | +6.2% |  | 1.064ms | 2.195ms | 14 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | +2.3% |  | 0.16µs | 0.29µs | 14 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | -0.0% |  | 0.26µs | 0.47µs | 14 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.56µs | -1.2% |  | 1.43µs | 2.47µs | 14 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | +0.5% |  | 0.38µs | 0.68µs | 14 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.38µs | +6.7% |  | 1.68µs | 3.51µs | 14 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.35µs | +1.6% |  | 14.72µs | 31.97µs | 14 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 113.86µs | +1.3% |  | 88.94µs | 150.94µs | 14 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 643.12µs | +0.4% |  | 431.86µs | 875.81µs | 14 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.999ms | +1.8% |  | 1.357ms | 2.944ms | 14 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.97µs | +0.3% |  | 97.64µs | 210.03µs | 14 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.549ms | +1.0% |  | 1.811ms | 3.866ms | 14 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 345.13µs | +1.0% |  | 244.73µs | 513.75µs | 14 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 518.32µs | +2.3% |  | 367.27µs | 722.40µs | 14 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.791ms | -0.5% |  | 3.568ms | 8.157ms | 14 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 483.57µs | +0.2% |  | 446.53µs | 959.53µs | 14 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.573ms | -0.6% |  | 10.165ms | 24.642ms | 14 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.343ms | +1.5% |  | 1.745ms | 3.956ms | 14 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.802ms | +1.4% |  | 1.347ms | 2.794ms | 14 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.997ms | +1.3% |  | 1.458ms | 3.145ms | 14 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.209ms | +1.0% |  | 1.639ms | 3.392ms | 14 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.496ms | +0.5% |  | 10.788ms | 21.099ms | 14 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.713ms | +0.3% |  | 12.668ms | 22.902ms | 14 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.138ms | +2.8% |  | 755.75µs | 1.617ms | 14 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.921ms | +3.9% |  | 1.415ms | 3.274ms | 14 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.483ms | +2.7% |  | 5.356ms | 10.349ms | 14 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.454ms | -4.6% |  | 1.159ms | 1.524ms | 14 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.425ms | +2.1% |  | 1.152ms | 1.993ms | 14 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.946ms | +23.1% |  | 2.689ms | 5.002ms | 14 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 204.59µs | +3.8% |  | 184.78µs | 356.74µs | 14 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.673ms | +3.5% |  | 1.546ms | 2.851ms | 14 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 181.517ms | -0.2% |  | 149.183ms | 312.966ms | 14 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.951ms | +1.1% |  | 7.645ms | 13.543ms | 14 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.20µs | +1.6% |  | 1.18µs | 2.32µs | 14 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.43µs | +0.3% |  | 5.40µs | 10.68µs | 14 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 25.37µs | +0.3% |  | 18.49µs | 48.04µs | 14 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | +0.2% |  | 4.56µs | 7.35µs | 14 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.56µs | +1.4% |  | 13.15µs | 24.21µs | 14 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.87µs | +0.1% |  | 40.55µs | 72.66µs | 14 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 187.48µs | +2.4% |  | 183.03µs | 344.23µs | 14 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.327ms | +9.8% |  | 3.218ms | 7.315ms | 14 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 26.036ms | +13.8% |  | 22.883ms | 48.410ms | 14 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 340.721ms | +12.3% |  | 290.236ms | 511.118ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 347.42µs | +5.5% |  | 252.22µs | 655.67µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 614.89µs | -3.3% |  | 421.34µs | 1.004ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.979ms | +7.9% |  | 1.926ms | 5.423ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 355.96µs | +5.8% |  | 260.90µs | 666.54µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.186ms | +1.0% |  | 757.01µs | 1.674ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.730ms | +8.7% |  | 7.157ms | 17.306ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 355.18µs | +14.1% |  | 254.45µs | 667.45µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 881.52µs | +1.9% |  | 538.98µs | 1.197ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.360ms | +2.3% |  | 4.495ms | 11.092ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 151.66µs | +4.6% |  | 115.66µs | 335.87µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 356.94µs | -0.7% |  | 256.62µs | 552.78µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.455ms | -6.0% |  | 1.749ms | 3.392ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.00µs | +0.7% |  | 9.16µs | 25.72µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.75µs | +3.1% |  | 19.49µs | 41.11µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 201.28µs | +9.5% |  | 131.49µs | 306.29µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 429.07µs | -0.8% |  | 293.92µs | 714.62µs | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 875.08µs | +0.4% |  | 527.96µs | 1.238ms | 14 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.717ms | +10.8% |  | 5.162ms | 10.929ms | 14 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 161.05µs | +3.2% |  | 139.67µs | 273.57µs | 14 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.493ms | +3.1% |  | 1.304ms | 2.358ms | 14 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 749.55µs | +3.4% |  | 640.97µs | 1.191ms | 14 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 180.85µs | +3.2% |  | 170.27µs | 320.51µs | 14 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.568ms | +3.0% |  | 1.481ms | 2.684ms | 14 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 801.69µs | +2.2% |  | 754.32µs | 1.366ms | 14 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 244.95µs | -0.2% |  | 180.11µs | 351.68µs | 14 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.648ms | +1.1% |  | 14.315ms | 27.431ms | 14 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 654.146ms | +6.2% |  | 383.751ms | 850.924ms | 14 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 131.75µs | +3.6% |  | 127.02µs | 241.50µs | 14 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.076ms | +2.2% |  | 1.036ms | 1.901ms | 14 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 544.85µs | +2.0% |  | 525.94µs | 976.37µs | 14 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 156.54µs | +7.6% |  | 100.49µs | 210.85µs | 14 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 742.84µs | +3.4% |  | 491.06µs | 988.93µs | 14 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 167.18µs | +6.8% |  | 114.06µs | 234.77µs | 14 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 774.16µs | +8.1% |  | 509.25µs | 1.022ms | 14 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.233ms | -1.0% |  | 1.950ms | 3.714ms | 14 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.263ms | -1.1% |  | 2.035ms | 3.717ms | 14 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.196ms | -1.1% |  | 1.871ms | 3.698ms | 14 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.163ms | +0.6% |  | 1.924ms | 3.793ms | 14 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.463ms | +2.0% |  | 1.171ms | 2.350ms | 14 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.200ms | +1.8% |  | 1.765ms | 3.512ms | 14 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.231ms | +2.4% |  | 1.686ms | 3.507ms | 14 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 175.14µs | +5.1% |  | 145.55µs | 305.20µs | 14 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 94.80µs | -0.9% |  | 79.61µs | 148.44µs | 14 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.137ms | +2.7% |  | 911.65µs | 1.825ms | 14 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.209ms | +2.0% |  | 943.48µs | 2.116ms | 14 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.298ms | +0.4% |  | 1.007ms | 2.180ms | 14 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.18µs | +1.6% |  | 28.60µs | 54.18µs | 14 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.11µs | +4.9% |  | 29.62µs | 54.71µs | 14 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 46.91µs | +3.8% |  | 41.25µs | 74.32µs | 14 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 964.25µs | -2.6% |  | 764.60µs | 1.600ms | 14 |

informational; points come from different runners of the same class, so read trends, not single deltas.
