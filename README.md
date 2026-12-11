## aui-perf nightly record

_23 points · 2026-11-19T04:31:14.259Z to 2026-12-11T04:34:19.205Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 545.10µs | -36.6% |  | 449.05µs | 864.27µs | 23 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 775.97µs | -35.7% |  | 670.11µs | 1.217ms | 23 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 34.98µs | -38.4% |  | 30.77µs | 58.22µs | 23 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 383.58µs | -40.6% |  | 364.87µs | 666.48µs | 23 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.864ms | -41.6% |  | 5.673ms | 10.380ms | 23 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 162.85µs | -42.1% |  | 150.77µs | 284.42µs | 23 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.442ms | -42.7% |  | 1.402ms | 2.627ms | 23 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.785ms | -42.0% |  | 5.633ms | 10.360ms | 23 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.31µs | -34.1% |  | 5.41µs | 10.11µs | 23 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 53.14µs | -38.1% |  | 45.89µs | 86.00µs | 23 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 210.24µs | -38.3% |  | 169.27µs | 343.72µs | 23 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 54.95µs | -60.1% |  | 50.14µs | 140.38µs | 23 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 28.83µs | -64.5% |  | 25.08µs | 82.71µs | 23 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.40µs | -61.5% |  | 26.85µs | 83.70µs | 23 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 196.62µs | -36.6% |  | 154.44µs | 322.25µs | 23 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 46.79µs | -37.0% |  | 38.34µs | 77.43µs | 23 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 449.78µs | -34.0% |  | 413.60µs | 712.84µs | 23 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.38µs | -36.3% |  | 5.34µs | 10.45µs | 23 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 52.12µs | -36.4% |  | 47.64µs | 84.54µs | 23 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 439.90µs | -41.2% |  | 385.44µs | 762.23µs | 23 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.698ms | -38.2% |  | 3.339ms | 6.049ms | 23 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.473ms | -38.6% |  | 13.525ms | 24.004ms | 23 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 203.34µs | -41.3% |  | 198.52µs | 359.72µs | 23 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.977ms | -39.5% |  | 1.949ms | 3.455ms | 23 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 7.824ms | -40.4% |  | 7.824ms | 13.626ms | 23 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 214.89µs | -24.5% |  | 144.37µs | 296.34µs | 23 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.710ms | -22.2% |  | 1.045ms | 2.259ms | 23 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 42.41µs | -40.0% |  | 33.13µs | 70.66µs | 23 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 421.60µs | -41.5% |  | 345.37µs | 721.09µs | 23 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.287ms | -39.5% |  | 1.860ms | 3.843ms | 23 |
| external-message-conversion › core: external message tool results › 100 matches | 53.56µs | -34.5% |  | 39.67µs | 81.73µs | 23 |
| external-message-conversion › core: external message tool results › 1000 matches | 536.41µs | -34.7% |  | 394.88µs | 822.04µs | 23 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.879ms | -32.4% |  | 2.072ms | 4.273ms | 23 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.79µs | -35.3% |  | 20.91µs | 42.96µs | 23 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 261.38µs | -37.2% |  | 200.48µs | 416.18µs | 23 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.402ms | -36.5% |  | 1.064ms | 2.208ms | 23 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | -38.7% |  | 0.16µs | 0.29µs | 23 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | -33.8% |  | 0.26µs | 0.47µs | 23 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | -35.5% |  | 1.43µs | 2.47µs | 23 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.39µs | -41.9% |  | 0.38µs | 0.68µs | 23 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.32µs | -32.7% |  | 1.68µs | 3.51µs | 23 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.29µs | -35.7% |  | 14.72µs | 31.97µs | 23 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 115.64µs | -18.3% |  | 88.94µs | 150.94µs | 23 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 637.21µs | -22.3% |  | 431.86µs | 875.81µs | 23 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.997ms | -29.2% |  | 1.357ms | 2.944ms | 23 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.99µs | -42.4% |  | 97.64µs | 210.03µs | 23 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.549ms | -30.0% |  | 1.811ms | 3.866ms | 23 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 343.53µs | -32.6% |  | 244.73µs | 513.75µs | 23 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 520.07µs | -28.1% |  | 367.27µs | 723.77µs | 23 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.770ms | -23.1% |  | 3.568ms | 8.157ms | 23 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 486.12µs | -47.8% |  | 446.53µs | 959.53µs | 23 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.573ms | -40.0% |  | 10.165ms | 24.642ms | 23 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.343ms | -34.7% |  | 1.745ms | 3.956ms | 23 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.783ms | -35.3% |  | 1.347ms | 2.794ms | 23 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.969ms | -37.9% |  | 1.458ms | 3.170ms | 23 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.218ms | -33.7% |  | 1.639ms | 3.392ms | 23 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.381ms | -38.8% |  | 10.788ms | 21.869ms | 23 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.659ms | -36.5% |  | 12.668ms | 23.139ms | 23 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.104ms | -28.1% |  | 755.75µs | 1.617ms | 23 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.884ms | -41.3% |  | 1.415ms | 3.274ms | 23 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.345ms | -37.7% |  | 5.356ms | 10.349ms | 23 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.458ms | +23.4% |  | 1.159ms | 1.524ms | 23 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.393ms | -22.2% |  | 1.152ms | 2.002ms | 23 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.800ms | -19.5% |  | 2.689ms | 5.349ms | 23 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 201.54µs | -39.2% |  | 184.78µs | 356.74µs | 23 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.676ms | -37.4% |  | 1.546ms | 2.851ms | 23 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 183.079ms | -39.2% |  | 149.183ms | 312.966ms | 23 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.253ms | -34.8% |  | 7.645ms | 13.543ms | 23 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.24µs | -45.1% |  | 1.18µs | 2.32µs | 23 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.42µs | -43.3% |  | 5.40µs | 10.68µs | 23 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.05µs | -40.4% |  | 18.49µs | 48.04µs | 23 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | -26.6% |  | 4.56µs | 7.35µs | 23 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.24µs | -25.7% |  | 13.15µs | 24.21µs | 23 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.91µs | -26.9% |  | 40.55µs | 72.66µs | 23 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 185.75µs | -32.0% |  | 183.03µs | 344.23µs | 23 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.250ms | -41.1% |  | 3.218ms | 7.315ms | 23 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 25.804ms | -45.3% |  | 22.883ms | 48.410ms | 23 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 302.555ms | -38.5% |  | 290.236ms | 511.118ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 345.73µs | -49.8% |  | 252.22µs | 718.94µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 667.89µs | -32.6% |  | 421.34µs | 1.004ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.072ms | -33.9% |  | 1.926ms | 5.423ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 404.62µs | -36.5% |  | 260.90µs | 666.54µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.114ms | -25.3% |  | 757.01µs | 1.674ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.070ms | -50.2% |  | 7.157ms | 17.306ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 341.39µs | -39.3% |  | 254.45µs | 677.16µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 822.41µs | -27.5% |  | 538.98µs | 1.301ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.530ms | -32.8% |  | 4.495ms | 11.092ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 162.25µs | -48.1% |  | 115.66µs | 335.87µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 354.48µs | -34.3% |  | 256.62µs | 613.34µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.253ms | -38.8% |  | 1.749ms | 3.680ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 10.91µs | -52.8% |  | 9.16µs | 25.72µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.39µs | -46.6% |  | 19.49µs | 41.96µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 189.97µs | -31.9% |  | 131.49µs | 306.29µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 384.45µs | -45.8% |  | 293.92µs | 758.37µs | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 807.04µs | -29.7% |  | 527.96µs | 1.238ms | 23 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.641ms | -22.2% |  | 5.162ms | 10.929ms | 23 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 157.35µs | -40.1% |  | 139.67µs | 273.57µs | 23 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.428ms | -36.3% |  | 1.304ms | 2.358ms | 23 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 723.28µs | -36.1% |  | 640.97µs | 1.191ms | 23 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 174.28µs | -44.2% |  | 170.27µs | 320.51µs | 23 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.548ms | -39.6% |  | 1.481ms | 2.684ms | 23 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 778.85µs | -40.4% |  | 754.32µs | 1.366ms | 23 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 244.77µs | -29.8% |  | 180.11µs | 351.68µs | 23 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.655ms | -37.1% |  | 14.315ms | 27.431ms | 23 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 654.549ms | -2.1% |  | 383.751ms | 850.924ms | 23 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 130.17µs | -45.4% |  | 127.02µs | 241.50µs | 23 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.060ms | -43.2% |  | 1.036ms | 1.901ms | 23 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 540.01µs | -43.8% |  | 525.94µs | 976.37µs | 23 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 147.85µs | -29.6% |  | 100.49µs | 210.85µs | 23 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 703.49µs | -27.9% |  | 491.06µs | 988.93µs | 23 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 155.09µs | -32.8% |  | 114.06µs | 234.77µs | 23 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 746.14µs | -26.0% |  | 509.25µs | 1.022ms | 23 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.235ms | -41.1% |  | 1.950ms | 3.798ms | 23 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.274ms | -40.3% |  | 2.035ms | 3.808ms | 23 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.200ms | -41.2% |  | 1.871ms | 3.740ms | 23 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.154ms | -43.6% |  | 1.924ms | 3.817ms | 23 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.442ms | -39.5% |  | 1.171ms | 2.385ms | 23 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.144ms | -35.8% |  | 1.765ms | 3.512ms | 23 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.127ms | -37.8% |  | 1.686ms | 3.507ms | 23 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 209.33µs | -17.7% |  | 145.55µs | 305.20µs | 23 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.74µs | -33.8% |  | 79.61µs | 150.31µs | 23 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.148ms | -33.3% |  | 911.65µs | 1.825ms | 23 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.228ms | -37.5% |  | 943.48µs | 2.116ms | 23 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.292ms | -37.9% |  | 1.007ms | 2.186ms | 23 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 29.67µs | -45.2% |  | 28.60µs | 54.82µs | 23 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 32.54µs | -39.8% |  | 29.62µs | 55.03µs | 23 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 47.96µs | -33.1% |  | 41.25µs | 74.32µs | 23 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.034ms | -32.5% |  | 764.60µs | 1.600ms | 23 |

informational; points come from different runners of the same class, so read trends, not single deltas.
