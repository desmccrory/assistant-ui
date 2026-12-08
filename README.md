## aui-perf nightly record

_20 points · 2026-11-19T04:31:14.259Z to 2026-12-08T04:31:22.054Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 854.75µs | +0.0% |  | 449.05µs | 864.27µs | 20 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.199ms | -1.5% |  | 670.11µs | 1.217ms | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 56.09µs | -2.8% |  | 30.77µs | 58.22µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 644.16µs | -0.8% |  | 364.87µs | 666.48µs | 20 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 10.097ms | +0.1% |  | 5.673ms | 10.380ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 279.59µs | -1.7% |  | 150.77µs | 284.42µs | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.528ms | -0.6% |  | 1.402ms | 2.627ms | 20 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.937ms | -0.4% |  | 5.633ms | 10.360ms | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.64µs | +0.0% |  | 5.41µs | 10.11µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 85.72µs | -0.3% |  | 45.89µs | 86.00µs | 20 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 340.52µs | -0.9% |  | 169.27µs | 343.72µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 137.90µs | -1.8% |  | 50.14µs | 140.38µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 81.35µs | -1.7% |  | 25.08µs | 82.71µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 82.62µs | -0.4% |  | 26.85µs | 83.70µs | 20 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 313.94µs | -2.6% |  | 154.44µs | 322.25µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 74.78µs | +3.6% |  | 38.34µs | 77.43µs | 20 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 678.55µs | -4.8% |  | 413.60µs | 712.84µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.76µs | -1.1% |  | 5.34µs | 10.45µs | 20 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 82.62µs | -2.3% |  | 47.64µs | 84.54µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 753.13µs | -1.2% |  | 385.44µs | 762.23µs | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 6.013ms | +0.0% |  | 3.339ms | 6.049ms | 20 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.692ms | -1.3% |  | 13.525ms | 24.004ms | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 343.19µs | -1.5% |  | 198.52µs | 359.72µs | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.305ms | +0.4% |  | 1.949ms | 3.455ms | 20 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.152ms | -0.1% |  | 8.019ms | 13.626ms | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 277.95µs | -6.2% |  | 144.37µs | 296.34µs | 20 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.064ms | -2.7% |  | 1.045ms | 2.259ms | 20 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 68.91µs | +1.0% |  | 33.13µs | 70.66µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 696.59µs | -2.2% |  | 345.37µs | 721.09µs | 20 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.656ms | -2.1% |  | 1.860ms | 3.843ms | 20 |
| external-message-conversion › core: external message tool results › 100 matches | 81.25µs | +0.8% |  | 39.67µs | 81.73µs | 20 |
| external-message-conversion › core: external message tool results › 1000 matches | 816.78µs | +1.3% |  | 394.88µs | 822.04µs | 20 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.242ms | -0.5% |  | 2.072ms | 4.273ms | 20 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.97µs | +1.9% |  | 20.91µs | 42.96µs | 20 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 414.38µs | -0.1% |  | 200.48µs | 416.18µs | 20 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.192ms | -0.2% |  | 1.064ms | 2.208ms | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs | -4.8% |  | 0.16µs | 0.29µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.46µs | -3.1% |  | 0.26µs | 0.47µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.44µs | -0.8% |  | 1.43µs | 2.47µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.67µs | -2.3% |  | 0.38µs | 0.68µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.51µs | +0.3% |  | 1.68µs | 3.51µs | 20 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 31.53µs | -0.7% |  | 14.72µs | 31.97µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 143.57µs | -4.4% |  | 88.94µs | 150.94µs | 20 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 788.31µs | -10.0% |  | 431.86µs | 875.81µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.792ms | -5.2% |  | 1.357ms | 2.944ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.69µs | -0.0% |  | 97.64µs | 210.03µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.740ms | -3.3% |  | 1.811ms | 3.866ms | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 507.77µs | -0.9% |  | 244.73µs | 513.75µs | 20 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 719.51µs | -0.4% |  | 367.27µs | 723.77µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.205ms | -4.3% |  | 3.568ms | 8.157ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 930.25µs | -0.5% |  | 446.53µs | 959.53µs | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.266ms | -1.5% |  | 10.165ms | 24.642ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.765ms | +0.9% |  | 1.745ms | 3.956ms | 20 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.784ms | -0.3% |  | 1.347ms | 2.794ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.134ms | -0.3% |  | 1.458ms | 3.170ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.327ms | -1.9% |  | 1.639ms | 3.392ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.692ms | +2.8% |  | 10.788ms | 21.869ms | 20 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 23.139ms | +1.0% |  | 12.668ms | 23.139ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.519ms | -6.1% |  | 755.75µs | 1.617ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.227ms | -1.4% |  | 1.415ms | 3.274ms | 20 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.221ms | -1.2% |  | 5.356ms | 10.349ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.186ms | -0.1% |  | 1.159ms | 1.524ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 2.002ms | +0.4% |  | 1.152ms | 2.002ms | 20 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 5.349ms | +6.9% |  | 2.689ms | 5.349ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 329.00µs | -7.8% |  | 184.78µs | 356.74µs | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.760ms | -3.0% |  | 1.546ms | 2.851ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 294.915ms | -2.4% |  | 149.183ms | 312.966ms | 20 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.829ms | -3.1% |  | 7.645ms | 13.543ms | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.26µs | -0.5% |  | 1.18µs | 2.32µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.60µs | -6.5% |  | 5.40µs | 10.68µs | 20 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 39.00µs | -14.4% |  | 18.49µs | 48.04µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.43µs | +0.3% |  | 4.56µs | 7.35µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.76µs | -0.5% |  | 13.15µs | 24.21µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.70µs | +0.2% |  | 40.55µs | 72.66µs | 20 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 272.40µs | -4.3% |  | 183.03µs | 344.23µs | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.031ms | -3.9% |  | 3.218ms | 7.315ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 46.987ms | -2.9% |  | 22.883ms | 48.410ms | 20 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 471.649ms | -7.7% |  | 290.236ms | 511.118ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 718.94µs | +9.6% |  | 252.22µs | 718.94µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 949.87µs | -5.4% |  | 421.34µs | 1.004ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.456ms | -17.8% |  | 1.926ms | 5.423ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 654.11µs | -1.9% |  | 260.90µs | 666.54µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.671ms | -0.0% |  | 757.01µs | 1.674ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 15.431ms | -10.8% |  | 7.157ms | 17.306ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 677.16µs | +12.3% |  | 254.45µs | 677.16µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.301ms | +17.3% |  | 538.98µs | 1.301ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 9.728ms | -12.3% |  | 4.495ms | 11.092ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 335.75µs | -0.0% |  | 115.66µs | 335.87µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 613.34µs | +11.0% |  | 256.62µs | 613.34µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.666ms | +11.0% |  | 1.749ms | 3.680ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 24.09µs | -2.5% |  | 9.16µs | 25.72µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 40.64µs | -1.1% |  | 19.49µs | 41.96µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 259.18µs | -5.6% |  | 131.49µs | 306.29µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 758.37µs | +12.8% |  | 293.92µs | 758.37µs | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.095ms | -9.2% |  | 527.96µs | 1.238ms | 20 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.999ms | -23.7% |  | 5.162ms | 10.929ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 261.81µs | -2.7% |  | 139.67µs | 273.57µs | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.253ms | -0.9% |  | 1.304ms | 2.358ms | 20 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.146ms | +0.5% |  | 640.97µs | 1.191ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 312.06µs | -2.6% |  | 170.27µs | 320.51µs | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.600ms | -0.3% |  | 1.481ms | 2.684ms | 20 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.323ms | -0.9% |  | 754.32µs | 1.366ms | 20 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 349.34µs | -0.7% |  | 180.11µs | 351.68µs | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.374ms | -3.9% |  | 14.315ms | 27.431ms | 20 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 667.734ms | -2.3% |  | 383.751ms | 850.924ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 236.30µs | -2.2% |  | 127.02µs | 241.50µs | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.856ms | -1.1% |  | 1.036ms | 1.901ms | 20 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 948.12µs | -1.2% |  | 525.94µs | 976.37µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 210.70µs | -0.1% |  | 100.49µs | 210.85µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 973.50µs | -1.6% |  | 491.06µs | 988.93µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 231.62µs | -1.3% |  | 114.06µs | 234.77µs | 20 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.005ms | -1.7% |  | 509.25µs | 1.022ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.568ms | -3.2% |  | 1.950ms | 3.798ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.552ms | -2.2% |  | 2.035ms | 3.808ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.504ms | -3.6% |  | 1.871ms | 3.740ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.762ms | -0.8% |  | 1.924ms | 3.817ms | 20 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.188ms | -5.5% |  | 1.171ms | 2.385ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.352ms | -3.1% |  | 1.765ms | 3.512ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.351ms | -4.0% |  | 1.686ms | 3.507ms | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 258.27µs | +1.5% |  | 145.55µs | 305.20µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 150.31µs | +1.3% |  | 79.61µs | 150.31µs | 20 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.731ms | -1.1% |  | 911.65µs | 1.825ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.019ms | -2.1% |  | 943.48µs | 2.116ms | 20 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.186ms | +0.3% |  | 1.007ms | 2.186ms | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 54.82µs | +1.5% |  | 28.60µs | 54.82µs | 20 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 55.03µs | +0.6% |  | 29.62µs | 55.03µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 71.27µs | -4.1% |  | 41.25µs | 74.32µs | 20 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.554ms | -0.9% |  | 764.60µs | 1.600ms | 20 |

informational; points come from different runners of the same class, so read trends, not single deltas.
