## aui-perf nightly record

_18 points · 2026-11-19T04:31:14.259Z to 2026-12-06T04:29:39.849Z · latest runner: INTEL(R) XEON(R) PLATINUM 8573C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 605.27µs | -12.8% |  | 449.05µs | 864.27µs | 18 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 900.18µs | -10.7% |  | 670.11µs | 1.217ms | 18 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 46.50µs | +5.0% |  | 30.77µs | 58.22µs | 18 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 513.66µs | -1.6% |  | 364.87µs | 666.48µs | 18 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 7.935ms | -1.9% |  | 5.673ms | 10.380ms | 18 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 226.77µs | +3.9% |  | 150.77µs | 284.42µs | 18 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.192ms | +9.0% |  | 1.402ms | 2.627ms | 18 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 8.429ms | +4.1% |  | 5.633ms | 10.360ms | 18 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 7.31µs | -10.9% |  | 5.41µs | 10.11µs | 18 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 60.39µs | -12.1% |  | 45.89µs | 86.00µs | 18 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 238.34µs | -11.8% |  | 169.27µs | 343.72µs | 18 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 69.30µs | -13.3% |  | 50.14µs | 140.38µs | 18 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 36.38µs | -15.1% |  | 25.08µs | 82.71µs | 18 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 36.51µs | -11.7% |  | 26.85µs | 83.70µs | 18 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 218.87µs | -12.3% |  | 154.44µs | 322.25µs | 18 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 55.25µs | +4.8% |  | 38.34µs | 77.43µs | 18 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 549.56µs | +7.4% |  | 413.60µs | 712.84µs | 18 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 7.45µs | -1.1% |  | 5.34µs | 10.45µs | 18 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 58.49µs | -3.8% |  | 47.64µs | 84.54µs | 18 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 538.96µs | -8.6% |  | 385.44µs | 762.23µs | 18 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 4.436ms | -10.8% |  | 3.339ms | 6.049ms | 18 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 17.189ms | -11.8% |  | 13.525ms | 24.004ms | 18 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 247.76µs | -12.9% |  | 198.52µs | 359.72µs | 18 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.468ms | -11.0% |  | 1.949ms | 3.455ms | 18 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 9.838ms | -11.0% |  | 8.019ms | 13.626ms | 18 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 214.63µs | +0.2% |  | 144.37µs | 296.34µs | 18 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.847ms | +5.8% |  | 1.045ms | 2.259ms | 18 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 54.77µs | +8.8% |  | 33.13µs | 70.66µs | 18 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 514.00µs | +1.2% |  | 345.37µs | 721.09µs | 18 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.653ms | -1.3% |  | 1.860ms | 3.843ms | 18 |
| external-message-conversion › core: external message tool results › 100 matches | 61.72µs | +3.7% |  | 39.67µs | 81.73µs | 18 |
| external-message-conversion › core: external message tool results › 1000 matches | 606.83µs | +0.5% |  | 394.88µs | 822.04µs | 18 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.286ms | +4.2% |  | 2.072ms | 4.273ms | 18 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 31.44µs | -1.0% |  | 20.91µs | 42.96µs | 18 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 291.50µs | -4.9% |  | 200.48µs | 416.18µs | 18 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.602ms | -2.0% |  | 1.064ms | 2.208ms | 18 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.19µs | -10.2% |  | 0.16µs | 0.29µs | 18 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.35µs | -7.7% |  | 0.26µs | 0.47µs | 18 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.81µs | -14.3% |  | 1.43µs | 2.47µs | 18 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.45µs | -8.0% |  | 0.38µs | 0.68µs | 18 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.51µs | -0.8% |  | 1.68µs | 3.51µs | 18 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 23.06µs | -1.5% |  | 14.72µs | 31.97µs | 18 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 129.35µs | +13.0% |  | 88.94µs | 150.94µs | 18 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 704.71µs | +18.7% |  | 431.86µs | 875.81µs | 18 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.412ms | +13.9% |  | 1.357ms | 2.944ms | 18 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 188.19µs | +17.1% |  | 97.64µs | 210.03µs | 18 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.158ms | +15.0% |  | 1.811ms | 3.866ms | 18 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 376.16µs | -3.5% |  | 244.73µs | 513.75µs | 18 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 580.42µs | +14.7% |  | 367.27µs | 723.77µs | 18 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.146ms | +17.0% |  | 3.568ms | 8.157ms | 18 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 893.98µs | +20.9% |  | 446.53µs | 959.53µs | 18 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 17.061ms | +4.6% |  | 10.165ms | 24.642ms | 18 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.714ms | -1.0% |  | 1.745ms | 3.956ms | 18 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.202ms | +12.8% |  | 1.347ms | 2.794ms | 18 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.438ms | +5.1% |  | 1.458ms | 3.170ms | 18 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.651ms | +7.8% |  | 1.639ms | 3.392ms | 18 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 16.609ms | -0.4% |  | 10.788ms | 21.869ms | 18 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 17.926ms | -0.9% |  | 12.668ms | 23.102ms | 18 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.326ms | +28.1% |  | 755.75µs | 1.617ms | 18 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.446ms | +13.9% |  | 1.415ms | 3.274ms | 18 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.720ms | +3.7% |  | 5.356ms | 10.349ms | 18 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.243ms | -12.6% |  | 1.159ms | 1.524ms | 18 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.488ms | -1.0% |  | 1.152ms | 1.993ms | 18 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.612ms | +7.0% |  | 2.689ms | 5.002ms | 18 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 247.29µs | -2.6% |  | 184.78µs | 356.74µs | 18 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.061ms | -1.3% |  | 1.546ms | 2.851ms | 18 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 216.518ms | +1.0% |  | 149.183ms | 312.966ms | 18 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 10.307ms | +2.0% |  | 7.645ms | 13.543ms | 18 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.66µs | -10.0% |  | 1.18µs | 2.32µs | 18 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.94µs | -36.2% |  | 5.40µs | 10.68µs | 18 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 29.62µs | -17.9% |  | 18.49µs | 48.04µs | 18 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 5.97µs | -18.6% |  | 4.56µs | 7.35µs | 18 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 16.83µs | -11.7% |  | 13.15µs | 24.21µs | 18 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 56.90µs | -21.5% |  | 40.55µs | 72.66µs | 18 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 200.05µs | -18.7% |  | 183.03µs | 344.23µs | 18 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 5.352ms | +16.0% |  | 3.218ms | 7.315ms | 18 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 28.379ms | -5.3% |  | 22.883ms | 48.410ms | 18 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 328.173ms | -14.5% |  | 290.236ms | 511.118ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 421.11µs | -13.8% |  | 252.22µs | 689.03µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 761.59µs | +2.7% |  | 421.34µs | 1.004ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.567ms | +10.3% |  | 1.926ms | 5.423ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 489.82µs | +1.2% |  | 260.90µs | 666.54µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.297ms | +14.9% |  | 757.01µs | 1.674ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.323ms | -11.5% |  | 7.157ms | 17.306ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 438.23µs | -6.5% |  | 254.45µs | 667.45µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 963.99µs | +7.8% |  | 538.98µs | 1.197ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.447ms | +8.2% |  | 4.495ms | 11.092ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 195.94µs | -21.7% |  | 115.66µs | 335.87µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 397.22µs | -7.5% |  | 256.62µs | 552.78µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.675ms | -0.8% |  | 1.749ms | 3.680ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 13.11µs | +1.9% |  | 9.16µs | 25.72µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 26.47µs | -0.8% |  | 19.49µs | 41.96µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 225.03µs | +12.6% |  | 131.49µs | 306.29µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 475.03µs | +6.7% |  | 293.92µs | 714.62µs | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.021ms | +24.5% |  | 527.96µs | 1.238ms | 18 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.335ms | +0.0% |  | 5.162ms | 10.929ms | 18 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 204.74µs | +2.3% |  | 139.67µs | 273.57µs | 18 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.837ms | +2.4% |  | 1.304ms | 2.358ms | 18 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 937.61µs | +4.2% |  | 640.97µs | 1.191ms | 18 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 232.82µs | -3.3% |  | 170.27µs | 320.51µs | 18 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.990ms | -6.4% |  | 1.481ms | 2.684ms | 18 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.031ms | -4.1% |  | 754.32µs | 1.366ms | 18 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 289.11µs | +8.9% |  | 180.11µs | 351.68µs | 18 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 19.060ms | -7.8% |  | 14.315ms | 27.431ms | 18 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 754.536ms | +60.7% |  | 383.751ms | 850.924ms | 18 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 165.25µs | -12.0% |  | 127.02µs | 241.50µs | 18 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.339ms | -14.0% |  | 1.036ms | 1.901ms | 18 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 695.95µs | -12.6% |  | 525.94µs | 976.37µs | 18 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 173.32µs | +6.6% |  | 100.49µs | 210.85µs | 18 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 823.24µs | +7.5% |  | 491.06µs | 988.93µs | 18 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 190.16µs | +6.4% |  | 114.06µs | 234.77µs | 18 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 859.04µs | +8.4% |  | 509.25µs | 1.022ms | 18 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.753ms | +4.9% |  | 1.950ms | 3.798ms | 18 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.688ms | +0.6% |  | 2.035ms | 3.808ms | 18 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.606ms | +0.9% |  | 1.871ms | 3.740ms | 18 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.734ms | +1.8% |  | 1.924ms | 3.817ms | 18 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.909ms | +14.2% |  | 1.171ms | 2.385ms | 18 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.638ms | +5.2% |  | 1.765ms | 3.512ms | 18 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.662ms | +6.2% |  | 1.686ms | 3.507ms | 18 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 180.98µs | -23.2% |  | 145.55µs | 305.20µs | 18 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 103.45µs | -3.2% |  | 79.61µs | 148.44µs | 18 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.366ms | +4.6% |  | 911.65µs | 1.825ms | 18 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.518ms | +7.2% |  | 943.48µs | 2.116ms | 18 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.667ms | +14.3% |  | 1.007ms | 2.180ms | 18 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 36.73µs | -4.6% |  | 28.60µs | 54.18µs | 18 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 39.30µs | -2.1% |  | 29.62µs | 54.71µs | 18 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 54.14µs | -1.2% |  | 41.25µs | 74.32µs | 18 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.265ms | +15.2% |  | 764.60µs | 1.600ms | 18 |

informational; points come from different runners of the same class, so read trends, not single deltas.
