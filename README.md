## aui-perf nightly record

_22 points · 2026-11-19T04:31:14.259Z to 2026-12-10T04:35:28.428Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 594.87µs | +4.3% |  | 449.05µs | 864.27µs | 22 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 851.80µs | +6.0% |  | 670.11µs | 1.217ms | 22 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 35.71µs | +2.1% |  | 30.77µs | 58.22µs | 22 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 387.47µs | +2.8% |  | 364.87µs | 666.48µs | 22 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 6.044ms | +3.0% |  | 5.673ms | 10.380ms | 22 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 165.53µs | +4.1% |  | 150.77µs | 284.42µs | 22 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.478ms | +1.4% |  | 1.402ms | 2.627ms | 22 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.988ms | +3.1% |  | 5.633ms | 10.360ms | 22 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.76µs | +5.1% |  | 5.41µs | 10.11µs | 22 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 57.29µs | +3.3% |  | 45.89µs | 86.00µs | 22 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 227.95µs | +3.9% |  | 169.27µs | 343.72µs | 22 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 60.38µs | +6.7% |  | 50.14µs | 140.38µs | 22 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 30.72µs | -1.9% |  | 25.08µs | 82.71µs | 22 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.62µs | +2.6% |  | 26.85µs | 83.70µs | 22 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 212.25µs | +7.0% |  | 154.44µs | 322.25µs | 22 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 48.13µs | +3.7% |  | 38.34µs | 77.43µs | 22 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 484.28µs | -3.4% |  | 413.60µs | 712.84µs | 22 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.53µs | +1.3% |  | 5.34µs | 10.45µs | 22 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 54.62µs | +7.5% |  | 47.64µs | 84.54µs | 22 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 452.02µs | +2.1% |  | 385.44µs | 762.23µs | 22 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.814ms | +3.8% |  | 3.339ms | 6.049ms | 22 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.909ms | +3.0% |  | 13.525ms | 24.004ms | 22 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 210.86µs | +1.4% |  | 198.52µs | 359.72µs | 22 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.055ms | +0.8% |  | 1.949ms | 3.455ms | 22 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.050ms | -0.9% |  | 8.019ms | 13.626ms | 22 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 231.13µs | +7.6% |  | 144.37µs | 296.34µs | 22 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.457ms | +3.9% |  | 1.045ms | 2.259ms | 22 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 44.50µs | +4.7% |  | 33.13µs | 70.66µs | 22 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 452.36µs | +4.9% |  | 345.37µs | 721.09µs | 22 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.434ms | +4.0% |  | 1.860ms | 3.843ms | 22 |
| external-message-conversion › core: external message tool results › 100 matches | 54.95µs | +2.4% |  | 39.67µs | 81.73µs | 22 |
| external-message-conversion › core: external message tool results › 1000 matches | 560.93µs | +3.7% |  | 394.88µs | 822.04µs | 22 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.044ms | +5.6% |  | 2.072ms | 4.273ms | 22 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.70µs | +1.2% |  | 20.91µs | 42.96µs | 22 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 278.58µs | +4.6% |  | 200.48µs | 416.18µs | 22 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.489ms | +2.5% |  | 1.064ms | 2.208ms | 22 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | +2.6% |  | 0.16µs | 0.29µs | 22 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | +1.9% |  | 0.26µs | 0.47µs | 22 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.60µs | +2.8% |  | 1.43µs | 2.47µs | 22 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.39µs | +1.3% |  | 0.38µs | 0.68µs | 22 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.37µs | -0.4% |  | 1.68µs | 3.51µs | 22 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.29µs | -0.3% |  | 14.72µs | 31.97µs | 22 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 116.62µs | +2.4% |  | 88.94µs | 150.94µs | 22 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 669.78µs | +4.1% |  | 431.86µs | 875.81µs | 22 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.979ms | -1.0% |  | 1.357ms | 2.944ms | 22 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.58µs | -0.3% |  | 97.64µs | 210.03µs | 22 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.603ms | +2.1% |  | 1.811ms | 3.866ms | 22 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 353.46µs | +2.4% |  | 244.73µs | 513.75µs | 22 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 506.61µs | -2.3% |  | 367.27µs | 723.77µs | 22 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.813ms | +0.4% |  | 3.568ms | 8.157ms | 22 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 481.77µs | -0.4% |  | 446.53µs | 959.53µs | 22 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.465ms | +6.1% |  | 10.165ms | 24.642ms | 22 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.419ms | +3.2% |  | 1.745ms | 3.956ms | 22 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.804ms | +0.1% |  | 1.347ms | 2.794ms | 22 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.011ms | +0.7% |  | 1.458ms | 3.170ms | 22 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.213ms | +0.2% |  | 1.639ms | 3.392ms | 22 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.608ms | +0.8% |  | 10.788ms | 21.869ms | 22 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.900ms | +1.3% |  | 12.668ms | 23.139ms | 22 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.137ms | -0.0% |  | 755.75µs | 1.617ms | 22 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.987ms | +3.5% |  | 1.415ms | 3.274ms | 22 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.710ms | +3.5% |  | 5.356ms | 10.349ms | 22 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.371ms | -5.7% |  | 1.159ms | 1.524ms | 22 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.490ms | +4.6% |  | 1.152ms | 2.002ms | 22 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.788ms | -4.0% |  | 2.689ms | 5.349ms | 22 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 220.91µs | +8.0% |  | 184.78µs | 356.74µs | 22 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.835ms | +9.7% |  | 1.546ms | 2.851ms | 22 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 191.461ms | +5.5% |  | 149.183ms | 312.966ms | 22 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.965ms | +12.8% |  | 7.645ms | 13.543ms | 22 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.37µs | +14.0% |  | 1.18µs | 2.32µs | 22 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 6.09µs | +12.3% |  | 5.40µs | 10.68µs | 22 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 28.76µs | +13.3% |  | 18.49µs | 48.04µs | 22 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.72µs | +0.2% |  | 4.56µs | 7.35µs | 22 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 16.08µs | +3.3% |  | 13.15µs | 24.21µs | 22 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.98µs | +0.2% |  | 40.55µs | 72.66µs | 22 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 201.17µs | +7.3% |  | 183.03µs | 344.23µs | 22 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.591ms | +6.1% |  | 3.218ms | 7.315ms | 22 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 28.994ms | +11.4% |  | 22.883ms | 48.410ms | 22 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 330.881ms | -2.9% |  | 290.236ms | 511.118ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 363.05µs | +4.5% |  | 252.22µs | 718.94µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 686.14µs | +11.6% |  | 421.34µs | 1.004ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.231ms | +8.5% |  | 1.926ms | 5.423ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 355.66µs | -0.1% |  | 260.90µs | 666.54µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.190ms | +0.3% |  | 757.01µs | 1.674ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.382ms | +7.5% |  | 7.157ms | 17.306ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 373.29µs | +5.1% |  | 254.45µs | 677.16µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 834.81µs | -5.3% |  | 538.98µs | 1.301ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.132ms | +14.4% |  | 4.495ms | 11.092ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 152.50µs | +0.6% |  | 115.66µs | 335.87µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 366.17µs | +2.6% |  | 256.62µs | 613.34µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.442ms | -0.5% |  | 1.749ms | 3.680ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.50µs | +4.6% |  | 9.16µs | 25.72µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.80µs | +0.2% |  | 19.49µs | 41.96µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 199.69µs | -0.8% |  | 131.49µs | 306.29µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 398.26µs | -7.2% |  | 293.92µs | 758.37µs | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 914.01µs | +4.4% |  | 527.96µs | 1.238ms | 22 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.026ms | +5.4% |  | 5.162ms | 10.929ms | 22 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 165.53µs | +2.8% |  | 139.67µs | 273.57µs | 22 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.504ms | +0.7% |  | 1.304ms | 2.358ms | 22 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 760.89µs | +1.5% |  | 640.97µs | 1.191ms | 22 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 186.66µs | +3.2% |  | 170.27µs | 320.51µs | 22 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.637ms | +4.4% |  | 1.481ms | 2.684ms | 22 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 831.21µs | +3.7% |  | 754.32µs | 1.366ms | 22 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 249.55µs | +1.9% |  | 180.11µs | 351.68µs | 22 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 17.484ms | +5.0% |  | 14.315ms | 27.431ms | 22 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 672.218ms | +2.8% |  | 383.751ms | 850.924ms | 22 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 133.18µs | +1.1% |  | 127.02µs | 241.50µs | 22 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.097ms | +1.9% |  | 1.036ms | 1.901ms | 22 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 557.33µs | +2.3% |  | 525.94µs | 976.37µs | 22 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 163.13µs | +4.2% |  | 100.49µs | 210.85µs | 22 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 772.25µs | +4.0% |  | 491.06µs | 988.93µs | 22 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 172.35µs | +3.1% |  | 114.06µs | 234.77µs | 22 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 766.88µs | -0.9% |  | 509.25µs | 1.022ms | 22 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.370ms | +6.1% |  | 1.950ms | 3.798ms | 22 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.426ms | +7.2% |  | 2.035ms | 3.808ms | 22 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.344ms | +6.7% |  | 1.871ms | 3.740ms | 22 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.198ms | +1.6% |  | 1.924ms | 3.817ms | 22 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.562ms | +6.7% |  | 1.171ms | 2.385ms | 22 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.137ms | -2.8% |  | 1.765ms | 3.512ms | 22 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.167ms | -2.9% |  | 1.686ms | 3.507ms | 22 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 234.16µs | +33.7% |  | 145.55µs | 305.20µs | 22 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.12µs | +0.3% |  | 79.61µs | 150.31µs | 22 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.111ms | -2.3% |  | 911.65µs | 1.825ms | 22 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.305ms | +7.9% |  | 943.48µs | 2.116ms | 22 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.381ms | +6.4% |  | 1.007ms | 2.186ms | 22 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 31.39µs | +4.0% |  | 28.60µs | 54.82µs | 22 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 34.18µs | +3.2% |  | 29.62µs | 55.03µs | 22 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 56.22µs | +19.9% |  | 41.25µs | 74.32µs | 22 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.078ms | +11.8% |  | 764.60µs | 1.600ms | 22 |

informational; points come from different runners of the same class, so read trends, not single deltas.
