## aui-perf nightly record

_34 points · 2026-11-19T04:31:14.259Z to 2026-12-22T04:27:59.862Z · latest runner: AMD EPYC 9V45 96-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 446.70µs | -16.6% | -33.5% ⚠︎ | 442.84µs | 859.37µs | 31 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 660.32µs | -13.0% | -32.4% ⚠︎ | 660.32µs | 1.217ms | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 32.69µs | +3.2% | -25.9% ⚠︎ | 30.77µs | 57.72µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 366.50µs | +0.0% | -28.4% ⚠︎ | 364.87µs | 649.58µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.782ms | +0.9% | -27.3% ⚠︎ | 5.646ms | 10.097ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 152.57µs | -1.0% | -28.9% ⚠︎ | 150.77µs | 284.42µs | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.380ms | -2.4% | -31.5% ⚠︎ | 1.380ms | 2.543ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.602ms | -1.3% | -28.6% ⚠︎ | 5.601ms | 9.982ms | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 5.36µs | -14.8% | -33.2% ⚠︎ | 5.34µs | 9.67µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 45.49µs | -13.3% | -31.8% ⚠︎ | 44.41µs | 86.00µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 171.32µs | -17.3% | -34.4% ⚠︎ | 169.27µs | 343.72µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 51.69µs | -4.1% | -35.5% ⚠︎ | 50.14µs | 140.38µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 26.20µs | -11.7% | -37.8% ⚠︎ | 24.39µs | 82.71µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 27.14µs | -11.9% | -34.9% ⚠︎ | 25.83µs | 83.70µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 156.13µs | -17.1% | -35.9% ⚠︎ | 150.23µs | 322.25µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 39.38µs | -8.2% | -25.1% ⚠︎ | 38.34µs | 74.78µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 419.96µs | -9.5% | -19.9% ⚠︎ | 372.31µs | 712.84µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 5.14µs | -14.7% | -31.0% ⚠︎ | 5.14µs | 10.02µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 46.12µs | -12.3% | -23.9% ⚠︎ | 42.71µs | 84.54µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 378.54µs | -11.4% | -35.2% ⚠︎ | 370.14µs | 762.23µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.425ms | -5.5% | -31.2% ⚠︎ | 3.290ms | 6.049ms | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 13.349ms | -5.5% | -32.0% ⚠︎ | 13.144ms | 24.004ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 193.67µs | -4.4% | -32.1% ⚠︎ | 193.34µs | 351.50µs | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 1.909ms | -4.4% | -30.7% ⚠︎ | 1.898ms | 3.320ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 7.511ms | -2.4% | -30.9% ⚠︎ | 7.366ms | 13.180ms | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 143.50µs | -27.3% | -33.8% ⚠︎ | 137.85µs | 296.34µs | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 826.20µs | -34.5% | -40.5% ⚠︎ | 804.68µs | 2.259ms | 31 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 33.46µs | -19.7% | -33.2% ⚠︎ | 33.13µs | 70.66µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 345.39µs | -16.6% | -31.7% ⚠︎ | 338.42µs | 721.09µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 1.871ms | -15.8% | -30.4% ⚠︎ | 1.860ms | 3.782ms | 31 |
| external-message-conversion › core: external message tool results › 100 matches | 38.74µs | -27.0% | -35.1% ⚠︎ | 38.08µs | 81.73µs | 31 |
| external-message-conversion › core: external message tool results › 1000 matches | 391.37µs | -24.8% | -34.9% ⚠︎ | 391.37µs | 822.04µs | 31 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.049ms | -25.5% | -34.9% ⚠︎ | 2.049ms | 4.300ms | 31 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 20.50µs | -23.6% | -34.2% ⚠︎ | 20.24µs | 42.96µs | 31 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 195.00µs | -24.1% | -34.2% ⚠︎ | 195.00µs | 420.72µs | 31 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.043ms | -24.5% | -35.7% ⚠︎ | 1.033ms | 2.218ms | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.14µs | -12.4% | -32.4% ⚠︎ | 0.14µs | 0.29µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.24µs | -18.9% | -34.2% ⚠︎ | 0.24µs | 0.47µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.45µs | -8.0% | -31.0% ⚠︎ | 1.43µs | 2.46µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.36µs | -3.4% | -24.2% ⚠︎ | 0.35µs | 0.68µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 1.67µs | -24.8% | -31.8% ⚠︎ | 1.65µs | 3.60µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 14.89µs | -25.3% | -33.8% ⚠︎ | 14.72µs | 32.67µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 88.61µs | -20.1% | -20.3% ⚠︎ | 85.95µs | 150.18µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 446.82µs | -24.7% | -25.3% ⚠︎ | 431.86µs | 875.81µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.336ms | -31.2% | -36.9% ⚠︎ | 1.336ms | 2.944ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 97.07µs | -18.1% | -39.7% ⚠︎ | 97.07µs | 210.11µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 1.800ms | -28.7% | -34.5% ⚠︎ | 1.766ms | 3.866ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 251.19µs | -24.7% | -29.4% ⚠︎ | 244.73µs | 512.19µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 362.72µs | -24.8% | -27.3% ⚠︎ | 357.67µs | 723.77µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 3.765ms | -35.1% | -33.3% ⚠︎ | 3.523ms | 8.157ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 440.38µs | -8.6% | -42.1% ⚠︎ | 440.38µs | 974.02µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 10.367ms | -26.8% | -36.2% ⚠︎ | 10.165ms | 24.642ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 1.766ms | -21.7% | -35.2% ⚠︎ | 1.739ms | 3.765ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.404ms | -19.3% | -27.3% ⚠︎ | 1.347ms | 2.794ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.525ms | -21.5% | -33.8% ⚠︎ | 1.458ms | 3.170ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 1.655ms | -24.8% | -33.5% ⚠︎ | 1.639ms | 3.392ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 11.103ms | -16.3% | -34.5% ⚠︎ | 10.788ms | 21.962ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 12.543ms | -14.6% | -30.3% ⚠︎ | 12.382ms | 23.139ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 815.10µs | -26.7% | -20.5% ⚠︎ | 755.75µs | 1.617ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.530ms | -17.7% | -27.8% ⚠︎ | 1.415ms | 3.274ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.243ms | -1.0% | -16.1% ⚠︎ | 5.241ms | 10.349ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.206ms | -14.0% | -17.8% ⚠︎ | 1.151ms | 1.524ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.287ms | -6.8% | -9.5% | 1.152ms | 2.002ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.251ms | -15.6% | -22.1% ⚠︎ | 2.689ms | 5.349ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 187.53µs | +3.2% | -25.9% ⚠︎ | 181.67µs | 356.74µs | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.619ms | +6.8% | -22.5% ⚠︎ | 1.515ms | 2.845ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 157.736ms | -12.5% | -25.5% ⚠︎ | 148.351ms | 302.040ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 7.968ms | +3.4% | -23.1% ⚠︎ | 7.645ms | 13.242ms | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.25µs | +6.8% | -30.1% ⚠︎ | 1.17µs | 2.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.88µs | +9.9% | -33.9% ⚠︎ | 5.35µs | 10.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 19.43µs | -23.6% | -44.4% ⚠︎ | 17.96µs | 45.54µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.55µs | -2.9% | -37.9% ⚠︎ | 3.92µs | 7.35µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 13.40µs | -13.4% | -31.0% ⚠︎ | 13.15µs | 22.02µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 44.37µs | -2.9% | -30.2% ⚠︎ | 40.55µs | 72.66µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 189.11µs | -2.6% | -19.4% ⚠︎ | 177.88µs | 284.91µs | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 3.611ms | -9.3% | -20.1% ⚠︎ | 3.218ms | 7.315ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 28.437ms | +23.5% | -4.5% | 22.738ms | 48.410ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 340.448ms | +19.2% | -9.6% | 285.637ms | 511.118ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 247.96µs | -36.3% | -42.8% ⚠︎ | 243.52µs | 718.94µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 391.45µs | -38.7% | -43.2% ⚠︎ | 391.45µs | 1.004ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.525ms | -6.4% | -24.4% ⚠︎ | 1.926ms | 5.423ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 266.98µs | -21.5% | -43.0% ⚠︎ | 260.90µs | 666.54µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 777.00µs | -29.2% | -28.0% ⚠︎ | 681.43µs | 1.671ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 13.187ms | +68.1% | +26.2% ⚠︎ | 6.798ms | 17.306ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 237.70µs | -28.5% | -41.7% ⚠︎ | 237.70µs | 677.16µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 486.86µs | -47.0% | -37.7% ⚠︎ | 486.86µs | 1.301ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 8.147ms | +59.0% | +30.6% ⚠︎ | 3.913ms | 11.092ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 114.03µs | -21.3% | -54.7% ⚠︎ | 114.03µs | 335.87µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 228.04µs | -36.0% | -43.1% ⚠︎ | 226.47µs | 613.34µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 1.585ms | -32.8% | -31.9% ⚠︎ | 1.502ms | 3.680ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 9.15µs | -14.6% | -27.4% ⚠︎ | 8.86µs | 25.72µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 19.14µs | -13.5% | -27.2% ⚠︎ | 18.99µs | 41.96µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 139.93µs | -28.7% | -28.5% ⚠︎ | 131.49µs | 278.83µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 290.49µs | -26.7% | -33.8% ⚠︎ | 283.86µs | 758.37µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 507.78µs | -38.8% | -37.3% ⚠︎ | 507.78µs | 1.206ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 6.774ms | +25.9% | +15.1% ⚠︎ | 3.820ms | 10.490ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 142.40µs | -5.9% | -27.7% ⚠︎ | 139.67µs | 269.08µs | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.287ms | -5.8% | -27.7% ⚠︎ | 1.284ms | 2.274ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 640.35µs | -9.0% | -28.6% ⚠︎ | 640.35µs | 1.146ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 170.88µs | -1.9% | -28.2% ⚠︎ | 169.29µs | 320.51µs | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.504ms | +0.2% | -28.3% ⚠︎ | 1.481ms | 2.608ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 761.26µs | -0.7% | -28.1% ⚠︎ | 754.32µs | 1.336ms | 31 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 182.05µs | -24.5% | -31.5% ⚠︎ | 180.11µs | 351.68µs | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 14.544ms | -11.6% | -28.9% ⚠︎ | 13.426ms | 27.431ms | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 390.984ms | -37.0% | -15.4% ⚠︎ | 372.567ms | 850.924ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 131.34µs | +3.5% | -28.8% ⚠︎ | 126.20µs | 241.50µs | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.108ms | +5.3% | -28.3% ⚠︎ | 1.036ms | 1.877ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 546.95µs | +2.1% | -30.4% ⚠︎ | 525.94µs | 961.02µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 102.65µs | -27.3% | -36.8% ⚠︎ | 98.24µs | 210.85µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 478.67µs | -30.3% | -37.2% ⚠︎ | 466.98µs | 988.93µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 113.25µs | -25.9% | -36.3% ⚠︎ | 112.60µs | 234.77µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 506.31µs | -28.3% | -36.1% ⚠︎ | 495.45µs | 1.022ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 1.961ms | -10.6% | -25.2% ⚠︎ | 1.937ms | 3.798ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 1.963ms | -11.0% | -26.5% ⚠︎ | 1.963ms | 3.808ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 1.904ms | -10.1% | -26.9% ⚠︎ | 1.871ms | 3.740ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 1.872ms | -11.5% | -29.4% ⚠︎ | 1.775ms | 3.817ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.178ms | -15.8% | -29.7% ⚠︎ | 1.169ms | 2.385ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 1.750ms | -16.9% | -29.8% ⚠︎ | 1.750ms | 3.460ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 1.692ms | -18.0% | -31.9% ⚠︎ | 1.686ms | 3.489ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 153.77µs | -13.3% | -21.0% ⚠︎ | 145.55µs | 258.27µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 79.77µs | -16.0% | -26.3% ⚠︎ | 79.61µs | 150.40µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 941.42µs | -14.9% | -29.1% ⚠︎ | 911.65µs | 1.812ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 947.47µs | -20.9% | -34.6% ⚠︎ | 943.48µs | 2.062ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 985.10µs | -22.5% | -35.5% ⚠︎ | 985.10µs | 2.186ms | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 27.88µs | -6.8% | -25.6% ⚠︎ | 27.88µs | 54.82µs | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 29.40µs | -8.2% | -26.5% ⚠︎ | 29.40µs | 55.03µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 40.12µs | -6.9% | -24.7% ⚠︎ | 40.12µs | 74.32µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 759.08µs | -26.2% | -33.9% ⚠︎ | 759.08µs | 1.568ms | 31 |

informational; points come from different runners of the same class, so read trends, not single deltas.
