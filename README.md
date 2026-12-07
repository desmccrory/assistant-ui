## aui-perf nightly record

_19 points · 2026-11-19T04:31:14.259Z to 2026-12-07T04:32:11.529Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 574.92µs | +28.0% |  | 449.05µs | 864.27µs | 19 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 831.70µs | +24.1% |  | 670.11µs | 1.217ms | 19 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 35.40µs | +15.0% |  | 30.77µs | 58.22µs | 19 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 388.31µs | +5.5% |  | 364.87µs | 666.48µs | 19 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 6.005ms | +5.9% |  | 5.673ms | 10.380ms | 19 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 166.26µs | +10.3% |  | 150.77µs | 284.42µs | 19 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.509ms | +7.6% |  | 1.402ms | 2.627ms | 19 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.960ms | +5.8% |  | 5.633ms | 10.360ms | 19 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.68µs | +23.3% |  | 5.41µs | 10.11µs | 19 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 56.16µs | +22.4% |  | 45.89µs | 86.00µs | 19 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 225.94µs | +33.5% |  | 169.27µs | 343.72µs | 19 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 70.08µs | +39.8% |  | 50.14µs | 140.38µs | 19 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 32.82µs | +30.9% |  | 25.08µs | 82.71µs | 19 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.63µs | +21.5% |  | 26.85µs | 83.70µs | 19 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 215.29µs | +39.4% |  | 154.44µs | 322.25µs | 19 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 48.32µs | +26.1% |  | 38.34µs | 77.43µs | 19 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 475.54µs | +15.0% |  | 413.60µs | 712.84µs | 19 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.56µs | +22.8% |  | 5.34µs | 10.45µs | 19 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 54.59µs | +14.6% |  | 47.64µs | 84.54µs | 19 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 449.03µs | +16.5% |  | 385.44µs | 762.23µs | 19 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.741ms | +12.0% |  | 3.339ms | 6.049ms | 19 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.806ms | +9.5% |  | 13.525ms | 24.004ms | 19 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 210.86µs | +6.2% |  | 198.52µs | 359.72µs | 19 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.040ms | +4.6% |  | 1.949ms | 3.455ms | 19 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.343ms | +3.5% |  | 8.019ms | 13.626ms | 19 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 224.71µs | +55.6% |  | 144.37µs | 296.34µs | 19 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.404ms | +34.4% |  | 1.045ms | 2.259ms | 19 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 44.41µs | +34.0% |  | 33.13µs | 70.66µs | 19 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 446.91µs | +29.4% |  | 345.37µs | 721.09µs | 19 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.386ms | +28.3% |  | 1.860ms | 3.843ms | 19 |
| external-message-conversion › core: external message tool results › 100 matches | 54.80µs | +38.1% |  | 39.67µs | 81.73µs | 19 |
| external-message-conversion › core: external message tool results › 1000 matches | 568.59µs | +44.0% |  | 394.88µs | 822.04µs | 19 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.038ms | +46.6% |  | 2.072ms | 4.273ms | 19 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.62µs | +36.9% |  | 20.91µs | 42.96µs | 19 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 276.96µs | +38.1% |  | 200.48µs | 416.18µs | 19 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.536ms | +44.3% |  | 1.064ms | 2.208ms | 19 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | +13.5% |  | 0.16µs | 0.29µs | 19 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | +18.6% |  | 0.26µs | 0.47µs | 19 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | +11.0% |  | 1.43µs | 2.47µs | 19 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.39µs | +0.6% |  | 0.38µs | 0.68µs | 19 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.31µs | +37.6% |  | 1.68µs | 3.51µs | 19 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.02µs | +36.0% |  | 14.72µs | 31.97µs | 19 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 115.80µs | +30.2% |  | 88.94µs | 150.94µs | 19 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 655.23µs | +51.7% |  | 431.86µs | 875.81µs | 19 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.973ms | +45.4% |  | 1.357ms | 2.944ms | 19 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 119.06µs | +21.9% |  | 97.64µs | 210.03µs | 19 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.589ms | +43.0% |  | 1.811ms | 3.866ms | 19 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 350.35µs | +43.2% |  | 244.73µs | 513.75µs | 19 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 520.56µs | +41.7% |  | 367.27µs | 723.77µs | 19 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.788ms | +62.2% |  | 3.568ms | 8.157ms | 19 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 486.09µs | +8.9% |  | 446.53µs | 959.53µs | 19 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 15.674ms | +54.2% |  | 10.165ms | 24.642ms | 19 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.423ms | +38.9% |  | 1.745ms | 3.956ms | 19 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.795ms | +33.3% |  | 1.347ms | 2.794ms | 19 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.005ms | +37.5% |  | 1.458ms | 3.170ms | 19 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.227ms | +35.9% |  | 1.639ms | 3.392ms | 19 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.648ms | +26.5% |  | 10.788ms | 21.869ms | 19 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.876ms | +17.4% |  | 12.668ms | 23.102ms | 19 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.139ms | +50.7% |  | 755.75µs | 1.617ms | 19 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.977ms | +39.7% |  | 1.415ms | 3.274ms | 19 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.831ms | +27.5% |  | 5.356ms | 10.349ms | 19 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.400ms | +20.8% |  | 1.159ms | 1.524ms | 19 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.456ms | +26.4% |  | 1.152ms | 1.993ms | 19 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.791ms | +41.0% |  | 2.689ms | 5.002ms | 19 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 219.00µs | +18.5% |  | 184.78µs | 356.74µs | 19 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.825ms | +18.0% |  | 1.546ms | 2.851ms | 19 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 190.165ms | +27.5% |  | 149.183ms | 312.966ms | 19 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.820ms | +9.9% |  | 7.645ms | 13.543ms | 19 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.40µs | +12.1% |  | 1.18µs | 2.32µs | 19 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.57µs | -0.1% |  | 5.40µs | 10.68µs | 19 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.28µs | +42.1% |  | 18.49µs | 48.04µs | 19 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.74µs | +3.9% |  | 4.56µs | 7.35µs | 19 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 17.55µs | +33.5% |  | 13.15µs | 24.21µs | 19 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 46.19µs | +13.9% |  | 40.55µs | 72.66µs | 19 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 206.16µs | +7.5% |  | 183.03µs | 344.23µs | 19 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.695ms | +45.9% |  | 3.218ms | 7.315ms | 19 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 28.914ms | +21.3% |  | 22.883ms | 48.410ms | 19 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 354.263ms | +4.4% |  | 290.236ms | 511.118ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 363.12µs | +44.0% |  | 252.22µs | 689.03µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 663.26µs | +57.4% |  | 421.34µs | 1.004ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.201ms | +66.2% |  | 1.926ms | 5.423ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 377.09µs | +44.5% |  | 260.90µs | 666.54µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.221ms | +61.3% |  | 757.01µs | 1.674ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 9.320ms | +30.2% |  | 7.157ms | 17.306ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 358.00µs | +40.7% |  | 254.45µs | 667.45µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 983.26µs | +82.4% |  | 538.98µs | 1.197ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.185ms | +37.6% |  | 4.495ms | 11.092ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 158.49µs | +37.0% |  | 115.66µs | 335.87µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 367.25µs | +43.1% |  | 256.62µs | 552.78µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.402ms | +37.3% |  | 1.749ms | 3.680ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.41µs | +24.6% |  | 9.16µs | 25.72µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 23.47µs | +20.5% |  | 19.49µs | 41.96µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 199.68µs | +51.9% |  | 131.49µs | 306.29µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 446.69µs | +52.0% |  | 293.92µs | 714.62µs | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 927.40µs | +75.7% |  | 527.96µs | 1.238ms | 19 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.160ms | +6.8% |  | 5.162ms | 10.929ms | 19 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 165.71µs | +18.6% |  | 139.67µs | 273.57µs | 19 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.493ms | +14.5% |  | 1.304ms | 2.358ms | 19 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 749.76µs | +17.0% |  | 640.97µs | 1.191ms | 19 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 184.66µs | +8.5% |  | 170.27µs | 320.51µs | 19 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.629ms | +10.0% |  | 1.481ms | 2.684ms | 19 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 820.55µs | +8.8% |  | 754.32µs | 1.366ms | 19 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 246.71µs | +37.0% |  | 180.11µs | 351.68µs | 19 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 18.576ms | +29.8% |  | 14.315ms | 27.431ms | 19 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 678.680ms | +76.9% |  | 383.751ms | 850.924ms | 19 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 133.02µs | +0.1% |  | 127.02µs | 241.50µs | 19 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.103ms | +4.2% |  | 1.036ms | 1.901ms | 19 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 558.27µs | -0.6% |  | 525.94µs | 976.37µs | 19 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 159.64µs | +58.9% |  | 100.49µs | 210.85µs | 19 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 758.87µs | +54.5% |  | 491.06µs | 988.93µs | 19 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 173.41µs | +52.0% |  | 114.06µs | 234.77µs | 19 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 794.44µs | +56.0% |  | 509.25µs | 1.022ms | 19 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.365ms | +21.3% |  | 1.950ms | 3.798ms | 19 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.404ms | +18.2% |  | 2.035ms | 3.808ms | 19 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.302ms | +23.1% |  | 1.871ms | 3.740ms | 19 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.191ms | +13.9% |  | 1.924ms | 3.817ms | 19 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.568ms | +33.8% |  | 1.171ms | 2.385ms | 19 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.245ms | +27.2% |  | 1.765ms | 3.512ms | 19 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.153ms | +27.7% |  | 1.686ms | 3.507ms | 19 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 230.31µs | +58.2% |  | 145.55µs | 305.20µs | 19 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 96.11µs | +20.7% |  | 79.61µs | 148.44µs | 19 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.163ms | +27.5% |  | 911.65µs | 1.825ms | 19 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.330ms | +41.0% |  | 943.48µs | 2.116ms | 19 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.391ms | +38.1% |  | 1.007ms | 2.180ms | 19 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 31.43µs | +9.9% |  | 28.60µs | 54.18µs | 19 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 34.18µs | +15.4% |  | 29.62µs | 54.71µs | 19 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 58.37µs | +41.5% |  | 41.25µs | 74.32µs | 19 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.050ms | +37.3% |  | 764.60µs | 1.600ms | 19 |

informational; points come from different runners of the same class, so read trends, not single deltas.
