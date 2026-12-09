## aui-perf nightly record

_21 points · 2026-11-19T04:31:14.259Z to 2026-12-09T04:35:23.570Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 620.80µs | +14.9% |  | 449.05µs | 864.27µs | 21 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 861.76µs | +13.1% |  | 670.11µs | 1.217ms | 21 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 36.53µs | +13.3% |  | 30.77µs | 58.22µs | 21 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 393.02µs | +7.7% |  | 364.87µs | 666.48µs | 21 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 6.113ms | +7.6% |  | 5.673ms | 10.380ms | 21 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 166.29µs | +7.4% |  | 150.77µs | 284.42µs | 21 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.492ms | +6.3% |  | 1.402ms | 2.627ms | 21 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 6.005ms | +5.9% |  | 5.633ms | 10.360ms | 21 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.86µs | +9.6% |  | 5.41µs | 10.11µs | 21 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 58.02µs | +9.3% |  | 45.89µs | 86.00µs | 21 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 232.06µs | +11.2% |  | 169.27µs | 343.72µs | 21 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 72.25µs | +28.8% |  | 50.14µs | 140.38µs | 21 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 33.00µs | +15.8% |  | 25.08µs | 82.71µs | 21 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 33.02µs | +6.8% |  | 26.85µs | 83.70µs | 21 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 225.97µs | +15.8% |  | 154.44µs | 322.25µs | 21 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 48.64µs | +10.4% |  | 38.34µs | 77.43µs | 21 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 484.86µs | +4.7% |  | 413.60µs | 712.84µs | 21 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.67µs | +10.2% |  | 5.34µs | 10.45µs | 21 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 55.47µs | +8.8% |  | 47.64µs | 84.54µs | 21 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 446.98µs | +3.6% |  | 385.44µs | 762.23µs | 21 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.758ms | +3.0% |  | 3.339ms | 6.049ms | 21 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 15.072ms | +5.7% |  | 13.525ms | 24.004ms | 21 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 217.05µs | +6.2% |  | 198.52µs | 359.72µs | 21 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.191ms | +11.4% |  | 1.949ms | 3.455ms | 21 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.541ms | +6.5% |  | 8.019ms | 13.626ms | 21 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 232.93µs | +12.3% |  | 144.37µs | 296.34µs | 21 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.896ms | +41.5% |  | 1.045ms | 2.259ms | 21 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 45.20µs | +8.4% |  | 33.13µs | 70.66µs | 21 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 456.35µs | +9.6% |  | 345.37µs | 721.09µs | 21 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.500ms | +12.0% |  | 1.860ms | 3.843ms | 21 |
| external-message-conversion › core: external message tool results › 100 matches | 56.19µs | +5.8% |  | 39.67µs | 81.73µs | 21 |
| external-message-conversion › core: external message tool results › 1000 matches | 579.47µs | +9.8% |  | 394.88µs | 822.04µs | 21 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.161ms | +13.4% |  | 2.072ms | 4.273ms | 21 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.83µs | +5.7% |  | 20.91µs | 42.96µs | 21 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 283.40µs | +10.3% |  | 200.48µs | 416.18µs | 21 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.571ms | +14.3% |  | 1.064ms | 2.208ms | 21 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | +3.6% |  | 0.16µs | 0.29µs | 21 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | +3.7% |  | 0.26µs | 0.47µs | 21 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.59µs | +1.1% |  | 1.43µs | 2.47µs | 21 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.39µs | +2.1% |  | 0.38µs | 0.68µs | 21 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.33µs | +3.8% |  | 1.68µs | 3.51µs | 21 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.23µs | +0.5% |  | 14.72µs | 31.97µs | 21 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 116.43µs | +5.2% |  | 88.94µs | 150.94µs | 21 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 667.57µs | +5.7% |  | 431.86µs | 875.81µs | 21 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.994ms | +6.5% |  | 1.357ms | 2.944ms | 21 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.11µs | +0.1% |  | 97.64µs | 210.03µs | 21 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.562ms | +2.8% |  | 1.811ms | 3.866ms | 21 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 353.16µs | +4.9% |  | 244.73µs | 513.75µs | 21 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 507.24µs | +4.5% |  | 367.27µs | 723.77µs | 21 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.737ms | -1.9% |  | 3.568ms | 8.157ms | 21 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 480.59µs | -0.3% |  | 446.53µs | 959.53µs | 21 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.545ms | +9.6% |  | 10.165ms | 24.642ms | 21 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.431ms | +6.0% |  | 1.745ms | 3.956ms | 21 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.774ms | +1.6% |  | 1.347ms | 2.794ms | 21 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.013ms | +3.8% |  | 1.458ms | 3.170ms | 21 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.192ms | +1.5% |  | 1.639ms | 3.392ms | 21 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.694ms | +2.9% |  | 10.788ms | 21.869ms | 21 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 15.161ms | +3.7% |  | 12.668ms | 23.139ms | 21 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.128ms | +0.9% |  | 755.75µs | 1.617ms | 21 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.016ms | +10.0% |  | 1.415ms | 3.274ms | 21 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.013ms | +11.4% |  | 5.356ms | 10.349ms | 21 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.384ms | -6.2% |  | 1.159ms | 1.524ms | 21 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.441ms | +6.5% |  | 1.152ms | 2.002ms | 21 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.765ms | -3.1% |  | 2.689ms | 5.349ms | 21 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 222.25µs | +18.7% |  | 184.78µs | 356.74µs | 21 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.871ms | +18.8% |  | 1.546ms | 2.851ms | 21 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 197.147ms | +8.0% |  | 149.183ms | 312.966ms | 21 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 9.127ms | +19.4% |  | 7.645ms | 13.543ms | 21 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.42µs | +19.7% |  | 1.18µs | 2.32µs | 21 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 8.95µs | +65.7% |  | 5.40µs | 10.68µs | 21 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 43.20µs | +66.8% |  | 18.49µs | 48.04µs | 21 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.70µs | +0.0% |  | 4.56µs | 7.35µs | 21 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 19.28µs | +24.4% |  | 13.15µs | 24.21µs | 21 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.75µs | -0.1% |  | 40.55µs | 72.66µs | 21 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 242.28µs | +22.9% |  | 183.03µs | 344.23µs | 21 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.782ms | +14.0% |  | 3.218ms | 7.315ms | 21 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 30.940ms | +27.6% |  | 22.883ms | 48.410ms | 21 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 374.131ms | +28.9% |  | 290.236ms | 511.118ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 386.43µs | +11.0% |  | 252.22µs | 718.94µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 702.39µs | +17.8% |  | 421.34µs | 1.004ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.326ms | +18.1% |  | 1.926ms | 5.423ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 440.00µs | +18.0% |  | 260.90µs | 666.54µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.170ms | +10.7% |  | 757.01µs | 1.674ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 14.968ms | +89.9% |  | 7.157ms | 17.306ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 388.81µs | +25.0% |  | 254.45µs | 677.16µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 896.64µs | +1.9% |  | 538.98µs | 1.301ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.914ms | +43.1% |  | 4.495ms | 11.092ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 193.29µs | +39.0% |  | 115.66µs | 335.87µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 359.59µs | +1.8% |  | 256.62µs | 613.34µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.516ms | +10.6% |  | 1.749ms | 3.680ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.59µs | +7.5% |  | 9.16µs | 25.72µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 24.22µs | +11.2% |  | 19.49µs | 41.96µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 201.86µs | +6.5% |  | 131.49µs | 306.29µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 403.56µs | +0.6% |  | 293.92µs | 758.37µs | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 934.89µs | +10.2% |  | 527.96µs | 1.238ms | 21 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 9.727ms | +76.0% |  | 5.162ms | 10.929ms | 21 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 169.33µs | +8.7% |  | 139.67µs | 273.57µs | 21 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.550ms | +9.0% |  | 1.304ms | 2.358ms | 21 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 774.89µs | +7.3% |  | 640.97µs | 1.191ms | 21 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 187.24µs | +9.6% |  | 170.27µs | 320.51µs | 21 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.673ms | +11.9% |  | 1.481ms | 2.684ms | 21 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 841.85µs | +10.2% |  | 754.32µs | 1.366ms | 21 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 248.04µs | +3.3% |  | 180.11µs | 351.68µs | 21 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 20.115ms | +23.1% |  | 14.315ms | 27.431ms | 21 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 690.172ms | +11.9% |  | 383.751ms | 850.924ms | 21 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 133.68µs | +5.2% |  | 127.02µs | 241.50µs | 21 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.103ms | +6.5% |  | 1.036ms | 1.901ms | 21 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 550.20µs | +4.6% |  | 525.94µs | 976.37µs | 21 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 168.27µs | +17.8% |  | 100.49µs | 210.85µs | 21 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 813.53µs | +18.1% |  | 491.06µs | 988.93µs | 21 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 184.13µs | +20.8% |  | 114.06µs | 234.77µs | 21 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 852.53µs | +20.4% |  | 509.25µs | 1.022ms | 21 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.423ms | +9.6% |  | 1.950ms | 3.798ms | 21 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.494ms | +11.2% |  | 2.035ms | 3.808ms | 21 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.397ms | +10.8% |  | 1.871ms | 3.740ms | 21 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.179ms | +1.0% |  | 1.924ms | 3.817ms | 21 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.600ms | +13.9% |  | 1.171ms | 2.385ms | 21 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.228ms | +5.8% |  | 1.765ms | 3.512ms | 21 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.227ms | +7.4% |  | 1.686ms | 3.507ms | 21 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 245.39µs | +38.9% |  | 145.55µs | 305.20µs | 21 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.67µs | +1.7% |  | 79.61µs | 150.31µs | 21 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.207ms | +8.3% |  | 911.65µs | 1.825ms | 21 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.369ms | +13.3% |  | 943.48µs | 2.116ms | 21 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.422ms | +9.7% |  | 1.007ms | 2.186ms | 21 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 31.30µs | +7.0% |  | 28.60µs | 54.82µs | 21 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.99µs | +7.3% |  | 29.62µs | 55.03µs | 21 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 58.88µs | +32.8% |  | 41.25µs | 74.32µs | 21 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.069ms | +13.6% |  | 764.60µs | 1.600ms | 21 |

informational; points come from different runners of the same class, so read trends, not single deltas.
