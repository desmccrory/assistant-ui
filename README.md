## aui-perf nightly record

_15 points · 2026-11-19T04:31:14.259Z to 2026-12-03T04:37:02.433Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 566.76µs | -15.8% |  | 449.05µs | 864.27µs | 15 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 822.79µs | -18.1% |  | 670.11µs | 1.217ms | 15 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 35.37µs | -23.3% |  | 30.77µs | 58.22µs | 15 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 385.11µs | -27.6% |  | 364.87µs | 666.48µs | 15 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.954ms | -27.7% |  | 5.673ms | 10.380ms | 15 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 160.76µs | -27.6% |  | 150.77µs | 284.42µs | 15 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.444ms | -30.0% |  | 1.402ms | 2.627ms | 15 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.816ms | -29.1% |  | 5.633ms | 10.360ms | 15 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.53µs | -20.0% |  | 5.41µs | 10.11µs | 15 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 55.06µs | -19.0% |  | 45.89µs | 86.00µs | 15 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 219.19µs | -17.6% |  | 169.27µs | 343.72µs | 15 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 55.24µs | -33.8% |  | 50.14µs | 140.38µs | 15 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 30.58µs | -31.3% |  | 25.08µs | 82.71µs | 15 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.10µs | -24.6% |  | 26.85µs | 83.70µs | 15 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 200.74µs | -24.6% |  | 154.44µs | 322.25µs | 15 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 47.97µs | -12.5% |  | 38.34µs | 77.43µs | 15 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 444.97µs | -19.1% |  | 413.60µs | 712.84µs | 15 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.27µs | -18.5% |  | 5.34µs | 10.45µs | 15 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 53.10µs | -15.6% |  | 47.64µs | 84.54µs | 15 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 434.89µs | -27.8% |  | 385.44µs | 762.23µs | 15 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.655ms | -28.6% |  | 3.339ms | 6.049ms | 15 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.437ms | -28.6% |  | 13.525ms | 24.004ms | 15 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 208.36µs | -28.9% |  | 198.52µs | 359.72µs | 15 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.022ms | -31.2% |  | 1.949ms | 3.455ms | 15 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.135ms | -31.3% |  | 8.019ms | 13.626ms | 15 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 208.72µs | -4.0% |  | 144.37µs | 296.34µs | 15 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.866ms | +27.5% |  | 1.045ms | 2.259ms | 15 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 42.74µs | -15.6% |  | 33.13µs | 69.92µs | 15 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 427.62µs | -16.0% |  | 345.37µs | 712.58µs | 15 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.322ms | -14.7% |  | 1.860ms | 3.843ms | 15 |
| external-message-conversion › core: external message tool results › 100 matches | 53.94µs | -8.4% |  | 39.67µs | 80.62µs | 15 |
| external-message-conversion › core: external message tool results › 1000 matches | 541.23µs | -9.7% |  | 394.88µs | 806.57µs | 15 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.887ms | -7.7% |  | 2.072ms | 4.273ms | 15 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.12µs | -10.7% |  | 20.91µs | 42.30µs | 15 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 265.42µs | -11.8% |  | 200.48µs | 416.18µs | 15 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.457ms | -8.3% |  | 1.064ms | 2.195ms | 15 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | -18.9% |  | 0.16µs | 0.29µs | 15 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | -17.0% |  | 0.26µs | 0.47µs | 15 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.57µs | -27.7% |  | 1.43µs | 2.47µs | 15 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | -22.9% |  | 0.38µs | 0.68µs | 15 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.35µs | -8.6% |  | 1.68µs | 3.51µs | 15 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.53µs | -14.5% |  | 14.72µs | 31.97µs | 15 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 116.15µs | -1.5% |  | 88.94µs | 150.94µs | 15 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 657.58µs | +6.3% |  | 431.86µs | 875.81µs | 15 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.977ms | -7.0% |  | 1.357ms | 2.944ms | 15 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.79µs | -26.2% |  | 97.64µs | 210.03µs | 15 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.596ms | -5.9% |  | 1.811ms | 3.866ms | 15 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 347.56µs | -11.5% |  | 244.73µs | 513.75µs | 15 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 502.10µs | +0.1% |  | 367.27µs | 722.40µs | 15 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.793ms | -5.2% |  | 3.568ms | 8.157ms | 15 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 484.29µs | -34.8% |  | 446.53µs | 959.53µs | 15 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.211ms | -9.4% |  | 10.165ms | 24.642ms | 15 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.364ms | -14.3% |  | 1.745ms | 3.956ms | 15 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.794ms | -7.3% |  | 1.347ms | 2.794ms | 15 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.995ms | -14.7% |  | 1.458ms | 3.145ms | 15 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.214ms | -10.8% |  | 1.639ms | 3.392ms | 15 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.701ms | -19.1% |  | 10.788ms | 21.099ms | 15 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.913ms | -18.8% |  | 12.668ms | 22.902ms | 15 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.162ms | +11.8% |  | 755.75µs | 1.617ms | 15 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.911ms | -12.0% |  | 1.415ms | 3.274ms | 15 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.700ms | -11.8% |  | 5.356ms | 10.349ms | 15 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.296ms | -3.7% |  | 1.159ms | 1.524ms | 15 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.413ms | -2.8% |  | 1.152ms | 1.993ms | 15 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.021ms | -7.8% |  | 2.689ms | 5.002ms | 15 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 211.37µs | -19.2% |  | 184.78µs | 356.74µs | 15 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.800ms | -17.8% |  | 1.546ms | 2.851ms | 15 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 185.701ms | -16.2% |  | 149.183ms | 312.966ms | 15 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.809ms | -19.3% |  | 7.645ms | 13.543ms | 15 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.33µs | -30.0% |  | 1.18µs | 2.32µs | 15 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.64µs | -42.6% |  | 5.40µs | 10.68µs | 15 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.10µs | -34.9% |  | 18.49µs | 48.04µs | 15 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | -35.9% |  | 4.56µs | 7.35µs | 15 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.51µs | -29.6% |  | 13.15µs | 24.21µs | 15 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.75µs | -37.0% |  | 40.55µs | 72.66µs | 15 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 192.60µs | -20.9% |  | 183.03µs | 344.23µs | 15 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.520ms | -6.1% |  | 3.218ms | 7.315ms | 15 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 27.859ms | -19.0% |  | 22.883ms | 48.410ms | 15 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 338.685ms | -15.6% |  | 290.236ms | 511.118ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 360.88µs | -27.5% |  | 252.22µs | 655.67µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 697.59µs | -7.8% |  | 421.34µs | 1.004ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.277ms | +1.8% |  | 1.926ms | 5.423ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 411.14µs | -14.6% |  | 260.90µs | 666.54µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.255ms | +5.2% |  | 757.01µs | 1.674ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.125ms | -33.9% |  | 7.157ms | 17.306ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 390.71µs | -18.6% |  | 254.45µs | 667.45µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 883.52µs | +4.5% |  | 538.98µs | 1.197ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.817ms | -34.3% |  | 4.495ms | 11.092ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 163.25µs | -39.7% |  | 115.66µs | 335.87µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 375.55µs | -18.4% |  | 256.62µs | 552.78µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.798ms | -2.5% |  | 1.749ms | 3.392ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 10.92µs | -22.2% |  | 9.16µs | 25.72µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.90µs | -16.9% |  | 19.49µs | 41.11µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 194.16µs | -4.3% |  | 131.49µs | 306.29µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 439.45µs | -2.9% |  | 293.92µs | 714.62µs | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 888.51µs | +5.5% |  | 527.96µs | 1.238ms | 15 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.098ms | -30.9% |  | 5.162ms | 10.929ms | 15 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 163.95µs | -19.5% |  | 139.67µs | 273.57µs | 15 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.490ms | -17.4% |  | 1.304ms | 2.358ms | 15 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 751.34µs | -17.7% |  | 640.97µs | 1.191ms | 15 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 181.94µs | -26.0% |  | 170.27µs | 320.51µs | 15 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.614ms | -25.0% |  | 1.481ms | 2.684ms | 15 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 817.52µs | -24.9% |  | 754.32µs | 1.366ms | 15 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 249.54µs | -6.9% |  | 180.11µs | 351.68µs | 15 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 17.830ms | -16.8% |  | 14.315ms | 27.431ms | 15 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 672.557ms | +40.0% |  | 383.751ms | 850.924ms | 15 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 131.51µs | -30.6% |  | 127.02µs | 241.50µs | 15 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.084ms | -31.5% |  | 1.036ms | 1.901ms | 15 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 546.48µs | -32.0% |  | 525.94µs | 976.37µs | 15 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 158.60µs | -3.4% |  | 100.49µs | 210.85µs | 15 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 760.66µs | +0.1% |  | 491.06µs | 988.93µs | 15 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 171.01µs | -5.0% |  | 114.06µs | 234.77µs | 15 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 775.97µs | -3.1% |  | 509.25µs | 1.022ms | 15 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.387ms | -11.2% |  | 1.950ms | 3.714ms | 15 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.422ms | -11.8% |  | 2.035ms | 3.717ms | 15 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.331ms | -11.4% |  | 1.871ms | 3.698ms | 15 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.179ms | -17.8% |  | 1.924ms | 3.793ms | 15 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.580ms | -7.3% |  | 1.171ms | 2.350ms | 15 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.245ms | -11.3% |  | 1.765ms | 3.512ms | 15 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.267ms | -10.3% |  | 1.686ms | 3.507ms | 15 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 223.45µs | +12.1% |  | 145.55µs | 305.20µs | 15 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.26µs | -12.3% |  | 79.61µs | 148.44µs | 15 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.184ms | -10.3% |  | 911.65µs | 1.825ms | 15 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.289ms | -12.0% |  | 943.48µs | 2.116ms | 15 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.347ms | -12.1% |  | 1.007ms | 2.180ms | 15 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 31.22µs | -21.4% |  | 28.60µs | 54.18µs | 15 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.92µs | -17.8% |  | 29.62µs | 54.71µs | 15 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 51.32µs | -7.8% |  | 41.25µs | 74.32µs | 15 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.032ms | -8.3% |  | 764.60µs | 1.600ms | 15 |

informational; points come from different runners of the same class, so read trends, not single deltas.
