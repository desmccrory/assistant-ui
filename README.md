## aui-perf nightly record

_37 points · 2026-11-19T04:31:14.259Z to 2026-12-25T04:29:36.890Z · latest runner: AMD EPYC 9V45 96-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 547.48µs | -36.1% | -1.1% | 442.84µs | 859.37µs | 31 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 823.24µs | -31.1% | +4.9% | 660.32µs | 1.217ms | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 38.92µs | -29.4% | +12.9% ⚠︎ | 30.77µs | 57.72µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 437.04µs | -31.2% | +16.7% ⚠︎ | 364.87µs | 649.58µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 6.904ms | -30.3% | +18.1% ⚠︎ | 5.646ms | 10.097ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 188.79µs | -30.5% | +18.9% ⚠︎ | 150.77µs | 284.42µs | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 1.716ms | -30.4% | +17.4% ⚠︎ | 1.380ms | 2.543ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 6.835ms | -30.1% | +16.9% ⚠︎ | 5.601ms | 9.982ms | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 6.55µs | -32.3% | +2.6% | 5.34µs | 9.67µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 54.63µs | -36.5% | +2.6% | 44.41µs | 86.12µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 213.05µs | -37.6% | +2.1% | 169.27µs | 343.72µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 74.11µs | -46.5% | +36.0% ⚠︎ | 50.14µs | 140.38µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 32.69µs | -58.7% | +8.6% | 24.39µs | 82.71µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 32.28µs | -59.8% | +2.2% | 25.83µs | 82.99µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 205.77µs | -34.1% | +3.4% | 150.23µs | 322.25µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 49.10µs | -34.0% | +5.1% | 38.34µs | 76.98µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 490.75µs | -26.0% | -0.5% | 372.31µs | 712.84µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 6.48µs | -33.4% | -0.4% | 5.14µs | 10.02µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 55.31µs | -31.4% | +7.7% | 42.71µs | 84.54µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 477.21µs | -34.9% | +7.9% | 370.14µs | 762.23µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 4.082ms | -31.8% | +9.9% | 3.290ms | 6.032ms | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 16.424ms | -30.6% | +13.8% ⚠︎ | 13.144ms | 24.004ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 247.33µs | -28.8% | +18.4% ⚠︎ | 193.34µs | 348.46µs | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.400ms | -26.8% | +17.7% ⚠︎ | 1.898ms | 3.320ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 9.492ms | -27.9% | +18.4% ⚠︎ | 7.366ms | 13.180ms | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 167.21µs | -38.8% | -22.8% ⚠︎ | 137.85µs | 296.34µs | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 977.47µs | -51.8% | -31.1% ⚠︎ | 804.68µs | 2.230ms | 31 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 40.18µs | -42.1% | -3.8% | 33.13µs | 70.66µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 424.42µs | -40.6% | +0.6% | 338.42µs | 721.09µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.307ms | -37.8% | +1.6% | 1.860ms | 3.782ms | 31 |
| external-message-conversion › core: external message tool results › 100 matches | 45.53µs | -43.8% | -14.3% ⚠︎ | 38.08µs | 81.73µs | 31 |
| external-message-conversion › core: external message tool results › 1000 matches | 469.57µs | -42.6% | -11.3% ⚠︎ | 391.37µs | 822.04µs | 31 |
| external-message-conversion › core: external message tool results › 5000 matches | 2.450ms | -43.0% | -13.2% ⚠︎ | 2.049ms | 4.305ms | 31 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 24.61µs | -40.9% | -9.8% | 20.24µs | 43.04µs | 31 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 237.45µs | -42.9% | -10.0% | 195.00µs | 425.06µs | 31 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.240ms | -43.1% | -12.4% ⚠︎ | 1.033ms | 2.250ms | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.18µs | -32.6% | +5.7% | 0.14µs | 0.29µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.32µs | -31.6% | +3.7% | 0.24µs | 0.47µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 1.79µs | -26.5% | +13.6% ⚠︎ | 1.43µs | 2.50µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.45µs | -32.3% | +15.5% ⚠︎ | 0.35µs | 0.68µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.06µs | -42.9% | -15.0% ⚠︎ | 1.65µs | 3.60µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 18.14µs | -44.5% | -8.2% | 14.72µs | 32.67µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 105.07µs | -29.0% | -8.1% | 85.95µs | 151.47µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 538.04µs | -36.4% | -17.0% ⚠︎ | 431.86µs | 875.81µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 1.651ms | -41.4% | -16.7% ⚠︎ | 1.336ms | 2.944ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 120.19µs | -41.8% | +1.0% | 97.07µs | 210.11µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.210ms | -41.9% | -13.0% ⚠︎ | 1.766ms | 3.866ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 310.22µs | -37.2% | -10.3% ⚠︎ | 244.73µs | 512.19µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 433.43µs | -40.0% | -15.8% ⚠︎ | 357.67µs | 730.26µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 4.661ms | -35.9% | -19.6% ⚠︎ | 3.523ms | 8.099ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 558.35µs | -40.1% | +15.0% ⚠︎ | 440.38µs | 974.02µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 12.799ms | -47.2% | -13.1% ⚠︎ | 10.165ms | 24.642ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.186ms | -41.3% | -7.1% | 1.739ms | 3.765ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.717ms | -37.3% | -4.1% | 1.347ms | 2.794ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 1.903ms | -38.0% | -4.4% | 1.458ms | 3.170ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.069ms | -38.3% | -7.1% | 1.639ms | 3.392ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 13.915ms | -36.4% | +3.2% | 10.788ms | 22.009ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 15.633ms | -32.4% | +6.8% | 12.382ms | 23.139ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.051ms | -29.5% | -7.3% | 755.75µs | 1.617ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 1.830ms | -42.5% | -5.8% | 1.415ms | 3.274ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 6.563ms | -35.0% | -1.1% | 5.241ms | 10.349ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.312ms | +11.0% | +4.6% | 1.151ms | 1.524ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.440ms | -25.4% | +1.8% | 1.152ms | 2.002ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.200ms | -10.3% | +11.1% ⚠︎ | 2.689ms | 5.349ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 226.50µs | -29.1% | +12.8% ⚠︎ | 181.67µs | 356.74µs | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 1.957ms | -24.2% | +20.4% ⚠︎ | 1.515ms | 2.845ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 181.135ms | -38.4% | -1.1% | 148.351ms | 302.040ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 9.735ms | -21.4% | +19.7% ⚠︎ | 7.645ms | 13.242ms | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.59µs | -28.3% | +33.9% ⚠︎ | 1.17µs | 2.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 7.04µs | -23.5% | +30.1% ⚠︎ | 5.35µs | 10.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 21.98µs | -44.5% | -15.5% ⚠︎ | 17.96µs | 45.54µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 5.56µs | -13.4% | +17.9% ⚠︎ | 3.92µs | 7.35µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 16.21µs | -20.3% | +4.4% | 13.15µs | 22.40µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 55.19µs | -11.7% | +20.4% ⚠︎ | 40.55µs | 72.66µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 242.72µs | -11.8% | +26.1% ⚠︎ | 177.88µs | 284.61µs | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.431ms | -35.7% | -0.8% | 3.218ms | 7.315ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 29.999ms | -34.4% | +11.7% ⚠︎ | 22.738ms | 48.410ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 409.458ms | -12.7% | +19.4% ⚠︎ | 285.637ms | 511.118ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 385.98µs | -39.4% | -0.8% | 243.52µs | 718.94µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 525.56µs | -40.2% | -23.2% ⚠︎ | 391.45µs | 1.004ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 2.794ms | -35.7% | -24.1% ⚠︎ | 1.926ms | 5.423ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 366.17µs | -39.2% | -7.0% | 260.90µs | 666.54µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 892.60µs | -40.3% | -29.9% ⚠︎ | 681.43µs | 1.671ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 14.297ms | -6.9% | +59.8% ⚠︎ | 6.798ms | 17.306ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 333.25µs | -42.6% | -21.9% ⚠︎ | 237.70µs | 677.16µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 643.01µs | -44.4% | -41.8% ⚠︎ | 486.86µs | 1.301ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.212ms | -13.0% | +19.5% ⚠︎ | 3.913ms | 11.092ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 170.17µs | -46.9% | +5.3% | 114.03µs | 335.87µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 350.93µs | -35.4% | -12.5% ⚠︎ | 226.47µs | 613.34µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.480ms | -31.2% | -13.2% ⚠︎ | 1.502ms | 3.680ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 11.54µs | -50.5% | +3.2% | 8.86µs | 24.71µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 23.03µs | -44.4% | +1.0% | 18.99µs | 41.96µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 168.22µs | -37.1% | -14.0% ⚠︎ | 131.49µs | 283.27µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 358.62µs | -49.6% | -20.2% ⚠︎ | 283.86µs | 758.37µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 639.83µs | -40.8% | -31.4% ⚠︎ | 507.78µs | 1.248ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.293ms | -30.2% | +24.8% ⚠︎ | 3.820ms | 10.490ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 173.36µs | -32.8% | +6.3% | 139.67µs | 269.08µs | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.542ms | -30.5% | +4.3% | 1.284ms | 2.274ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 790.35µs | -29.3% | +5.7% | 640.35µs | 1.146ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 209.83µs | -31.9% | +15.8% ⚠︎ | 169.29µs | 320.51µs | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 1.837ms | -27.7% | +16.4% ⚠︎ | 1.481ms | 2.608ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 933.17µs | -27.4% | +15.8% ⚠︎ | 754.32µs | 1.336ms | 31 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 219.20µs | -36.7% | -11.3% ⚠︎ | 180.11µs | 351.68µs | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 16.677ms | -36.4% | +1.0% | 13.426ms | 27.455ms | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 451.549ms | -32.2% | -30.9% ⚠︎ | 372.567ms | 825.528ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 156.19µs | -32.5% | +18.7% ⚠︎ | 126.20µs | 241.50µs | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.298ms | -29.3% | +20.4% ⚠︎ | 1.036ms | 1.877ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 664.62µs | -28.8% | +20.7% ⚠︎ | 525.94µs | 961.02µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 126.91µs | -39.5% | -14.4% ⚠︎ | 98.24µs | 211.23µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 582.15µs | -40.7% | -18.4% ⚠︎ | 466.98µs | 988.93µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 137.86µs | -40.4% | -11.5% ⚠︎ | 112.60µs | 234.77µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 602.90µs | -40.5% | -18.3% ⚠︎ | 495.45µs | 1.026ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.466ms | -30.4% | +8.3% | 1.937ms | 3.798ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.601ms | -26.8% | +11.7% ⚠︎ | 1.963ms | 3.808ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.441ms | -30.4% | +9.9% | 1.871ms | 3.740ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.417ms | -34.1% | +12.0% ⚠︎ | 1.775ms | 3.817ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.573ms | -29.3% | +12.0% ⚠︎ | 1.169ms | 2.385ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.331ms | -29.4% | +5.5% | 1.750ms | 3.460ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.329ms | -30.8% | +2.4% | 1.686ms | 3.489ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 192.74µs | -22.7% | +5.4% | 145.55µs | 258.27µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 98.29µs | -31.4% | +4.1% | 79.61µs | 150.40µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.194ms | -31.4% | +3.5% | 911.65µs | 1.812ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.175ms | -40.5% | -3.0% | 943.48µs | 2.062ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.261ms | -40.2% | -3.6% | 985.10µs | 2.186ms | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 33.90µs | -37.0% | +12.9% ⚠︎ | 27.88µs | 54.82µs | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 36.57µs | -32.0% | +12.4% ⚠︎ | 29.40µs | 55.03µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 49.16µs | -30.5% | +4.6% | 40.12µs | 74.32µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 963.05µs | -37.2% | -6.0% | 759.08µs | 1.568ms | 31 |

informational; points come from different runners of the same class, so read trends, not single deltas.
