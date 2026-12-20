## aui-perf nightly record

_32 points · 2026-11-19T04:31:14.259Z to 2026-12-20T04:27:48.924Z · latest runner: Intel(R) Xeon(R) 6975P-C · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 562.74µs | +3.2% | -34.9% ⚠︎ | 442.84µs | 859.37µs | 31 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 797.34µs | +3.0% | -34.0% ⚠︎ | 670.11µs | 1.217ms | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 35.67µs | +6.9% | -38.7% ⚠︎ | 30.77µs | 57.72µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 387.49µs | +5.6% | -41.9% ⚠︎ | 364.87µs | 649.58µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 5.887ms | +2.7% | -43.3% ⚠︎ | 5.646ms | 10.097ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 165.27µs | +5.4% | -41.5% ⚠︎ | 150.77µs | 284.42µs | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.470ms | +3.8% | -44.1% ⚠︎ | 1.402ms | 2.543ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 5.925ms | +3.5% | -42.8% ⚠︎ | 5.601ms | 9.982ms | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.45µs | +3.3% | -36.2% ⚠︎ | 5.34µs | 9.67µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 53.87µs | +2.7% | -35.4% ⚠︎ | 44.41µs | 86.00µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 212.14µs | +2.6% | -35.3% ⚠︎ | 169.27µs | 343.72µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 56.09µs | -0.6% | -47.8% ⚠︎ | 50.14µs | 140.38µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 30.66µs | +6.5% | -52.9% ⚠︎ | 24.39µs | 82.71µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.09µs | +2.5% | -49.4% ⚠︎ | 25.83µs | 83.70µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 201.61µs | +0.8% | -36.6% ⚠︎ | 150.23µs | 322.25µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 44.74µs | +0.5% | -42.2% ⚠︎ | 38.34µs | 74.78µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 487.12µs | +5.5% | -30.3% ⚠︎ | 372.31µs | 712.84µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.36µs | +4.5% | -39.1% ⚠︎ | 5.19µs | 10.02µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 55.45µs | +5.9% | -32.9% ⚠︎ | 42.71µs | 84.54µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 441.02µs | -0.3% | -39.8% ⚠︎ | 370.14µs | 762.23µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 3.706ms | +0.5% | -37.5% ⚠︎ | 3.290ms | 6.049ms | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 14.493ms | +1.5% | -38.1% ⚠︎ | 13.144ms | 24.004ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 208.35µs | +1.2% | -42.1% ⚠︎ | 193.34µs | 351.50µs | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.026ms | -0.8% | -41.4% ⚠︎ | 1.898ms | 3.320ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 8.014ms | -2.4% | -41.2% ⚠︎ | 7.366ms | 13.180ms | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 222.34µs | +8.4% | -22.5% ⚠︎ | 137.85µs | 296.34µs | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.314ms | -28.7% | -39.6% ⚠︎ | 804.68µs | 2.259ms | 31 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 42.96µs | +3.1% | -38.6% ⚠︎ | 33.13µs | 70.66µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 431.04µs | +3.7% | -39.3% ⚠︎ | 338.42µs | 721.09µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.326ms | +2.7% | -39.5% ⚠︎ | 1.860ms | 3.782ms | 31 |
| external-message-conversion › core: external message tool results › 100 matches | 54.62µs | +2.6% | -28.7% ⚠︎ | 38.08µs | 81.73µs | 31 |
| external-message-conversion › core: external message tool results › 1000 matches | 549.31µs | +4.0% | -29.7% ⚠︎ | 391.73µs | 822.04µs | 31 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.938ms | +4.1% | -31.3% ⚠︎ | 2.053ms | 4.300ms | 31 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 28.24µs | +2.6% | -29.9% ⚠︎ | 20.24µs | 42.96µs | 31 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 270.14µs | +4.9% | -31.8% ⚠︎ | 195.14µs | 420.72µs | 31 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.475ms | +5.4% | -32.8% ⚠︎ | 1.033ms | 2.218ms | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | +1.1% | -36.0% ⚠︎ | 0.15µs | 0.29µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.31µs | -1.2% | -34.8% ⚠︎ | 0.25µs | 0.47µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.58µs | -0.2% | -36.1% ⚠︎ | 1.43µs | 2.46µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.38µs | +1.5% | -44.2% ⚠︎ | 0.35µs | 0.68µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.31µs | +1.4% | -34.1% ⚠︎ | 1.65µs | 3.60µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 20.13µs | +2.8% | -34.2% ⚠︎ | 14.72µs | 32.67µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 115.75µs | +5.3% | -23.3% ⚠︎ | 85.95µs | 150.18µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 642.86µs | +4.1% | -24.2% ⚠︎ | 431.86µs | 875.81µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.972ms | +1.9% | -27.9% ⚠︎ | 1.352ms | 2.944ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 118.96µs | +0.1% | -36.1% ⚠︎ | 97.18µs | 210.11µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.585ms | +3.2% | -30.0% ⚠︎ | 1.766ms | 3.866ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 350.90µs | +4.2% | -31.7% ⚠︎ | 244.73µs | 512.19µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 519.54µs | +6.5% | -25.3% ⚠︎ | 357.67µs | 723.77µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.748ms | -0.4% | -21.8% ⚠︎ | 3.523ms | 8.157ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 485.10µs | +0.5% | -39.2% ⚠︎ | 440.63µs | 974.02µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 14.804ms | +3.6% | -37.4% ⚠︎ | 10.165ms | 24.642ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.355ms | +3.8% | -40.5% ⚠︎ | 1.739ms | 3.765ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.777ms | +0.6% | -34.2% ⚠︎ | 1.347ms | 2.794ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.974ms | -0.3% | -33.1% ⚠︎ | 1.458ms | 3.170ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.210ms | +0.6% | -31.3% ⚠︎ | 1.639ms | 3.392ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.431ms | +0.4% | -34.7% ⚠︎ | 10.788ms | 21.962ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 14.726ms | +1.0% | -32.1% ⚠︎ | 12.382ms | 23.139ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.134ms | -0.7% | -22.6% ⚠︎ | 755.75µs | 1.617ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.920ms | +2.3% | -36.9% ⚠︎ | 1.415ms | 3.274ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.639ms | +3.3% | -34.3% ⚠︎ | 5.241ms | 10.349ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.368ms | -4.6% | +15.3% ⚠︎ | 1.151ms | 1.524ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.409ms | +1.2% | -27.0% ⚠︎ | 1.152ms | 2.002ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 3.817ms | -3.2% | -17.8% ⚠︎ | 2.689ms | 5.349ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 205.54µs | +10.4% | -40.6% ⚠︎ | 181.67µs | 356.74µs | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.733ms | +12.4% | -39.2% ⚠︎ | 1.515ms | 2.845ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 184.218ms | -0.4% | -41.1% ⚠︎ | 148.351ms | 302.040ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 8.357ms | +8.3% | -38.3% ⚠︎ | 7.645ms | 13.242ms | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.24µs | +4.0% | -46.4% ⚠︎ | 1.17µs | 2.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 5.66µs | +2.5% | -47.0% ⚠︎ | 5.35µs | 10.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 26.82µs | +0.8% | -44.2% ⚠︎ | 17.96µs | 45.54µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 4.71µs | +0.1% | -21.3% ⚠︎ | 3.92µs | 7.35µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 15.78µs | +2.0% | -34.8% ⚠︎ | 13.15µs | 22.02µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 45.90µs | -0.0% | -20.6% ⚠︎ | 40.55µs | 72.66µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 195.87µs | -1.7% | -43.1% ⚠︎ | 177.88µs | 284.91µs | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.475ms | +4.2% | -30.4% ⚠︎ | 3.218ms | 7.315ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 27.055ms | +9.5% | -32.6% ⚠︎ | 22.738ms | 48.410ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 328.521ms | +2.9% | -24.6% ⚠︎ | 285.637ms | 511.118ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 362.81µs | -0.8% | -42.1% ⚠︎ | 243.52µs | 718.94µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 649.90µs | -1.1% | -30.5% ⚠︎ | 398.17µs | 1.004ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.918ms | -3.9% | -37.3% ⚠︎ | 1.926ms | 5.423ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 345.58µs | -9.4% | -42.9% ⚠︎ | 260.90µs | 666.54µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.219ms | +5.6% | -27.2% ⚠︎ | 681.43µs | 1.671ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 7.896ms | -0.5% | -48.3% ⚠︎ | 6.798ms | 17.306ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 350.08µs | +15.4% | -47.5% ⚠︎ | 254.45µs | 677.16µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 891.33µs | +2.2% | -25.5% ⚠︎ | 538.98µs | 1.301ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 5.513ms | +2.5% | -44.3% ⚠︎ | 3.913ms | 11.092ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 147.46µs | -1.1% | -55.1% ⚠︎ | 115.66µs | 335.87µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 363.16µs | +1.2% | -32.3% ⚠︎ | 226.47µs | 613.34µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.443ms | +5.8% | -28.0% ⚠︎ | 1.502ms | 3.680ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.10µs | +3.7% | -44.3% ⚠︎ | 8.86µs | 25.72µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 22.60µs | +1.8% | -34.6% ⚠︎ | 18.99µs | 41.96µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 197.96µs | +1.9% | -35.4% ⚠︎ | 131.49µs | 278.83µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 418.17µs | +6.2% | -38.5% ⚠︎ | 283.86µs | 758.37µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 853.53µs | -7.5% | -31.0% ⚠︎ | 526.91µs | 1.206ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 5.837ms | +4.4% | -46.6% ⚠︎ | 3.820ms | 10.490ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 164.67µs | +6.1% | -39.8% ⚠︎ | 139.67µs | 269.08µs | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.497ms | +5.8% | -36.5% ⚠︎ | 1.284ms | 2.274ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 756.36µs | +5.0% | -36.5% ⚠︎ | 640.97µs | 1.146ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 178.75µs | +4.0% | -43.7% ⚠︎ | 169.29µs | 320.51µs | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.609ms | +6.5% | -40.0% ⚠︎ | 1.481ms | 2.608ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 817.77µs | +6.0% | -40.1% ⚠︎ | 754.32µs | 1.336ms | 31 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 246.67µs | +2.7% | -27.9% ⚠︎ | 180.11µs | 351.68µs | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 17.068ms | +3.4% | -34.1% ⚠︎ | 13.426ms | 27.431ms | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 667.471ms | +5.7% | -17.7% ⚠︎ | 372.567ms | 850.924ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 132.50µs | +4.8% | -43.3% ⚠︎ | 126.20µs | 241.50µs | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.070ms | +2.3% | -43.7% ⚠︎ | 1.036ms | 1.877ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 549.51µs | +4.1% | -43.7% ⚠︎ | 525.94µs | 961.02µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 163.19µs | +13.0% | -19.7% ⚠︎ | 98.24µs | 210.85µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 762.97µs | +8.7% | -21.1% ⚠︎ | 466.98µs | 988.93µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 171.38µs | +10.7% | -23.7% ⚠︎ | 112.60µs | 234.77µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 803.34µs | +10.1% | -20.1% ⚠︎ | 495.45µs | 1.022ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.930ms | +30.1% | -21.1% ⚠︎ | 1.937ms | 3.798ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.920ms | +27.6% | -21.4% ⚠︎ | 2.035ms | 3.808ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.895ms | +31.2% | -21.7% ⚠︎ | 1.871ms | 3.740ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.180ms | +1.2% | -41.3% ⚠︎ | 1.775ms | 3.817ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.160ms | +51.5% | -8.1% | 1.169ms | 2.385ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.122ms | -1.5% | -39.6% ⚠︎ | 1.765ms | 3.460ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.126ms | +1.4% | -39.4% ⚠︎ | 1.686ms | 3.489ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 244.19µs | +8.2% | -20.0% ⚠︎ | 145.55µs | 258.27µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 95.04µs | -0.1% | -19.7% ⚠︎ | 79.61µs | 150.40µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.108ms | -3.0% | -39.3% ⚠︎ | 911.65µs | 1.812ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.263ms | +4.6% | -40.3% ⚠︎ | 943.48µs | 2.062ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.343ms | +2.9% | -37.9% ⚠︎ | 1.007ms | 2.186ms | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 30.77µs | +3.2% | -34.8% ⚠︎ | 28.60µs | 54.82µs | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 33.65µs | +4.9% | -31.9% ⚠︎ | 29.62µs | 55.03µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 50.02µs | +10.7% | -30.9% ⚠︎ | 40.73µs | 74.32µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.061ms | +2.1% | -33.7% ⚠︎ | 764.60µs | 1.568ms | 31 |

informational; points come from different runners of the same class, so read trends, not single deltas.
