## aui-perf nightly record

_38 points · 2026-11-19T04:31:14.259Z to 2026-12-26T04:29:29.496Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 854.98µs | +22.6% | +57.8% ⚠︎ | 442.84µs | 859.37µs | 31 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.206ms | +17.2% | +57.2% ⚠︎ | 660.32µs | 1.217ms | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 56.39µs | +15.8% | +56.0% ⚠︎ | 30.77µs | 57.72µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 639.82µs | +12.4% | +71.6% ⚠︎ | 364.87µs | 649.58µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.949ms | +10.1% | +70.6% ⚠︎ | 5.646ms | 10.097ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 281.79µs | +13.4% | +81.4% ⚠︎ | 150.77µs | 284.42µs | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.521ms | +8.8% | +76.6% ⚠︎ | 1.380ms | 2.543ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.886ms | +13.3% | +72.6% ⚠︎ | 5.601ms | 9.982ms | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.68µs | +16.3% | +56.3% ⚠︎ | 5.34µs | 9.68µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 85.74µs | +24.9% | +64.0% ⚠︎ | 44.41µs | 86.12µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 342.37µs | +28.2% | +64.4% ⚠︎ | 169.27µs | 343.72µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 137.92µs | +69.4% | +146.9% ⚠︎ | 50.14µs | 140.38µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 81.10µs | +92.8% | +171.3% ⚠︎ | 24.39µs | 82.71µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 82.41µs | +103.9% | +162.7% ⚠︎ | 25.83µs | 82.99µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 311.28µs | +9.3% | +50.4% ⚠︎ | 150.23µs | 322.25µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 74.76µs | +10.2% | +68.2% ⚠︎ | 38.34µs | 76.98µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 684.21µs | +12.8% | +42.4% ⚠︎ | 372.31µs | 712.84µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 10.12µs | +15.6% | +66.2% ⚠︎ | 5.14µs | 10.12µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 83.08µs | +21.6% | +61.3% ⚠︎ | 42.71µs | 84.54µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 756.56µs | +24.8% | +75.7% ⚠︎ | 370.14µs | 762.23µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 6.056ms | +23.6% | +66.6% ⚠︎ | 3.290ms | 6.056ms | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 24.187ms | +27.2% | +70.6% ⚠︎ | 13.144ms | 24.187ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 356.31µs | +28.1% | +74.9% ⚠︎ | 193.34µs | 356.31µs | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.382ms | +22.9% | +72.1% ⚠︎ | 1.898ms | 3.382ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 13.424ms | +26.0% | +67.1% ⚠︎ | 7.366ms | 13.424ms | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 273.83µs | +11.5% | +31.4% ⚠︎ | 137.85µs | 296.34µs | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.070ms | +7.4% | +62.2% ⚠︎ | 804.68µs | 2.230ms | 31 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 68.70µs | +14.9% | +65.1% ⚠︎ | 33.13µs | 70.66µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 697.58µs | +16.3% | +67.9% ⚠︎ | 338.42µs | 721.09µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.669ms | +19.6% | +64.2% ⚠︎ | 1.860ms | 3.782ms | 31 |
| external-message-conversion › core: external message tool results › 100 matches | 79.67µs | +15.6% | +51.5% ⚠︎ | 38.08µs | 81.73µs | 31 |
| external-message-conversion › core: external message tool results › 1000 matches | 811.01µs | +16.1% | +53.9% ⚠︎ | 391.37µs | 822.04µs | 31 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.220ms | +15.8% | +52.3% ⚠︎ | 2.049ms | 4.305ms | 31 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.64µs | +15.7% | +53.4% ⚠︎ | 20.24µs | 43.04µs | 31 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 414.26µs | +18.7% | +63.5% ⚠︎ | 195.00µs | 425.06µs | 31 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.214ms | +20.6% | +61.8% ⚠︎ | 1.033ms | 2.250ms | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs | +26.6% | +62.1% ⚠︎ | 0.14µs | 0.29µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.47µs | +22.2% | +53.9% ⚠︎ | 0.24µs | 0.47µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.44µs | +15.2% | +54.3% ⚠︎ | 1.43µs | 2.50µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.69µs | +31.4% | +80.7% ⚠︎ | 0.35µs | 0.69µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.50µs | +20.5% | +56.7% ⚠︎ | 1.65µs | 3.60µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 31.24µs | +20.6% | +55.9% ⚠︎ | 14.72µs | 32.67µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 150.00µs | +4.7% | +33.4% ⚠︎ | 85.95µs | 151.47µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 856.24µs | +2.3% | +33.7% ⚠︎ | 431.86µs | 875.81µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.814ms | +2.0% | +43.3% ⚠︎ | 1.336ms | 2.944ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.63µs | -1.7% | +74.2% ⚠︎ | 97.07µs | 210.11µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.660ms | +2.5% | +45.0% ⚠︎ | 1.766ms | 3.866ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 510.96µs | +14.3% | +49.6% ⚠︎ | 244.73µs | 512.19µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 711.81µs | +10.1% | +40.5% ⚠︎ | 357.67µs | 730.26µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.314ms | -9.7% | +25.6% ⚠︎ | 3.523ms | 8.099ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 933.74µs | -4.1% | +93.5% ⚠︎ | 440.38µs | 974.02µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.855ms | +28.1% | +69.5% ⚠︎ | 10.165ms | 24.855ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.574ms | +12.0% | +54.8% ⚠︎ | 1.739ms | 3.765ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.757ms | +13.5% | +55.2% ⚠︎ | 1.347ms | 2.794ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.030ms | +10.1% | +53.7% ⚠︎ | 1.458ms | 3.170ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.312ms | +10.1% | +51.5% ⚠︎ | 1.639ms | 3.392ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.295ms | +12.6% | +58.6% ⚠︎ | 10.788ms | 22.009ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.858ms | +15.5% | +55.9% ⚠︎ | 12.382ms | 23.139ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.490ms | -0.9% | +34.6% ⚠︎ | 755.75µs | 1.617ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.118ms | +9.0% | +68.7% ⚠︎ | 1.415ms | 3.274ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 10.182ms | +16.2% | +61.3% ⚠︎ | 5.241ms | 10.349ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.196ms | -4.0% | -21.5% ⚠︎ | 1.151ms | 1.475ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.940ms | +9.9% | +39.1% ⚠︎ | 1.152ms | 2.002ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.375ms | -6.4% | +36.4% ⚠︎ | 2.689ms | 5.349ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 326.28µs | +13.8% | +65.6% ⚠︎ | 181.67µs | 356.74µs | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.705ms | +11.2% | +67.4% ⚠︎ | 1.515ms | 2.845ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 297.537ms | +19.8% | +63.6% ⚠︎ | 148.351ms | 302.040ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.995ms | +11.7% | +65.2% ⚠︎ | 7.645ms | 13.242ms | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.28µs | +15.3% | +93.0% ⚠︎ | 1.17µs | 2.28µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.70µs | +30.3% | +79.3% ⚠︎ | 5.35µs | 10.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 38.97µs | +9.9% | +54.1% ⚠︎ | 17.96µs | 45.54µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.41µs | -3.8% | +36.5% ⚠︎ | 3.92µs | 7.35µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.63µs | -2.2% | +34.4% ⚠︎ | 13.15µs | 22.40µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.78µs | -2.6% | +37.0% ⚠︎ | 40.55µs | 72.66µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 268.39µs | +26.1% | +46.6% ⚠︎ | 177.88µs | 284.61µs | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 7.272ms | +27.4% | +84.5% ⚠︎ | 3.218ms | 7.315ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 46.760ms | +45.3% | +104.3% ⚠︎ | 22.738ms | 48.410ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 487.259ms | +31.9% | +60.6% ⚠︎ | 285.637ms | 511.118ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 627.84µs | +39.1% | +90.7% ⚠︎ | 243.52µs | 718.94µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 914.13µs | +11.9% | +43.8% ⚠︎ | 391.45µs | 1.004ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.933ms | +28.9% | +78.6% ⚠︎ | 1.926ms | 5.423ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 608.72µs | +42.7% | +80.9% ⚠︎ | 260.90µs | 666.54µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.425ms | +5.4% | +21.4% ⚠︎ | 681.43µs | 1.671ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 17.572ms | +82.3% | +118.7% ⚠︎ | 6.798ms | 17.572ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 634.02µs | +59.6% | +103.7% ⚠︎ | 237.70µs | 677.16µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.080ms | +0.5% | +24.8% ⚠︎ | 486.86µs | 1.301ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 10.917ms | +56.6% | +108.3% ⚠︎ | 3.913ms | 11.092ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 310.88µs | +47.1% | +114.3% ⚠︎ | 114.03µs | 335.87µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 547.50µs | +30.9% | +52.2% ⚠︎ | 226.47µs | 613.34µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.361ms | +13.9% | +28.7% ⚠︎ | 1.502ms | 3.680ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 24.63µs | +74.6% | +125.4% ⚠︎ | 8.86µs | 24.71µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 40.53µs | +40.6% | +83.6% ⚠︎ | 18.99µs | 41.96µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 275.09µs | +11.6% | +49.7% ⚠︎ | 131.49µs | 283.27µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 714.93µs | +36.2% | +65.4% ⚠︎ | 283.86µs | 758.37µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.103ms | +8.4% | +26.6% ⚠︎ | 507.78µs | 1.248ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 10.007ms | +49.9% | +93.9% ⚠︎ | 3.820ms | 10.490ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 262.75µs | +17.8% | +68.3% ⚠︎ | 139.67µs | 269.08µs | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.235ms | +11.2% | +54.4% ⚠︎ | 1.284ms | 2.274ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.137ms | +12.0% | +56.9% ⚠︎ | 640.35µs | 1.146ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 322.21µs | +26.5% | +83.8% ⚠︎ | 169.29µs | 322.21µs | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.605ms | +13.7% | +71.1% ⚠︎ | 1.481ms | 2.608ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.328ms | +14.3% | +69.4% ⚠︎ | 754.32µs | 1.336ms | 31 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 349.62µs | +7.1% | +42.4% ⚠︎ | 180.11µs | 351.68µs | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.780ms | +21.9% | +62.6% ⚠︎ | 13.426ms | 27.455ms | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 677.922ms | -17.9% | +10.1% ⚠︎ | 372.567ms | 825.528ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 239.58µs | +26.9% | +88.3% ⚠︎ | 126.20µs | 241.50µs | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.887ms | +24.6% | +79.3% ⚠︎ | 1.036ms | 1.887ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 963.16µs | +21.1% | +80.2% ⚠︎ | 525.94µs | 963.16µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 211.86µs | +10.5% | +45.6% ⚠︎ | 98.24µs | 211.86µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 982.33µs | +9.5% | +36.7% ⚠︎ | 466.98µs | 988.93µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 233.41µs | +12.2% | +49.1% ⚠︎ | 112.60µs | 234.77µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.022ms | +10.2% | +42.7% ⚠︎ | 495.45µs | 1.026ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.602ms | +18.3% | +59.7% ⚠︎ | 1.937ms | 3.798ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.612ms | +18.2% | +57.9% ⚠︎ | 1.963ms | 3.808ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.563ms | +20.5% | +60.4% ⚠︎ | 1.871ms | 3.740ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.756ms | +21.2% | +74.7% ⚠︎ | 1.775ms | 3.817ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.216ms | +12.3% | +54.6% ⚠︎ | 1.169ms | 2.385ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.409ms | +23.6% | +57.8% ⚠︎ | 1.750ms | 3.460ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.377ms | +20.5% | +55.0% ⚠︎ | 1.686ms | 3.489ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 241.82µs | +9.4% | +45.1% ⚠︎ | 145.55µs | 258.27µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 151.47µs | +30.1% | +58.3% ⚠︎ | 79.61µs | 151.47µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.785ms | +19.7% | +61.1% ⚠︎ | 911.65µs | 1.812ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 2.011ms | +13.4% | +69.7% ⚠︎ | 943.48µs | 2.062ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.086ms | +13.0% | +61.3% ⚠︎ | 985.10µs | 2.186ms | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 53.96µs | +23.0% | +81.6% ⚠︎ | 27.88µs | 54.82µs | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 54.11µs | +22.2% | +71.5% ⚠︎ | 29.40µs | 55.03µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 71.54µs | +9.5% | +58.3% ⚠︎ | 40.12µs | 74.32µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.565ms | +18.9% | +58.0% ⚠︎ | 759.08µs | 1.568ms | 31 |

informational; points come from different runners of the same class, so read trends, not single deltas.
