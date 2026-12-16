## aui-perf nightly record

_28 points · 2026-11-19T04:31:14.259Z to 2026-12-16T04:27:48.112Z · latest runner: AMD EPYC 9V45 96-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 442.84µs | -48.2% |  | 442.84µs | 864.27µs | 28 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 690.13µs | -42.4% |  | 670.11µs | 1.217ms | 28 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 31.08µs | -44.6% |  | 30.77µs | 58.22µs | 28 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 367.47µs | -43.0% |  | 364.87µs | 666.48µs | 28 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.669ms | -43.9% |  | 5.646ms | 10.380ms | 28 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 151.10µs | -46.0% |  | 150.77µs | 284.42µs | 28 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.425ms | -43.6% |  | 1.402ms | 2.627ms | 28 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.610ms | -43.5% |  | 5.601ms | 10.360ms | 28 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 5.34µs | -44.6% |  | 5.34µs | 10.11µs | 28 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 44.41µs | -48.2% |  | 44.41µs | 86.00µs | 28 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 171.53µs | -49.6% |  | 169.27µs | 343.72µs | 28 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 52.63µs | -61.8% |  | 50.14µs | 140.38µs | 28 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 24.39µs | -70.0% |  | 24.39µs | 82.71µs | 28 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 25.83µs | -68.7% |  | 25.83µs | 83.70µs | 28 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 150.23µs | -52.1% |  | 150.23µs | 322.25µs | 28 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 39.56µs | -47.1% |  | 38.34µs | 77.43µs | 28 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 372.31µs | -45.1% |  | 372.31µs | 712.84µs | 28 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 5.19µs | -46.8% |  | 5.19µs | 10.45µs | 28 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 42.71µs | -48.3% |  | 42.71µs | 84.54µs | 28 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 370.14µs | -50.9% |  | 370.14µs | 762.23µs | 28 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.290ms | -45.3% |  | 3.290ms | 6.049ms | 28 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 13.144ms | -44.5% |  | 13.144ms | 24.004ms | 28 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 193.34µs | -43.7% |  | 193.34µs | 359.72µs | 28 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.898ms | -42.6% |  | 1.898ms | 3.455ms | 28 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 7.366ms | -44.0% |  | 7.366ms | 13.626ms | 28 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 137.85µs | -50.4% |  | 137.85µs | 296.34µs | 28 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 804.68µs | -61.0% |  | 804.68µs | 2.259ms | 28 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 33.23µs | -51.8% |  | 33.13µs | 70.66µs | 28 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 338.42µs | -51.4% |  | 338.42µs | 721.09µs | 28 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 1.888ms | -48.4% |  | 1.860ms | 3.843ms | 28 |
| external-message-conversion › core: external message tool results › 100 matches | 38.08µs | -53.1% |  | 38.08µs | 81.73µs | 28 |
| external-message-conversion › core: external message tool results › 1000 matches | 391.73µs | -52.0% |  | 391.73µs | 822.04µs | 28 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.053ms | -51.6% |  | 2.053ms | 4.273ms | 28 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 20.24µs | -51.8% |  | 20.24µs | 42.96µs | 28 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 195.14µs | -52.9% |  | 195.14µs | 420.72µs | 28 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.033ms | -52.9% |  | 1.033ms | 2.218ms | 28 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.15µs | -48.0% |  | 0.15µs | 0.29µs | 28 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.25µs | -45.8% |  | 0.25µs | 0.47µs | 28 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.43µs | -41.1% |  | 1.43µs | 2.47µs | 28 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.35µs | -47.1% |  | 0.35µs | 0.68µs | 28 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 1.65µs | -52.8% |  | 1.65µs | 3.55µs | 28 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 14.81µs | -53.0% |  | 14.72µs | 32.09µs | 28 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 85.95µs | -40.1% |  | 85.95µs | 150.94µs | 28 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 435.48µs | -44.8% |  | 431.86µs | 875.81µs | 28 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.352ms | -51.6% |  | 1.352ms | 2.944ms | 28 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 97.18µs | -53.0% |  | 97.18µs | 210.03µs | 28 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 1.766ms | -52.8% |  | 1.766ms | 3.866ms | 28 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 250.94µs | -50.6% |  | 244.73µs | 513.75µs | 28 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 357.67µs | -50.3% |  | 357.67µs | 723.77µs | 28 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 3.523ms | -51.1% |  | 3.523ms | 8.157ms | 28 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 440.63µs | -52.6% |  | 440.63µs | 959.53µs | 28 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 10.493ms | -56.8% |  | 10.165ms | 24.642ms | 28 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 1.739ms | -53.8% |  | 1.739ms | 3.956ms | 28 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.391ms | -50.1% |  | 1.347ms | 2.794ms | 28 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.478ms | -52.8% |  | 1.458ms | 3.170ms | 28 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 1.658ms | -50.2% |  | 1.639ms | 3.392ms | 28 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 10.980ms | -49.4% |  | 10.788ms | 21.962ms | 28 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 12.382ms | -46.5% |  | 12.382ms | 23.139ms | 28 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 767.20µs | -49.5% |  | 755.75µs | 1.617ms | 28 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.424ms | -55.9% |  | 1.415ms | 3.274ms | 28 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 5.241ms | -48.7% |  | 5.241ms | 10.349ms | 28 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.151ms | -3.0% |  | 1.151ms | 1.524ms | 28 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.196ms | -40.2% |  | 1.152ms | 2.002ms | 28 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 2.880ms | -46.2% |  | 2.689ms | 5.349ms | 28 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 183.85µs | -44.1% |  | 181.67µs | 356.74µs | 28 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.532ms | -44.5% |  | 1.515ms | 2.851ms | 28 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 148.351ms | -49.7% |  | 148.351ms | 312.966ms | 28 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.692ms | -40.0% |  | 7.645ms | 13.543ms | 28 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.24µs | -45.4% |  | 1.17µs | 2.32µs | 28 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.58µs | -41.9% |  | 5.35µs | 10.68µs | 28 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 17.96µs | -54.0% |  | 17.96µs | 48.04µs | 28 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 3.92µs | -39.1% |  | 3.92µs | 7.35µs | 28 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 13.35µs | -35.7% |  | 13.15µs | 24.21µs | 28 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 43.22µs | -31.1% |  | 40.55µs | 72.66µs | 28 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 177.88µs | -34.7% |  | 177.88µs | 344.23µs | 28 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 3.365ms | -52.1% |  | 3.218ms | 7.315ms | 28 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 22.738ms | -51.6% |  | 22.738ms | 48.410ms | 28 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 341.308ms | -27.6% |  | 285.637ms | 511.118ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 243.52µs | -66.1% |  | 243.52µs | 718.94µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 398.17µs | -58.1% |  | 398.17µs | 1.004ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.111ms | -52.6% |  | 1.926ms | 5.423ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 272.59µs | -58.3% |  | 260.90µs | 666.54µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 681.43µs | -59.2% |  | 681.43µs | 1.674ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 6.798ms | -55.9% |  | 6.798ms | 17.306ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 277.09µs | -59.1% |  | 254.45µs | 677.16µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 546.69µs | -58.0% |  | 538.98µs | 1.301ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 3.913ms | -59.8% |  | 3.913ms | 11.092ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 119.60µs | -64.4% |  | 115.66µs | 335.87µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 226.47µs | -63.1% |  | 226.47µs | 613.34µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.502ms | -59.0% |  | 1.502ms | 3.680ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 8.86µs | -63.2% |  | 8.86µs | 25.72µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 18.99µs | -53.3% |  | 18.99µs | 41.96µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 142.91µs | -44.9% |  | 131.49µs | 306.29µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 283.86µs | -62.6% |  | 283.86µs | 758.37µs | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 526.91µs | -51.9% |  | 526.91µs | 1.238ms | 28 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 3.820ms | -52.2% |  | 3.820ms | 10.929ms | 28 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 141.14µs | -46.1% |  | 139.67µs | 273.57µs | 28 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.284ms | -43.0% |  | 1.284ms | 2.358ms | 28 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 647.23µs | -43.5% |  | 640.97µs | 1.191ms | 28 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 169.29µs | -45.8% |  | 169.29µs | 320.51µs | 28 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.482ms | -43.0% |  | 1.481ms | 2.684ms | 28 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 765.64µs | -42.1% |  | 754.32µs | 1.366ms | 28 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 182.49µs | -47.8% |  | 180.11µs | 351.68µs | 28 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 13.426ms | -49.1% |  | 13.426ms | 27.431ms | 28 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 372.567ms | -44.2% |  | 372.567ms | 850.924ms | 28 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 131.29µs | -44.4% |  | 126.20µs | 241.50µs | 28 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.069ms | -42.4% |  | 1.036ms | 1.901ms | 28 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 552.31µs | -41.7% |  | 525.94µs | 976.37µs | 28 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 98.24µs | -53.4% |  | 98.24µs | 210.85µs | 28 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 466.98µs | -52.0% |  | 466.98µs | 988.93µs | 28 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 112.60µs | -51.4% |  | 112.60µs | 234.77µs | 28 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 495.45µs | -50.7% |  | 495.45µs | 1.022ms | 28 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 1.937ms | -45.7% |  | 1.937ms | 3.798ms | 28 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.054ms | -42.2% |  | 2.035ms | 3.808ms | 28 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 1.949ms | -44.4% |  | 1.871ms | 3.740ms | 28 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 1.775ms | -52.8% |  | 1.775ms | 3.817ms | 28 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.169ms | -46.6% |  | 1.169ms | 2.385ms | 28 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 1.804ms | -46.2% |  | 1.765ms | 3.512ms | 28 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 1.761ms | -47.5% |  | 1.686ms | 3.507ms | 28 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 149.66µs | -42.1% |  | 145.55µs | 305.20µs | 28 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 79.69µs | -47.0% |  | 79.61µs | 150.40µs | 28 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 937.89µs | -45.8% |  | 911.65µs | 1.825ms | 28 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 965.68µs | -52.2% |  | 943.48µs | 2.116ms | 28 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.014ms | -53.6% |  | 1.007ms | 2.186ms | 28 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 28.86µs | -47.4% |  | 28.60µs | 54.82µs | 28 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 30.26µs | -45.0% |  | 29.62µs | 55.03µs | 28 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 40.73µs | -42.8% |  | 40.73µs | 74.32µs | 28 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 806.21µs | -48.1% |  | 764.60µs | 1.600ms | 28 |

informational; points come from different runners of the same class, so read trends, not single deltas.
