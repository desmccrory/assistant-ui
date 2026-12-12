## aui-perf nightly record

_24 points · 2026-11-19T04:31:14.259Z to 2026-12-12T04:32:50.634Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 545.20µs | -19.7% |  | 449.05µs | 864.27µs | 24 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 774.41µs | -23.0% |  | 670.11µs | 1.217ms | 24 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 33.38µs | -26.0% |  | 30.77µs | 58.22µs | 24 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 366.89µs | -29.9% |  | 364.87µs | 666.48µs | 24 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.734ms | -29.2% |  | 5.673ms | 10.380ms | 24 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 156.87µs | -28.0% |  | 150.77µs | 284.42µs | 24 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.416ms | -29.9% |  | 1.402ms | 2.627ms | 24 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.724ms | -29.1% |  | 5.633ms | 10.360ms | 24 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.24µs | -23.6% |  | 5.41µs | 10.11µs | 24 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 52.47µs | -22.6% |  | 45.89µs | 86.00µs | 24 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 206.68µs | -21.9% |  | 169.27µs | 343.72µs | 24 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 56.45µs | -29.6% |  | 50.14µs | 140.38µs | 24 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 28.79µs | -33.6% |  | 25.08µs | 82.71µs | 24 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 31.31µs | -26.5% |  | 26.85µs | 83.70µs | 24 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 199.94µs | -21.3% |  | 154.44µs | 322.25µs | 24 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 44.50µs | -16.7% |  | 38.34µs | 77.43µs | 24 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 461.89µs | -15.1% |  | 413.60µs | 712.84µs | 24 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.09µs | -18.7% |  | 5.34µs | 10.45µs | 24 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 52.38µs | -14.5% |  | 47.64µs | 84.54µs | 24 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 442.23µs | -25.4% |  | 385.44µs | 762.23µs | 24 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.686ms | -28.4% |  | 3.339ms | 6.049ms | 24 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.279ms | -29.3% |  | 13.525ms | 24.004ms | 24 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 205.94µs | -30.1% |  | 198.52µs | 359.72µs | 24 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.042ms | -28.1% |  | 1.949ms | 3.455ms | 24 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.210ms | -27.5% |  | 7.824ms | 13.626ms | 24 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 205.13µs | -7.3% |  | 144.37µs | 296.34µs | 24 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.844ms | +6.4% |  | 1.045ms | 2.259ms | 24 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 41.67µs | -17.5% |  | 33.13µs | 70.66µs | 24 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 415.63µs | -18.3% |  | 345.37µs | 721.09µs | 24 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.263ms | -16.3% |  | 1.860ms | 3.843ms | 24 |
| external-message-conversion › core: external message tool results › 100 matches | 53.25µs | -12.1% |  | 39.67µs | 81.73µs | 24 |
| external-message-conversion › core: external message tool results › 1000 matches | 528.27µs | -14.1% |  | 394.88µs | 822.04µs | 24 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.822ms | -11.8% |  | 2.072ms | 4.273ms | 24 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.52µs | -14.9% |  | 20.91µs | 42.96µs | 24 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 257.51µs | -15.3% |  | 200.48µs | 416.18µs | 24 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.399ms | -14.2% |  | 1.064ms | 2.208ms | 24 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | -18.8% |  | 0.16µs | 0.29µs | 24 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | -15.6% |  | 0.26µs | 0.47µs | 24 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | -26.0% |  | 1.43µs | 2.47µs | 24 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.37µs | -23.8% |  | 0.37µs | 0.68µs | 24 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.28µs | -8.4% |  | 1.68µs | 3.51µs | 24 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 19.59µs | -14.7% |  | 14.72µs | 31.97µs | 24 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 109.97µs | -5.1% |  | 88.94µs | 150.94µs | 24 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 617.50µs | +1.6% |  | 431.86µs | 875.81µs | 24 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.936ms | -8.6% |  | 1.357ms | 2.944ms | 24 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.86µs | -26.3% |  | 97.64µs | 210.03µs | 24 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.504ms | -8.8% |  | 1.811ms | 3.866ms | 24 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 336.69µs | -13.7% |  | 244.73µs | 513.75µs | 24 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 487.89µs | -4.3% |  | 367.27µs | 723.77µs | 24 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.773ms | -5.6% |  | 3.568ms | 8.157ms | 24 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 482.74µs | -34.6% |  | 446.53µs | 959.53µs | 24 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.294ms | -12.2% |  | 10.165ms | 24.642ms | 24 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.269ms | -17.4% |  | 1.745ms | 3.956ms | 24 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.766ms | -9.2% |  | 1.347ms | 2.794ms | 24 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.980ms | -15.1% |  | 1.458ms | 3.170ms | 24 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.196ms | -11.0% |  | 1.639ms | 3.392ms | 24 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.377ms | -21.8% |  | 10.788ms | 21.869ms | 24 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.580ms | -18.4% |  | 12.668ms | 23.139ms | 24 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.142ms | +11.3% |  | 755.75µs | 1.617ms | 24 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.876ms | -11.5% |  | 1.415ms | 3.274ms | 24 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.426ms | -14.3% |  | 5.356ms | 10.349ms | 24 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.433ms | +1.4% |  | 1.159ms | 1.524ms | 24 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.392ms | -6.2% |  | 1.152ms | 2.002ms | 24 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.942ms | -5.7% |  | 2.689ms | 5.349ms | 24 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 186.16µs | -27.4% |  | 184.78µs | 356.74µs | 24 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.541ms | -29.5% |  | 1.541ms | 2.851ms | 24 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 184.892ms | -12.4% |  | 149.183ms | 312.966ms | 24 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.717ms | -29.0% |  | 7.645ms | 13.543ms | 24 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.20µs | -36.6% |  | 1.18µs | 2.32µs | 24 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.52µs | -43.5% |  | 5.40µs | 10.68µs | 24 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.62µs | -29.5% |  | 18.49µs | 48.04µs | 24 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | -35.8% |  | 4.56µs | 7.35µs | 24 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.48µs | -23.7% |  | 13.15µs | 24.21µs | 24 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.91µs | -36.7% |  | 40.55µs | 72.66µs | 24 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 199.18µs | -25.0% |  | 183.03µs | 344.23µs | 24 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.295ms | -6.0% |  | 3.218ms | 7.315ms | 24 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 24.702ms | -18.4% |  | 22.883ms | 48.410ms | 24 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 319.307ms | -19.0% |  | 290.236ms | 511.118ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 365.72µs | -26.5% |  | 252.22µs | 718.94µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 657.05µs | -12.9% |  | 421.34µs | 1.004ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.037ms | -6.8% |  | 1.926ms | 5.423ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 381.43µs | -27.7% |  | 260.90µs | 666.54µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.154ms | +0.0% |  | 757.01µs | 1.674ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.932ms | -31.4% |  | 7.157ms | 17.306ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 303.47µs | -35.8% |  | 254.45µs | 677.16µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 872.12µs | +2.4% |  | 538.98µs | 1.301ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.377ms | -29.1% |  | 4.495ms | 11.092ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 149.17µs | -44.7% |  | 115.66µs | 335.87µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 359.02µs | -19.2% |  | 256.62µs | 613.34µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.308ms | -19.3% |  | 1.749ms | 3.680ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 10.71µs | -16.5% |  | 9.16µs | 25.72µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.19µs | -18.9% |  | 19.49µs | 41.96µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 194.29µs | -5.5% |  | 131.49µs | 306.29µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 393.89µs | -12.6% |  | 293.92µs | 758.37µs | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 922.70µs | +14.0% |  | 527.96µs | 1.238ms | 24 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.591ms | -11.1% |  | 5.162ms | 10.929ms | 24 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 155.20µs | -22.2% |  | 139.67µs | 273.57µs | 24 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.415ms | -21.2% |  | 1.304ms | 2.358ms | 24 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 720.00µs | -20.1% |  | 640.97µs | 1.191ms | 24 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 171.86µs | -28.9% |  | 170.27µs | 320.51µs | 24 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.512ms | -29.7% |  | 1.481ms | 2.684ms | 24 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 771.38µs | -28.5% |  | 754.32µs | 1.366ms | 24 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 240.22µs | -10.1% |  | 180.11µs | 351.68µs | 24 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.502ms | -20.6% |  | 14.315ms | 27.431ms | 24 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 631.510ms | +34.7% |  | 383.751ms | 850.924ms | 24 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 126.38µs | -32.8% |  | 126.38µs | 241.50µs | 24 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.046ms | -33.1% |  | 1.036ms | 1.901ms | 24 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 527.84µs | -34.0% |  | 525.94µs | 976.37µs | 24 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 144.42µs | -12.9% |  | 100.49µs | 210.85µs | 24 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 701.72µs | -9.7% |  | 491.06µs | 988.93µs | 24 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 154.84µs | -15.2% |  | 114.06µs | 234.77µs | 24 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 729.96µs | -10.6% |  | 509.25µs | 1.022ms | 24 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.252ms | -16.5% |  | 1.950ms | 3.798ms | 24 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.289ms | -17.3% |  | 2.035ms | 3.808ms | 24 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.207ms | -18.0% |  | 1.871ms | 3.740ms | 24 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.154ms | -19.9% |  | 1.924ms | 3.817ms | 24 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.426ms | -17.2% |  | 1.171ms | 2.385ms | 24 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.155ms | -14.7% |  | 1.765ms | 3.512ms | 24 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.096ms | -17.7% |  | 1.686ms | 3.507ms | 24 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 225.72µs | +15.8% |  | 145.55µs | 305.20µs | 24 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.16µs | -12.0% |  | 79.61µs | 150.31µs | 24 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.142ms | -14.4% |  | 911.65µs | 1.825ms | 24 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.207ms | -13.4% |  | 943.48µs | 2.116ms | 24 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.306ms | -11.5% |  | 1.007ms | 2.186ms | 24 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 29.81µs | -23.1% |  | 28.60µs | 54.82µs | 24 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 32.07µs | -20.8% |  | 29.62µs | 55.03µs | 24 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 45.17µs | -16.4% |  | 41.25µs | 74.32µs | 24 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.039ms | -7.5% |  | 764.60µs | 1.600ms | 24 |

informational; points come from different runners of the same class, so read trends, not single deltas.
