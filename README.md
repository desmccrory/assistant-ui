## aui-perf nightly record

_11 points · 2026-11-19T04:31:14.259Z to 2026-11-29T04:29:54.736Z · latest runner: AMD EPYC 9V45 96-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 449.05µs | -33.2% |  | 449.05µs | 864.27µs | 11 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 670.11µs | -31.4% |  | 670.11µs | 1.209ms | 11 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 30.77µs | -30.3% |  | 30.77µs | 58.22µs | 11 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 368.08µs | -28.1% |  | 368.08µs | 666.48µs | 11 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.673ms | -28.7% |  | 5.673ms | 10.380ms | 11 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 150.77µs | -29.8% |  | 150.77µs | 282.75µs | 11 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.402ms | -30.4% |  | 1.402ms | 2.627ms | 11 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.633ms | -28.2% |  | 5.633ms | 10.360ms | 11 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 5.41µs | -32.5% |  | 5.41µs | 10.11µs | 11 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 45.89µs | -31.2% |  | 45.89µs | 85.69µs | 11 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 169.27µs | -35.2% |  | 169.27µs | 340.11µs | 11 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 50.14µs | -37.5% |  | 50.14µs | 137.06µs | 11 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 25.08µs | -40.4% |  | 25.08µs | 81.72µs | 11 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 26.85µs | -35.5% |  | 26.85µs | 83.70µs | 11 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 154.44µs | -36.6% |  | 154.44µs | 318.13µs | 11 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 38.34µs | -27.1% |  | 38.34µs | 77.43µs | 11 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 413.60µs | -21.1% |  | 413.60µs | 698.64µs | 11 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 5.34µs | -28.2% |  | 5.34µs | 10.45µs | 11 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 47.64µs | -21.4% |  | 47.64µs | 83.78µs | 11 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 385.44µs | -34.0% |  | 385.44µs | 760.16µs | 11 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.339ms | -32.9% |  | 3.339ms | 6.049ms | 11 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 13.525ms | -31.1% |  | 13.525ms | 23.946ms | 11 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 198.52µs | -30.4% |  | 198.52µs | 359.72µs | 11 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.949ms | -29.2% |  | 1.949ms | 3.455ms | 11 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.060ms | -25.8% |  | 8.019ms | 13.626ms | 11 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 144.37µs | -33.4% |  | 144.37µs | 286.73µs | 11 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.045ms | -24.7% |  | 1.045ms | 2.259ms | 11 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 33.13µs | -33.9% |  | 33.13µs | 69.92µs | 11 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 345.37µs | -31.7% |  | 345.37µs | 710.18µs | 11 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 1.860ms | -30.8% |  | 1.860ms | 3.843ms | 11 |
| external-message-conversion › core: external message tool results › 100 matches | 39.67µs | -33.6% |  | 39.67µs | 79.69µs | 11 |
| external-message-conversion › core: external message tool results › 1000 matches | 394.88µs | -34.3% |  | 394.88µs | 794.72µs | 11 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.072ms | -34.1% |  | 2.072ms | 4.273ms | 11 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 20.91µs | -32.9% |  | 20.91µs | 42.30µs | 11 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 200.48µs | -32.3% |  | 200.48µs | 416.18µs | 11 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.064ms | -34.4% |  | 1.064ms | 2.195ms | 11 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.16µs | -27.2% |  | 0.16µs | 0.28µs | 11 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.26µs | -30.0% |  | 0.26µs | 0.47µs | 11 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.43µs | -32.2% |  | 1.43µs | 2.47µs | 11 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | -19.6% |  | 0.38µs | 0.68µs | 11 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 1.68µs | -31.2% |  | 1.68µs | 3.51µs | 11 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 14.72µs | -34.5% |  | 14.72µs | 31.97µs | 11 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 88.94µs | -20.0% |  | 88.94µs | 150.94µs | 11 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 431.86µs | -27.8% |  | 431.86µs | 847.87µs | 11 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.357ms | -35.9% |  | 1.357ms | 2.807ms | 11 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 97.64µs | -39.3% |  | 97.64µs | 210.03µs | 11 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 1.811ms | -34.1% |  | 1.811ms | 3.711ms | 11 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 244.73µs | -31.3% |  | 244.73µs | 513.75µs | 11 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 367.27µs | -26.3% |  | 367.27µs | 709.20µs | 11 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 3.568ms | -36.8% |  | 3.568ms | 8.157ms | 11 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 446.53µs | -41.3% |  | 446.53µs | 959.53µs | 11 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 10.165ms | -37.5% |  | 10.165ms | 23.972ms | 11 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 1.745ms | -36.0% |  | 1.745ms | 3.956ms | 11 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.347ms | -30.3% |  | 1.347ms | 2.784ms | 11 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.458ms | -36.7% |  | 1.458ms | 3.095ms | 11 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 1.639ms | -34.1% |  | 1.639ms | 3.315ms | 11 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 10.788ms | -36.3% |  | 10.788ms | 20.949ms | 11 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 12.668ms | -29.6% |  | 12.668ms | 22.440ms | 11 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 755.75µs | -26.3% |  | 755.75µs | 1.555ms | 11 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.415ms | -33.3% |  | 1.415ms | 3.130ms | 11 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 5.356ms | -28.1% |  | 5.356ms | 10.109ms | 11 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.159ms | -21.0% |  | 1.159ms | 1.524ms | 11 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.152ms | -19.0% |  | 1.152ms | 1.928ms | 11 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 2.689ms | -35.5% |  | 2.689ms | 4.867ms | 11 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 184.78µs | -27.0% |  | 184.78µs | 345.80µs | 11 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.546ms | -26.0% |  | 1.546ms | 2.851ms | 11 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 149.183ms | -29.5% |  | 149.183ms | 312.966ms | 11 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.025ms | -22.5% |  | 7.867ms | 13.543ms | 11 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.25µs | -30.0% |  | 1.18µs | 2.32µs | 11 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.58µs | -37.4% |  | 5.40µs | 10.68µs | 11 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 18.49µs | -47.1% |  | 18.49µs | 48.04µs | 11 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.56µs | -37.7% |  | 4.56µs | 7.35µs | 11 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 13.15µs | -32.4% |  | 13.15µs | 24.21µs | 11 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 40.55µs | -36.2% |  | 40.55µs | 72.66µs | 11 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 191.83µs | -18.3% |  | 183.03µs | 344.23µs | 11 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 3.218ms | -28.8% |  | 3.218ms | 6.950ms | 11 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 23.844ms | -19.9% |  | 22.883ms | 45.070ms | 11 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 339.384ms | -9.9% |  | 303.432ms | 471.630ms | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 252.22µs | -41.8% |  | 252.22µs | 626.18µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 421.34µs | -38.9% |  | 421.34µs | 946.59µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 1.926ms | -42.3% |  | 1.926ms | 4.653ms | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 260.90µs | -44.3% |  | 260.90µs | 635.03µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 757.01µs | -29.9% |  | 757.01µs | 1.674ms | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.157ms | -31.5% |  | 7.157ms | 15.272ms | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 254.45µs | -37.5% |  | 254.45µs | 667.45µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 538.98µs | -31.1% |  | 538.98µs | 1.197ms | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 4.495ms | -28.0% |  | 4.495ms | 9.906ms | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 115.66µs | -54.0% |  | 115.66µs | 333.61µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 256.62µs | -36.0% |  | 256.62µs | 544.61µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.749ms | -24.9% |  | 1.749ms | 3.392ms | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 9.16µs | -27.3% |  | 9.16µs | 25.72µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 19.49µs | -25.9% |  | 19.49µs | 40.73µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 131.49µs | -32.8% |  | 131.49µs | 306.29µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 293.92µs | -33.0% |  | 293.92µs | 714.62µs | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 527.96µs | -34.9% |  | 527.96µs | 1.238ms | 11 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.769ms | -2.0% |  | 5.162ms | 10.929ms | 11 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 139.67µs | -29.1% |  | 139.67µs | 273.57µs | 11 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.304ms | -26.7% |  | 1.304ms | 2.358ms | 11 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 640.97µs | -28.6% |  | 640.97µs | 1.191ms | 11 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 170.27µs | -28.5% |  | 170.27µs | 318.76µs | 11 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.481ms | -29.4% |  | 1.481ms | 2.684ms | 11 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 754.32µs | -28.8% |  | 754.32µs | 1.366ms | 11 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 180.11µs | -32.2% |  | 180.11µs | 346.51µs | 11 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 14.315ms | -30.0% |  | 14.315ms | 26.611ms | 11 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 383.751ms | -16.9% |  | 383.751ms | 850.924ms | 11 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 132.82µs | -28.0% |  | 127.23µs | 237.05µs | 11 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.058ms | -31.5% |  | 1.052ms | 1.901ms | 11 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 561.82µs | -28.5% |  | 534.39µs | 976.37µs | 11 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 100.49µs | -38.2% |  | 100.49µs | 210.61µs | 11 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 491.06µs | -35.6% |  | 491.06µs | 980.26µs | 11 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 114.06µs | -35.8% |  | 114.06µs | 231.11µs | 11 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 509.25µs | -35.8% |  | 509.25µs | 1.020ms | 11 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 1.950ms | -25.6% |  | 1.950ms | 3.714ms | 11 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.035ms | -23.8% |  | 2.035ms | 3.717ms | 11 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 1.871ms | -28.2% |  | 1.871ms | 3.698ms | 11 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 1.924ms | -27.5% |  | 1.924ms | 3.726ms | 11 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.171ms | -30.1% |  | 1.171ms | 2.350ms | 11 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 1.765ms | -29.2% |  | 1.765ms | 3.512ms | 11 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 1.686ms | -32.1% |  | 1.686ms | 3.507ms | 11 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 145.55µs | -25.3% |  | 145.55µs | 305.20µs | 11 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 79.61µs | -26.5% |  | 79.61µs | 148.10µs | 11 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 911.65µs | -31.3% |  | 911.65µs | 1.825ms | 11 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 943.48µs | -34.8% |  | 943.48µs | 2.116ms | 11 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.007ms | -34.0% |  | 1.007ms | 2.162ms | 11 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 28.60µs | -23.7% |  | 28.60µs | 54.18µs | 11 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 29.62µs | -25.9% |  | 29.62µs | 54.70µs | 11 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 41.25µs | -22.6% |  | 41.25µs | 72.42µs | 11 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 764.60µs | -33.4% |  | 764.60µs | 1.600ms | 11 |

informational; points come from different runners of the same class, so read trends, not single deltas.
