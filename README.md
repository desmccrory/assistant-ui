## aui-perf nightly record

_29 points · 2026-11-19T04:31:14.259Z to 2026-12-17T04:28:53.389Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 559.43µs | -9.9% |  | 442.84µs | 864.27µs | 29 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 793.44µs | -7.9% |  | 670.11µs | 1.217ms | 29 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 35.92µs | -1.7% |  | 30.77µs | 58.22µs | 29 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 376.26µs | -4.3% |  | 364.87µs | 666.48µs | 29 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.855ms | -4.2% |  | 5.646ms | 10.380ms | 29 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 160.05µs | -3.8% |  | 150.77µs | 284.42µs | 29 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.448ms | -3.0% |  | 1.402ms | 2.627ms | 29 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.861ms | -2.4% |  | 5.601ms | 10.360ms | 29 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.38µs | -7.0% |  | 5.34µs | 10.11µs | 29 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 53.18µs | -8.3% |  | 44.41µs | 86.00µs | 29 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 211.48µs | -8.9% |  | 169.27µs | 343.72µs | 29 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 55.81µs | -22.8% |  | 50.14µs | 140.38µs | 29 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 28.75µs | -12.9% |  | 24.39µs | 82.71µs | 29 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.18µs | -2.6% |  | 25.83µs | 83.70µs | 29 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 197.70µs | -12.5% |  | 150.23µs | 322.25µs | 29 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 45.21µs | -7.1% |  | 38.34µs | 77.43µs | 29 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 497.62µs | +2.6% |  | 372.31µs | 712.84µs | 29 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.33µs | -5.1% |  | 5.19µs | 10.45µs | 29 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 52.11µs | -6.1% |  | 42.71µs | 84.54µs | 29 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 435.77µs | -2.5% |  | 370.14µs | 762.23µs | 29 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.686ms | -1.9% |  | 3.290ms | 6.049ms | 29 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.248ms | -5.5% |  | 13.144ms | 24.004ms | 29 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 205.74µs | -5.2% |  | 193.34µs | 359.72µs | 29 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.051ms | -6.4% |  | 1.898ms | 3.455ms | 29 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 7.924ms | -7.2% |  | 7.366ms | 13.626ms | 29 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 217.14µs | -6.8% |  | 137.85µs | 296.34µs | 29 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.436ms | -24.3% |  | 804.68µs | 2.259ms | 29 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 42.26µs | -6.5% |  | 33.13µs | 70.66µs | 29 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 423.24µs | -7.3% |  | 338.42µs | 721.09µs | 29 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.295ms | -8.2% |  | 1.860ms | 3.843ms | 29 |
| external-message-conversion › core: external message tool results › 100 matches | 54.05µs | -3.8% |  | 38.08µs | 81.73µs | 29 |
| external-message-conversion › core: external message tool results › 1000 matches | 542.15µs | -6.4% |  | 391.73µs | 822.04µs | 29 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.891ms | -8.5% |  | 2.053ms | 4.273ms | 29 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.22µs | -2.1% |  | 20.24µs | 42.96µs | 29 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 271.92µs | -4.0% |  | 195.14µs | 420.72µs | 29 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.431ms | -8.9% |  | 1.033ms | 2.218ms | 29 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.17µs | -3.4% |  | 0.15µs | 0.29µs | 29 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.30µs | -3.6% |  | 0.25µs | 0.47µs | 29 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | -0.6% |  | 1.43µs | 2.47µs | 29 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | -2.1% |  | 0.35µs | 0.68µs | 29 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.36µs | +1.0% |  | 1.65µs | 3.55µs | 29 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 19.93µs | -1.5% |  | 14.72µs | 32.09µs | 29 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 111.58µs | -4.2% |  | 85.95µs | 150.94µs | 29 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 652.78µs | -2.2% |  | 431.86µs | 875.81µs | 29 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.948ms | -2.3% |  | 1.352ms | 2.944ms | 29 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.25µs | +0.1% |  | 97.18µs | 210.03µs | 29 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.565ms | +0.1% |  | 1.766ms | 3.866ms | 29 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 345.38µs | -2.2% |  | 244.73µs | 513.75µs | 29 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 519.05µs | +2.3% |  | 357.67µs | 723.77µs | 29 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.764ms | +0.5% |  | 3.523ms | 8.157ms | 29 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 481.47µs | +0.2% |  | 440.63µs | 959.53µs | 29 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.044ms | -3.2% |  | 10.165ms | 24.642ms | 29 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.381ms | -2.0% |  | 1.739ms | 3.956ms | 29 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.785ms | +0.6% |  | 1.347ms | 2.794ms | 29 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.008ms | -0.2% |  | 1.458ms | 3.170ms | 29 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.213ms | +0.9% |  | 1.639ms | 3.392ms | 29 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.318ms | -2.8% |  | 10.788ms | 21.962ms | 29 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.687ms | -3.1% |  | 12.382ms | 23.139ms | 29 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.143ms | +1.3% |  | 755.75µs | 1.617ms | 29 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.917ms | -4.9% |  | 1.415ms | 3.274ms | 29 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.738ms | -3.9% |  | 5.241ms | 10.349ms | 29 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.360ms | -1.7% |  | 1.151ms | 1.524ms | 29 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.416ms | -1.7% |  | 1.152ms | 2.002ms | 29 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.796ms | +0.8% |  | 2.689ms | 5.349ms | 29 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 204.70µs | -7.9% |  | 181.67µs | 356.74µs | 29 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.707ms | -8.8% |  | 1.515ms | 2.851ms | 29 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 185.148ms | -6.1% |  | 148.351ms | 312.966ms | 29 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.476ms | -7.1% |  | 7.645ms | 13.543ms | 29 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.20µs | -15.2% |  | 1.17µs | 2.32µs | 29 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.66µs | -36.7% |  | 5.35µs | 10.68µs | 29 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.55µs | -38.5% |  | 17.96µs | 48.04µs | 29 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | +0.2% |  | 3.92µs | 7.35µs | 29 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.60µs | -19.0% |  | 13.15µs | 24.21µs | 29 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.70µs | -0.1% |  | 40.55µs | 72.66µs | 29 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 201.84µs | -16.7% |  | 177.88µs | 344.23µs | 29 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.479ms | -6.3% |  | 3.218ms | 7.315ms | 29 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 27.198ms | -12.1% |  | 22.738ms | 48.410ms | 29 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 317.983ms | -15.0% |  | 285.637ms | 511.118ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 373.80µs | -3.3% |  | 243.52µs | 718.94µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 736.60µs | +4.9% |  | 398.17µs | 1.004ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.452ms | +3.8% |  | 1.926ms | 5.423ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 404.42µs | -8.1% |  | 260.90µs | 666.54µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.130ms | -3.5% |  | 681.43µs | 1.674ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 8.200ms | -45.2% |  | 6.798ms | 17.306ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 342.94µs | -11.8% |  | 254.45µs | 677.16µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 843.94µs | -5.9% |  | 538.98µs | 1.301ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.939ms | -25.0% |  | 3.913ms | 11.092ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 165.63µs | -14.3% |  | 115.66µs | 335.87µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 360.40µs | +0.2% |  | 226.47µs | 613.34µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.407ms | -4.3% |  | 1.502ms | 3.680ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.00µs | -5.1% |  | 8.86µs | 25.72µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.37µs | -7.6% |  | 18.99µs | 41.96µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 197.55µs | -2.1% |  | 131.49µs | 306.29µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 390.79µs | -3.2% |  | 283.86µs | 758.37µs | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 861.24µs | -7.9% |  | 526.91µs | 1.238ms | 29 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.030ms | -38.0% |  | 3.820ms | 10.929ms | 29 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 162.98µs | -3.8% |  | 139.67µs | 273.57µs | 29 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.480ms | -4.5% |  | 1.284ms | 2.358ms | 29 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 740.47µs | -4.4% |  | 640.97µs | 1.191ms | 29 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 178.39µs | -4.7% |  | 169.29µs | 320.51µs | 29 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.583ms | -5.4% |  | 1.481ms | 2.684ms | 29 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 807.42µs | -4.1% |  | 754.32µs | 1.366ms | 29 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 245.18µs | -1.2% |  | 180.11µs | 351.68µs | 29 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 17.126ms | -14.9% |  | 13.426ms | 27.431ms | 29 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 655.314ms | -5.1% |  | 372.567ms | 850.924ms | 29 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 131.63µs | -1.5% |  | 126.20µs | 241.50µs | 29 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.086ms | -1.5% |  | 1.036ms | 1.901ms | 29 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 549.75µs | -0.1% |  | 525.94µs | 976.37µs | 29 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 157.72µs | -6.3% |  | 98.24µs | 210.85µs | 29 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 754.31µs | -7.3% |  | 466.98µs | 988.93µs | 29 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 167.20µs | -9.2% |  | 112.60µs | 234.77µs | 29 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 772.92µs | -9.3% |  | 495.45µs | 1.022ms | 29 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.286ms | -5.7% |  | 1.937ms | 3.798ms | 29 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.288ms | -8.3% |  | 2.035ms | 3.808ms | 29 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.185ms | -8.8% |  | 1.871ms | 3.740ms | 29 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.156ms | -1.1% |  | 1.775ms | 3.817ms | 29 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.433ms | -10.5% |  | 1.169ms | 2.385ms | 29 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.129ms | -4.4% |  | 1.765ms | 3.512ms | 29 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.161ms | -3.0% |  | 1.686ms | 3.507ms | 29 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 217.61µs | -11.3% |  | 145.55µs | 305.20µs | 29 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.60µs | -0.1% |  | 79.61µs | 150.40µs | 29 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.123ms | -7.0% |  | 911.65µs | 1.825ms | 29 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.273ms | -7.0% |  | 943.48µs | 2.116ms | 29 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.353ms | -4.9% |  | 1.007ms | 2.186ms | 29 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.22µs | -3.4% |  | 28.60µs | 54.82µs | 29 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.20µs | -2.3% |  | 29.62µs | 55.03µs | 29 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 44.52µs | -24.4% |  | 40.73µs | 74.32µs | 29 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 962.33µs | -10.0% |  | 764.60µs | 1.600ms | 29 |

informational; points come from different runners of the same class, so read trends, not single deltas.
