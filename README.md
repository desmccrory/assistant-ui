## aui-perf nightly record

_27 points · 2026-11-19T04:31:14.259Z to 2026-12-15T04:34:07.129Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 541.35µs | -36.7% |  | 449.05µs | 864.27µs | 27 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 764.30µs | -36.2% |  | 670.11µs | 1.217ms | 27 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 33.19µs | -40.8% |  | 30.77µs | 58.22µs | 27 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 367.55µs | -42.9% |  | 364.87µs | 666.48µs | 27 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.646ms | -44.1% |  | 5.646ms | 10.380ms | 27 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 154.77µs | -44.6% |  | 150.77µs | 284.42µs | 27 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.425ms | -43.6% |  | 1.402ms | 2.627ms | 27 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.601ms | -43.6% |  | 5.601ms | 10.360ms | 27 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.22µs | -35.5% |  | 5.41µs | 10.11µs | 27 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 52.30µs | -39.0% |  | 45.89µs | 86.00µs | 27 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 205.98µs | -39.5% |  | 169.27µs | 343.72µs | 27 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 55.23µs | -59.9% |  | 50.14µs | 140.38µs | 27 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 31.02µs | -61.9% |  | 25.08µs | 82.71µs | 27 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.00µs | -62.5% |  | 26.85µs | 83.70µs | 27 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 194.13µs | -38.2% |  | 154.44µs | 322.25µs | 27 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 43.83µs | -41.4% |  | 38.34µs | 77.43µs | 27 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 465.43µs | -31.4% |  | 413.60µs | 712.84µs | 27 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.10µs | -37.6% |  | 5.34µs | 10.45µs | 27 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 52.83µs | -36.1% |  | 47.64µs | 84.54µs | 27 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 435.51µs | -42.2% |  | 385.44µs | 762.23µs | 27 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.663ms | -39.1% |  | 3.339ms | 6.049ms | 27 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.291ms | -39.7% |  | 13.525ms | 24.004ms | 27 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 203.51µs | -40.7% |  | 198.52µs | 359.72µs | 27 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.984ms | -40.0% |  | 1.949ms | 3.455ms | 27 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 7.935ms | -39.7% |  | 7.695ms | 13.626ms | 27 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 204.77µs | -26.3% |  | 144.37µs | 296.34µs | 27 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.257ms | -39.1% |  | 1.045ms | 2.259ms | 27 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 41.60µs | -39.6% |  | 33.13µs | 70.66µs | 27 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 413.95µs | -40.6% |  | 345.37µs | 721.09µs | 27 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.230ms | -39.0% |  | 1.860ms | 3.843ms | 27 |
| external-message-conversion › core: external message tool results › 100 matches | 52.94µs | -34.8% |  | 39.67µs | 81.73µs | 27 |
| external-message-conversion › core: external message tool results › 1000 matches | 523.99µs | -35.8% |  | 394.88µs | 822.04µs | 27 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.790ms | -34.2% |  | 2.072ms | 4.273ms | 27 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.17µs | -35.3% |  | 20.91µs | 42.96µs | 27 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 255.57µs | -38.3% |  | 200.48µs | 420.72µs | 27 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.380ms | -37.0% |  | 1.064ms | 2.218ms | 27 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | -39.0% |  | 0.16µs | 0.29µs | 27 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | -34.5% |  | 0.26µs | 0.47µs | 27 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | -35.1% |  | 1.43µs | 2.47µs | 27 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | -43.5% |  | 0.37µs | 0.68µs | 27 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.18µs | -38.0% |  | 1.68µs | 3.55µs | 27 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 19.51µs | -38.1% |  | 14.72µs | 32.09µs | 27 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 113.03µs | -21.3% |  | 88.94µs | 150.94µs | 27 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 600.46µs | -23.8% |  | 431.86µs | 875.81µs | 27 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.940ms | -30.5% |  | 1.357ms | 2.944ms | 27 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.61µs | -42.6% |  | 97.64µs | 210.03µs | 27 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.528ms | -32.4% |  | 1.811ms | 3.866ms | 27 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 336.72µs | -33.7% |  | 244.73µs | 513.75µs | 27 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 481.77µs | -33.0% |  | 367.27µs | 723.77µs | 27 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.791ms | -19.6% |  | 3.568ms | 8.157ms | 27 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 481.92µs | -48.2% |  | 446.53µs | 959.53µs | 27 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.156ms | -41.7% |  | 10.165ms | 24.642ms | 27 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.250ms | -40.2% |  | 1.745ms | 3.956ms | 27 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.731ms | -37.8% |  | 1.347ms | 2.794ms | 27 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.940ms | -38.1% |  | 1.458ms | 3.170ms | 27 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.169ms | -34.8% |  | 1.639ms | 3.392ms | 27 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.343ms | -38.5% |  | 10.788ms | 21.962ms | 27 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.537ms | -37.2% |  | 12.668ms | 23.139ms | 27 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.095ms | -27.9% |  | 755.75µs | 1.617ms | 27 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.830ms | -43.3% |  | 1.415ms | 3.274ms | 27 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.251ms | -38.8% |  | 5.356ms | 10.349ms | 27 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.453ms | +22.5% |  | 1.159ms | 1.524ms | 27 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.386ms | -30.8% |  | 1.152ms | 2.002ms | 27 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.791ms | -29.1% |  | 2.689ms | 5.349ms | 27 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 187.15µs | -43.1% |  | 181.67µs | 356.74µs | 27 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.530ms | -44.6% |  | 1.515ms | 2.851ms | 27 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 181.100ms | -38.6% |  | 149.183ms | 312.966ms | 27 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.693ms | -40.0% |  | 7.645ms | 13.543ms | 27 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.19µs | -47.6% |  | 1.17µs | 2.32µs | 27 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.65µs | -41.1% |  | 5.35µs | 10.68µs | 27 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.25µs | -32.7% |  | 18.49µs | 48.04µs | 27 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.70µs | -27.0% |  | 4.56µs | 7.35µs | 27 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.57µs | -25.0% |  | 13.15µs | 24.21µs | 27 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.88µs | -26.8% |  | 40.55µs | 72.66µs | 27 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 190.01µs | -30.2% |  | 183.03µs | 344.23µs | 27 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.013ms | -42.9% |  | 3.218ms | 7.315ms | 27 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 23.196ms | -50.6% |  | 22.883ms | 48.410ms | 27 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 302.067ms | -36.0% |  | 285.637ms | 511.118ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 379.25µs | -47.2% |  | 252.22µs | 718.94µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 600.07µs | -36.8% |  | 421.34µs | 1.004ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.022ms | -32.2% |  | 1.926ms | 5.423ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 340.77µs | -47.9% |  | 260.90µs | 666.54µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.169ms | -30.0% |  | 757.01µs | 1.674ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.792ms | -49.5% |  | 7.157ms | 17.306ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 335.59µs | -50.4% |  | 254.45µs | 677.16µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 839.88µs | -35.4% |  | 538.98µs | 1.301ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.298ms | -45.5% |  | 4.495ms | 11.092ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 141.26µs | -57.9% |  | 115.66µs | 335.87µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 369.47µs | -39.8% |  | 256.62µs | 613.34µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.583ms | -29.5% |  | 1.749ms | 3.680ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 10.80µs | -55.2% |  | 9.16µs | 25.72µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.06µs | -45.7% |  | 19.49µs | 41.96µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 184.63µs | -28.8% |  | 131.49µs | 306.29µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 371.28µs | -51.0% |  | 293.92µs | 758.37µs | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 889.57µs | -18.8% |  | 527.96µs | 1.238ms | 27 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.473ms | -31.6% |  | 5.162ms | 10.929ms | 27 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 154.94µs | -40.8% |  | 139.67µs | 273.57µs | 27 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.405ms | -37.6% |  | 1.304ms | 2.358ms | 27 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 708.02µs | -38.2% |  | 640.97µs | 1.191ms | 27 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 172.17µs | -44.8% |  | 170.27µs | 320.51µs | 27 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.520ms | -41.5% |  | 1.481ms | 2.684ms | 27 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 771.54µs | -41.7% |  | 754.32µs | 1.366ms | 27 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 240.64µs | -31.1% |  | 180.11µs | 351.68µs | 27 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.530ms | -37.3% |  | 14.315ms | 27.431ms | 27 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 628.316ms | -5.9% |  | 383.751ms | 850.924ms | 27 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 126.20µs | -46.6% |  | 126.20µs | 241.50µs | 27 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.061ms | -42.9% |  | 1.036ms | 1.901ms | 27 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 530.68µs | -44.0% |  | 525.94µs | 976.37µs | 27 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 143.05µs | -32.1% |  | 100.49µs | 210.85µs | 27 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 691.27µs | -29.0% |  | 491.06µs | 988.93µs | 27 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 152.92µs | -34.0% |  | 114.06µs | 234.77µs | 27 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 709.24µs | -29.5% |  | 509.25µs | 1.022ms | 27 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.228ms | -37.5% |  | 1.950ms | 3.798ms | 27 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.251ms | -36.6% |  | 2.035ms | 3.808ms | 27 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.179ms | -37.8% |  | 1.871ms | 3.740ms | 27 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.135ms | -43.3% |  | 1.924ms | 3.817ms | 27 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.406ms | -35.8% |  | 1.171ms | 2.385ms | 27 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.202ms | -34.3% |  | 1.765ms | 3.512ms | 27 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.224ms | -33.6% |  | 1.686ms | 3.507ms | 27 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 213.61µs | -17.3% |  | 145.55µs | 305.20µs | 27 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 94.79µs | -36.9% |  | 79.61µs | 150.40µs | 27 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.106ms | -36.1% |  | 911.65µs | 1.825ms | 27 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.225ms | -39.3% |  | 943.48µs | 2.116ms | 27 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.309ms | -40.1% |  | 1.007ms | 2.186ms | 27 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 29.55µs | -46.1% |  | 28.60µs | 54.82µs | 27 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 31.70µs | -42.4% |  | 29.62µs | 55.03µs | 27 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 43.71µs | -38.7% |  | 41.25µs | 74.32µs | 27 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.037ms | -33.3% |  | 764.60µs | 1.600ms | 27 |

informational; points come from different runners of the same class, so read trends, not single deltas.
