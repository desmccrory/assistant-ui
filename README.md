## aui-perf nightly record

_26 points · 2026-11-19T04:31:14.259Z to 2026-12-14T04:35:54.333Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 535.77µs | -6.8% |  | 449.05µs | 864.27µs | 26 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 759.27µs | -8.7% |  | 670.11µs | 1.217ms | 26 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 31.66µs | -10.5% |  | 30.77µs | 58.22µs | 26 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 366.32µs | -5.7% |  | 364.87µs | 666.48µs | 26 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.728ms | -4.6% |  | 5.673ms | 10.380ms | 26 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 154.13µs | -7.3% |  | 150.77µs | 284.42µs | 26 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.413ms | -6.3% |  | 1.402ms | 2.627ms | 26 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.674ms | -4.8% |  | 5.633ms | 10.360ms | 26 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.29µs | -5.8% |  | 5.41µs | 10.11µs | 26 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 52.49µs | -6.5% |  | 45.89µs | 86.00µs | 26 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 207.14µs | -8.3% |  | 169.27µs | 343.72µs | 26 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 53.89µs | -23.1% |  | 50.14µs | 140.38µs | 26 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 29.65µs | -9.7% |  | 25.08µs | 82.71µs | 26 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 30.81µs | -5.6% |  | 26.85µs | 83.70µs | 26 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 188.35µs | -12.5% |  | 154.44µs | 322.25µs | 26 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 42.93µs | -11.2% |  | 38.34µs | 77.43µs | 26 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 464.08µs | -2.4% |  | 413.60µs | 712.84µs | 26 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.02µs | -8.3% |  | 5.34µs | 10.45µs | 26 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 52.61µs | -3.6% |  | 47.64µs | 84.54µs | 26 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 427.10µs | -4.9% |  | 385.44µs | 762.23µs | 26 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.624ms | -3.1% |  | 3.339ms | 6.049ms | 26 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.125ms | -4.6% |  | 13.525ms | 24.004ms | 26 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 202.64µs | -3.9% |  | 198.52µs | 359.72µs | 26 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.996ms | -2.2% |  | 1.949ms | 3.455ms | 26 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 7.695ms | -7.8% |  | 7.695ms | 13.626ms | 26 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 197.49µs | -12.1% |  | 144.37µs | 296.34µs | 26 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.261ms | -10.2% |  | 1.045ms | 2.259ms | 26 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 41.65µs | -6.2% |  | 33.13µs | 70.66µs | 26 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 414.07µs | -7.3% |  | 345.37µs | 721.09µs | 26 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.224ms | -6.8% |  | 1.860ms | 3.843ms | 26 |
| external-message-conversion › core: external message tool results › 100 matches | 53.05µs | -3.2% |  | 39.67µs | 81.73µs | 26 |
| external-message-conversion › core: external message tool results › 1000 matches | 520.22µs | -8.5% |  | 394.88µs | 822.04µs | 26 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.751ms | -9.4% |  | 2.072ms | 4.273ms | 26 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 26.81µs | -6.3% |  | 20.91µs | 42.96µs | 26 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 256.89µs | -7.2% |  | 200.48µs | 420.72µs | 26 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.381ms | -10.1% |  | 1.064ms | 2.218ms | 26 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.16µs | -6.6% |  | 0.16µs | 0.29µs | 26 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | -2.3% |  | 0.26µs | 0.47µs | 26 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | -0.3% |  | 1.43µs | 2.47µs | 26 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.37µs | -3.0% |  | 0.37µs | 0.68µs | 26 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.22µs | -4.1% |  | 1.68µs | 3.55µs | 26 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 19.93µs | -0.4% |  | 14.72µs | 32.09µs | 26 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 110.85µs | -4.3% |  | 88.94µs | 150.94µs | 26 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 593.37µs | -9.4% |  | 431.86µs | 875.81µs | 26 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.942ms | -1.6% |  | 1.357ms | 2.944ms | 26 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.46µs | -0.5% |  | 97.64µs | 210.03µs | 26 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.524ms | -2.5% |  | 1.811ms | 3.866ms | 26 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 333.64µs | -4.8% |  | 244.73µs | 513.75µs | 26 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 482.17µs | -7.4% |  | 367.27µs | 723.77µs | 26 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.797ms | +0.2% |  | 3.568ms | 8.157ms | 26 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 481.68µs | -0.9% |  | 446.53µs | 959.53µs | 26 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.160ms | -9.7% |  | 10.165ms | 24.642ms | 26 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.256ms | -6.9% |  | 1.745ms | 3.956ms | 26 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.739ms | -3.1% |  | 1.347ms | 2.794ms | 26 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.942ms | -3.1% |  | 1.458ms | 3.170ms | 26 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.200ms | -1.2% |  | 1.639ms | 3.392ms | 26 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.258ms | -2.9% |  | 10.788ms | 21.962ms | 26 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.687ms | -1.3% |  | 12.668ms | 23.139ms | 26 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.112ms | -2.3% |  | 755.75µs | 1.617ms | 26 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.858ms | -6.0% |  | 1.415ms | 3.274ms | 26 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.306ms | -7.7% |  | 5.356ms | 10.349ms | 26 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.403ms | +0.2% |  | 1.159ms | 1.524ms | 26 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.381ms | -5.2% |  | 1.152ms | 2.002ms | 26 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.852ms | +1.6% |  | 2.689ms | 5.349ms | 26 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 181.67µs | -17.0% |  | 181.67µs | 356.74µs | 26 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.515ms | -16.9% |  | 1.515ms | 2.851ms | 26 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 180.179ms | -5.3% |  | 149.183ms | 312.966ms | 26 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.706ms | -12.6% |  | 7.645ms | 13.543ms | 26 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.17µs | -16.6% |  | 1.17µs | 2.32µs | 26 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.35µs | -3.9% |  | 5.35µs | 10.68µs | 26 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 25.43µs | -3.2% |  | 18.49µs | 48.04µs | 26 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.69µs | -1.1% |  | 4.56µs | 7.35µs | 26 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.48µs | -11.8% |  | 13.15µs | 24.21µs | 26 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.72µs | -1.0% |  | 40.55µs | 72.66µs | 26 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 194.10µs | -5.8% |  | 183.03µs | 344.23µs | 26 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 3.979ms | -15.2% |  | 3.218ms | 7.315ms | 26 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 23.033ms | -20.3% |  | 22.883ms | 48.410ms | 26 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 285.637ms | -19.4% |  | 285.637ms | 511.118ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 389.28µs | +7.2% |  | 252.22µs | 718.94µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 638.48µs | -3.7% |  | 421.34µs | 1.004ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.697ms | -15.7% |  | 1.926ms | 5.423ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 340.04µs | -9.8% |  | 260.90µs | 666.54µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.097ms | -10.2% |  | 757.01µs | 1.674ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.843ms | -15.9% |  | 7.157ms | 17.306ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 332.52µs | -7.1% |  | 254.45µs | 677.16µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 918.51µs | -6.6% |  | 538.98µs | 1.301ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.124ms | -17.2% |  | 4.495ms | 11.092ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 144.90µs | -8.6% |  | 115.66µs | 335.87µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 356.55µs | -2.9% |  | 256.62µs | 613.34µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.360ms | -1.7% |  | 1.749ms | 3.680ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 10.72µs | -6.1% |  | 9.16µs | 25.72µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.14µs | -5.7% |  | 19.49µs | 41.96µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 196.29µs | -1.7% |  | 131.49µs | 306.29µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 396.41µs | -11.3% |  | 293.92µs | 758.37µs | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 829.15µs | -10.6% |  | 527.96µs | 1.238ms | 26 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.381ms | -12.6% |  | 5.162ms | 10.929ms | 26 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 151.27µs | -8.7% |  | 139.67µs | 273.57µs | 26 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.367ms | -8.5% |  | 1.304ms | 2.358ms | 26 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 703.96µs | -6.1% |  | 640.97µs | 1.191ms | 26 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 174.17µs | -5.7% |  | 170.27µs | 320.51µs | 26 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.501ms | -7.9% |  | 1.481ms | 2.684ms | 26 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 766.94µs | -6.5% |  | 754.32µs | 1.366ms | 26 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 240.98µs | -2.3% |  | 180.11µs | 351.68µs | 26 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.451ms | -11.4% |  | 14.315ms | 27.431ms | 26 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 620.230ms | -8.6% |  | 383.751ms | 850.924ms | 26 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 126.86µs | -4.6% |  | 126.38µs | 241.50µs | 26 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.052ms | -4.7% |  | 1.036ms | 1.901ms | 26 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 535.48µs | -4.1% |  | 525.94µs | 976.37µs | 26 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 141.16µs | -11.6% |  | 100.49µs | 210.85µs | 26 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 687.07µs | -9.5% |  | 491.06µs | 988.93µs | 26 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 152.83µs | -11.9% |  | 114.06µs | 234.77µs | 26 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 706.25µs | -11.1% |  | 509.25µs | 1.022ms | 26 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.192ms | -7.3% |  | 1.950ms | 3.798ms | 26 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.205ms | -8.3% |  | 2.035ms | 3.808ms | 26 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.118ms | -8.0% |  | 1.871ms | 3.740ms | 26 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.116ms | -3.4% |  | 1.924ms | 3.817ms | 26 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.398ms | -10.8% |  | 1.171ms | 2.385ms | 26 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.105ms | -6.3% |  | 1.765ms | 3.512ms | 26 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.063ms | -4.2% |  | 1.686ms | 3.507ms | 26 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 177.46µs | -22.9% |  | 145.55µs | 305.20µs | 26 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 94.92µs | -1.2% |  | 79.61µs | 150.40µs | 26 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.107ms | -4.8% |  | 911.65µs | 1.825ms | 26 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.197ms | -10.0% |  | 943.48µs | 2.116ms | 26 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.271ms | -8.6% |  | 1.007ms | 2.186ms | 26 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 29.90µs | -4.9% |  | 28.60µs | 54.82µs | 26 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 32.03µs | -6.3% |  | 29.62µs | 55.03µs | 26 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 43.10µs | -26.2% |  | 41.25µs | 74.32µs | 26 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.029ms | -1.9% |  | 764.60µs | 1.600ms | 26 |

informational; points come from different runners of the same class, so read trends, not single deltas.
