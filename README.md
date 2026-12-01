## aui-perf nightly record

_13 points · 2026-11-19T04:31:14.259Z to 2026-12-01T04:37:27.306Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 540.30µs | -2.4% |  | 449.05µs | 864.27µs | 13 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 761.86µs | -3.0% |  | 670.11µs | 1.217ms | 13 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 32.25µs | -6.5% |  | 30.77µs | 58.22µs | 13 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 364.87µs | -2.6% |  | 364.87µs | 666.48µs | 13 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.684ms | -2.7% |  | 5.673ms | 10.380ms | 13 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 154.86µs | -2.5% |  | 150.77µs | 284.42µs | 13 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.404ms | -4.0% |  | 1.402ms | 2.627ms | 13 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.669ms | -3.1% |  | 5.633ms | 10.360ms | 13 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.26µs | -1.9% |  | 5.41µs | 10.11µs | 13 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 53.09µs | -0.3% |  | 45.89µs | 86.00µs | 13 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 208.66µs | +0.0% |  | 169.27µs | 343.72µs | 13 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 56.11µs | +2.9% |  | 50.14µs | 140.38µs | 13 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 28.49µs | -5.3% |  | 25.08µs | 82.71µs | 13 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 30.93µs | -2.1% |  | 26.85µs | 83.70µs | 13 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 195.09µs | -1.9% |  | 154.44µs | 322.25µs | 13 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 44.05µs | -5.7% |  | 38.34µs | 77.43µs | 13 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 463.11µs | -6.1% |  | 413.60µs | 712.84µs | 13 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.05µs | -6.9% |  | 5.34µs | 10.45µs | 13 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 50.97µs | -0.8% |  | 47.64µs | 84.54µs | 13 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 431.52µs | -2.5% |  | 385.44µs | 762.23µs | 13 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.650ms | -1.7% |  | 3.339ms | 6.049ms | 13 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.256ms | -1.2% |  | 13.525ms | 24.004ms | 13 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 204.40µs | -2.2% |  | 198.52µs | 359.72µs | 13 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.967ms | -3.5% |  | 1.949ms | 3.455ms | 13 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.023ms | +0.0% |  | 8.019ms | 13.626ms | 13 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 207.50µs | -4.1% |  | 144.37µs | 296.34µs | 13 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.340ms | -5.5% |  | 1.045ms | 2.259ms | 13 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 41.69µs | -0.2% |  | 33.13µs | 69.92µs | 13 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 416.46µs | -1.3% |  | 345.37µs | 712.58µs | 13 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.233ms | -1.7% |  | 1.860ms | 3.843ms | 13 |
| external-message-conversion › core: external message tool results › 100 matches | 53.08µs | -0.1% |  | 39.67µs | 80.62µs | 13 |
| external-message-conversion › core: external message tool results › 1000 matches | 527.85µs | -0.3% |  | 394.88µs | 806.57µs | 13 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.788ms | -1.2% |  | 2.072ms | 4.273ms | 13 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 27.27µs | -0.1% |  | 20.91µs | 42.30µs | 13 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 256.98µs | -2.6% |  | 200.48µs | 416.18µs | 13 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.375ms | -2.9% |  | 1.064ms | 2.195ms | 13 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | +0.2% |  | 0.16µs | 0.29µs | 13 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | -0.4% |  | 0.26µs | 0.47µs | 13 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.57µs | -0.6% |  | 1.43µs | 2.47µs | 13 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | -1.3% |  | 0.38µs | 0.68µs | 13 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.25µs | -7.0% |  | 1.68µs | 3.51µs | 13 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.14µs | +1.9% |  | 14.72µs | 31.97µs | 13 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 110.71µs | -3.2% |  | 88.94µs | 150.94µs | 13 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 631.59µs | -2.6% |  | 431.86µs | 875.81µs | 13 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.872ms | -5.6% |  | 1.357ms | 2.944ms | 13 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 117.98µs | -0.8% |  | 97.64µs | 210.03µs | 13 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.493ms | -1.9% |  | 1.811ms | 3.866ms | 13 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 336.59µs | -2.7% |  | 244.73µs | 513.75µs | 13 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 485.59µs | -5.7% |  | 367.27µs | 722.40µs | 13 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.847ms | +0.9% |  | 3.568ms | 8.157ms | 13 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 481.89µs | -0.8% |  | 446.53µs | 959.53µs | 13 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.182ms | -3.7% |  | 10.165ms | 24.642ms | 13 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.294ms | -2.5% |  | 1.745ms | 3.956ms | 13 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.746ms | -2.4% |  | 1.347ms | 2.794ms | 13 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.940ms | -2.5% |  | 1.458ms | 3.145ms | 13 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.160ms | -3.1% |  | 1.639ms | 3.392ms | 13 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.303ms | -1.4% |  | 10.788ms | 21.099ms | 13 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.616ms | -0.1% |  | 12.668ms | 22.902ms | 13 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.118ms | -1.4% |  | 755.75µs | 1.617ms | 13 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.832ms | -5.7% |  | 1.415ms | 3.274ms | 13 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.294ms | -5.2% |  | 5.356ms | 10.349ms | 13 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.475ms | +17.6% |  | 1.159ms | 1.524ms | 13 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.353ms | -4.4% |  | 1.152ms | 1.993ms | 13 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.885ms | +2.8% |  | 2.689ms | 5.002ms | 13 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 187.30µs | -6.7% |  | 184.78µs | 356.74µs | 13 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.576ms | -3.1% |  | 1.546ms | 2.851ms | 13 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 182.527ms | -0.3% |  | 149.183ms | 312.966ms | 13 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.645ms | -6.0% |  | 7.645ms | 13.543ms | 13 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.19µs | -0.0% |  | 1.18µs | 2.32µs | 13 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.40µs | -0.2% |  | 5.40µs | 10.68µs | 13 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 25.91µs | -0.4% |  | 18.49µs | 48.04µs | 13 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.70µs | -0.4% |  | 4.56µs | 7.35µs | 13 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.49µs | -0.3% |  | 13.15µs | 24.21µs | 13 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.79µs | -0.1% |  | 40.55µs | 72.66µs | 13 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 197.11µs | +2.4% |  | 183.03µs | 344.23µs | 13 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.195ms | -6.1% |  | 3.218ms | 7.315ms | 13 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 24.246ms | -9.7% |  | 22.883ms | 48.410ms | 13 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 290.236ms | -15.3% |  | 290.236ms | 511.118ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 348.26µs | -10.5% |  | 252.22µs | 655.67µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 596.25µs | -12.9% |  | 421.34µs | 1.004ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.816ms | -23.5% |  | 1.926ms | 5.423ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 372.86µs | -5.3% |  | 260.90µs | 666.54µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.057ms | -17.0% |  | 757.01µs | 1.674ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.884ms | -11.9% |  | 7.157ms | 17.306ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 311.04µs | -27.1% |  | 254.45µs | 667.45µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 879.99µs | -20.4% |  | 538.98µs | 1.197ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.532ms | -8.3% |  | 4.495ms | 11.092ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 139.06µs | -14.0% |  | 115.66µs | 335.87µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 353.16µs | -12.0% |  | 256.62µs | 552.78µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.276ms | -20.4% |  | 1.749ms | 3.392ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 10.78µs | -3.6% |  | 9.16µs | 25.72µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 21.77µs | -4.5% |  | 19.49µs | 41.11µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 189.62µs | -3.1% |  | 131.49µs | 306.29µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 401.30µs | -10.7% |  | 293.92µs | 714.62µs | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 848.02µs | -9.1% |  | 527.96µs | 1.238ms | 13 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.526ms | -5.5% |  | 5.162ms | 10.929ms | 13 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 155.76µs | -4.5% |  | 139.67µs | 273.57µs | 13 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.422ms | -3.9% |  | 1.304ms | 2.358ms | 13 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 722.43µs | -3.4% |  | 640.97µs | 1.191ms | 13 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 170.91µs | -5.7% |  | 170.27µs | 320.51µs | 13 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.496ms | -5.3% |  | 1.481ms | 2.684ms | 13 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 764.01µs | -5.2% |  | 754.32µs | 1.366ms | 13 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 240.00µs | -2.8% |  | 180.11µs | 351.68µs | 13 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.339ms | -1.0% |  | 14.315ms | 27.431ms | 13 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 616.727ms | -5.6% |  | 383.751ms | 850.924ms | 13 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 127.02µs | -3.5% |  | 127.02µs | 241.50µs | 13 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.036ms | -3.9% |  | 1.036ms | 1.901ms | 13 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 525.94µs | -4.5% |  | 525.94µs | 976.37µs | 13 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 142.89µs | -3.7% |  | 100.49µs | 210.85µs | 13 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 688.58µs | -3.5% |  | 491.06µs | 988.93µs | 13 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 152.45µs | -2.2% |  | 114.06µs | 234.77µs | 13 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 707.80µs | -4.1% |  | 509.25µs | 1.022ms | 13 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.211ms | -2.9% |  | 1.950ms | 3.714ms | 13 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.244ms | -3.7% |  | 2.035ms | 3.717ms | 13 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.164ms | -2.6% |  | 1.871ms | 3.698ms | 13 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.157ms | -0.0% |  | 1.924ms | 3.793ms | 13 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.405ms | +0.1% |  | 1.171ms | 2.350ms | 13 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.106ms | -4.7% |  | 1.765ms | 3.512ms | 13 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.072ms | -8.9% |  | 1.686ms | 3.507ms | 13 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 176.72µs | -3.3% |  | 145.55µs | 305.20µs | 13 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 94.08µs | -0.4% |  | 79.61µs | 148.44µs | 13 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.115ms | -3.4% |  | 911.65µs | 1.825ms | 13 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.208ms | -0.3% |  | 943.48µs | 2.116ms | 13 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.296ms | -0.9% |  | 1.007ms | 2.180ms | 13 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 29.25µs | -2.6% |  | 28.60µs | 54.18µs | 13 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 31.68µs | -2.6% |  | 29.62µs | 54.71µs | 13 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 44.35µs | -5.7% |  | 41.25µs | 74.32µs | 13 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 940.45µs | -8.2% |  | 764.60µs | 1.600ms | 13 |

informational; points come from different runners of the same class, so read trends, not single deltas.
