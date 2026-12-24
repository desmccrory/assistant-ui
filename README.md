## aui-perf nightly record

_36 points · 2026-11-19T04:31:14.259Z to 2026-12-24T04:29:29.285Z · latest runner: AMD EPYC 9V74 80-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 704.72µs | +26.0% | -3.9% | 442.84µs | 859.37µs | 31 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.020ms | +28.5% | -3.4% | 660.32µs | 1.217ms | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 45.95µs | +27.9% | -9.1% | 30.77µs | 57.72µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 532.32µs | +41.5% | -12.1% ⚠︎ | 364.87µs | 649.58µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 8.316ms | +42.0% | -13.6% ⚠︎ | 5.646ms | 10.097ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 223.12µs | +39.4% | -12.2% ⚠︎ | 150.77µs | 284.42µs | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.054ms | +41.9% | -13.8% ⚠︎ | 1.380ms | 2.543ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 8.311ms | +41.8% | -10.7% ⚠︎ | 5.601ms | 9.982ms | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 8.40µs | +31.7% | -0.1% | 5.34µs | 9.67µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 70.68µs | +32.9% | +1.1% | 44.41µs | 86.12µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 274.83µs | +30.0% | -0.5% | 169.27µs | 343.72µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 83.24µs | +49.2% | -0.8% | 50.14µs | 140.38µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 44.98µs | +56.4% | +3.5% | 24.39µs | 82.71µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 44.54µs | +38.4% | +7.2% | 25.83µs | 82.99µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 265.42µs | +34.3% | -12.5% ⚠︎ | 150.23µs | 322.25µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 54.83µs | +21.3% | -20.7% ⚠︎ | 38.34µs | 76.98µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 543.75µs | +9.3% | -9.8% | 372.31µs | 712.84µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 7.65µs | +20.8% | -16.3% ⚠︎ | 5.14µs | 10.02µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 62.41µs | +19.8% | -12.7% ⚠︎ | 42.71µs | 84.54µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 597.49µs | +37.1% | -4.0% | 370.14µs | 762.23µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.139ms | +39.4% | +2.2% | 3.290ms | 6.032ms | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 20.516ms | +44.0% | +6.1% | 13.144ms | 24.004ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 295.82µs | +43.8% | +3.8% | 193.34µs | 348.46µs | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 2.873ms | +40.1% | -0.8% | 1.898ms | 3.320ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 11.533ms | +45.6% | +3.6% | 7.366ms | 13.180ms | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 222.00µs | +2.2% | -14.7% ⚠︎ | 137.85µs | 296.34µs | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 1.497ms | +4.2% | -33.7% ⚠︎ | 804.68µs | 2.230ms | 31 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 50.21µs | +18.8% | -16.8% ⚠︎ | 33.13µs | 70.66µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 508.91µs | +20.2% | -15.4% ⚠︎ | 338.42µs | 721.09µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 2.670ms | +16.4% | -14.1% ⚠︎ | 1.860ms | 3.782ms | 31 |
| external-message-conversion › core: external message tool results › 100 matches | 60.20µs | +11.4% | -14.3% ⚠︎ | 38.08µs | 81.73µs | 31 |
| external-message-conversion › core: external message tool results › 1000 matches | 609.94µs | +12.5% | -13.6% ⚠︎ | 391.37µs | 822.04µs | 31 |
| external-message-conversion › core: external message tool results › 5000 matches | 3.172ms | +9.7% | -15.6% ⚠︎ | 2.049ms | 4.305ms | 31 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 31.79µs | +12.6% | -13.3% ⚠︎ | 20.24µs | 43.04µs | 31 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 302.06µs | +11.1% | -15.6% ⚠︎ | 195.00µs | 425.06µs | 31 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 1.632ms | +14.0% | -12.2% ⚠︎ | 1.033ms | 2.250ms | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.22µs | +26.0% | -5.8% | 0.14µs | 0.29µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.38µs | +24.8% | -0.9% | 0.24µs | 0.47µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.15µs | +36.6% | -0.6% | 1.43µs | 2.50µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.48µs | +27.4% | -8.2% | 0.35µs | 0.68µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 2.48µs | +5.2% | -14.6% ⚠︎ | 1.65µs | 3.60µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 23.16µs | +16.2% | -12.1% ⚠︎ | 14.72µs | 32.67µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 115.44µs | +3.5% | -19.1% ⚠︎ | 85.95µs | 151.47µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 599.79µs | -8.1% | -27.6% ⚠︎ | 431.86µs | 875.81µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.119ms | +8.8% | -23.5% ⚠︎ | 1.336ms | 2.944ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 160.84µs | +36.0% | -23.4% ⚠︎ | 97.07µs | 210.11µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 2.760ms | +7.6% | -23.9% ⚠︎ | 1.766ms | 3.866ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 392.09µs | +13.5% | -12.5% ⚠︎ | 244.73µs | 512.19µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 504.13µs | -2.9% | -24.6% ⚠︎ | 357.67µs | 730.26µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 5.663ms | -1.8% | -30.6% ⚠︎ | 3.523ms | 8.099ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 764.31µs | +58.7% | -20.3% ⚠︎ | 440.38µs | 974.02µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 16.840ms | +11.9% | -14.9% ⚠︎ | 10.165ms | 24.642ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 2.751ms | +15.5% | -15.1% ⚠︎ | 1.739ms | 3.765ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 1.989ms | +11.5% | -19.7% ⚠︎ | 1.347ms | 2.794ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 2.322ms | +15.6% | -16.1% ⚠︎ | 1.458ms | 3.170ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 2.477ms | +11.9% | -18.1% ⚠︎ | 1.639ms | 3.392ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 16.885ms | +26.8% | -9.6% | 10.788ms | 22.009ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 18.110ms | +23.3% | -9.7% | 12.382ms | 23.139ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.022ms | -10.6% | -32.7% ⚠︎ | 755.75µs | 1.617ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 2.149ms | +12.1% | -26.2% ⚠︎ | 1.415ms | 3.274ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 7.540ms | +11.9% | -16.3% ⚠︎ | 5.241ms | 10.349ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.320ms | -2.9% | +5.9% | 1.151ms | 1.524ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.442ms | +1.9% | -17.3% ⚠︎ | 1.152ms | 2.002ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.434ms | +16.8% | -6.3% | 2.689ms | 5.349ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 271.31µs | +32.5% | -12.5% ⚠︎ | 181.67µs | 356.74µs | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.188ms | +28.2% | -13.3% ⚠︎ | 1.515ms | 2.845ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 214.254ms | +15.7% | -16.6% ⚠︎ | 148.351ms | 302.040ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 10.888ms | +28.5% | -12.3% ⚠︎ | 7.645ms | 13.242ms | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 1.91µs | +58.2% | -10.8% ⚠︎ | 1.17µs | 2.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 10.19µs | +80.1% | +23.2% ⚠︎ | 5.35µs | 10.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 40.37µs | +52.0% | +4.7% | 17.96µs | 45.54µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 7.07µs | +50.1% | +5.9% | 3.92µs | 7.35µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.32µs | +30.3% | -6.4% | 13.15µs | 22.40µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 63.71µs | +39.4% | -1.2% | 40.55µs | 72.66µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 257.13µs | +27.4% | +16.7% ⚠︎ | 177.88µs | 284.61µs | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 4.694ms | +4.8% | -18.8% ⚠︎ | 3.218ms | 7.315ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 35.796ms | +31.6% | +1.9% | 22.738ms | 48.410ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 406.308ms | +27.8% | +9.0% | 285.637ms | 511.118ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 526.37µs | +40.8% | +16.1% ⚠︎ | 243.52µs | 718.94µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 686.65µs | -6.8% | -15.6% ⚠︎ | 391.45µs | 1.004ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 3.818ms | +10.6% | +0.3% | 1.926ms | 5.423ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 515.13µs | +27.4% | +22.7% ⚠︎ | 260.90µs | 666.54µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.220ms | +8.0% | -18.3% ⚠︎ | 681.43µs | 1.671ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 13.296ms | +62.1% | +24.6% ⚠︎ | 6.798ms | 17.306ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 533.85µs | +55.7% | +18.4% ⚠︎ | 237.70µs | 677.16µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 870.01µs | +3.1% | -21.9% ⚠︎ | 486.86µs | 1.301ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 6.774ms | +14.1% | -1.9% | 3.913ms | 11.092ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 257.61µs | +55.5% | +31.3% ⚠︎ | 114.03µs | 335.87µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 422.36µs | +17.2% | -5.5% | 226.47µs | 613.34µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.990ms | +24.2% | -8.1% | 1.502ms | 3.680ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 13.74µs | +24.9% | -7.1% | 8.86µs | 24.71µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 27.17µs | +21.5% | -8.5% | 18.99µs | 41.96µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 200.79µs | +1.6% | -22.9% ⚠︎ | 131.49µs | 283.27µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 501.44µs | +28.3% | -16.8% ⚠︎ | 283.86µs | 758.37µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 826.00µs | -4.1% | -27.3% ⚠︎ | 507.78µs | 1.248ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.498ms | +24.4% | +6.9% | 3.820ms | 10.490ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 207.35µs | +27.2% | -9.9% | 139.67µs | 269.08µs | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 1.836ms | +24.0% | -11.8% ⚠︎ | 1.284ms | 2.274ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 937.22µs | +26.6% | -10.1% ⚠︎ | 640.35µs | 1.146ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 238.70µs | +33.8% | -7.7% | 169.29µs | 320.51µs | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.173ms | +37.3% | -5.0% | 1.481ms | 2.608ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.080ms | +33.8% | -7.1% | 754.32µs | 1.336ms | 31 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 267.57µs | +9.1% | -18.5% ⚠︎ | 180.11µs | 351.68µs | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 21.632ms | +26.3% | -0.7% | 13.426ms | 27.455ms | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 485.417ms | -25.9% | -43.0% ⚠︎ | 372.567ms | 825.528ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 186.82µs | +41.9% | -3.8% | 126.20µs | 241.50µs | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.571ms | +44.6% | +0.1% | 1.036ms | 1.877ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 803.48µs | +46.2% | +0.5% | 525.94µs | 961.02µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 164.99µs | +4.6% | -13.3% ⚠︎ | 98.24µs | 211.23µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 765.05µs | +1.4% | -13.9% ⚠︎ | 466.98µs | 988.93µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 179.01µs | +7.1% | -15.1% ⚠︎ | 112.60µs | 234.77µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 802.67µs | +3.8% | -13.5% ⚠︎ | 495.45µs | 1.026ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 2.684ms | +17.4% | -15.9% ⚠︎ | 1.937ms | 3.798ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 2.714ms | +18.7% | -12.5% ⚠︎ | 1.963ms | 3.808ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 2.653ms | +21.4% | -15.1% ⚠︎ | 1.871ms | 3.740ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 2.704ms | +25.4% | -14.4% ⚠︎ | 1.775ms | 3.817ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 1.725ms | +20.4% | -16.7% ⚠︎ | 1.169ms | 2.385ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 2.584ms | +21.4% | -12.2% ⚠︎ | 1.750ms | 3.460ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 2.549ms | +18.0% | -13.1% ⚠︎ | 1.686ms | 3.489ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 204.48µs | -6.0% | -16.2% ⚠︎ | 145.55µs | 258.27µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 108.88µs | +13.9% | -6.9% | 79.61µs | 150.40µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.336ms | +19.0% | -12.3% ⚠︎ | 911.65µs | 1.812ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.438ms | +13.0% | -18.5% ⚠︎ | 943.48µs | 2.062ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.490ms | +10.1% | -22.0% ⚠︎ | 985.10µs | 2.186ms | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 38.76µs | +28.2% | -11.8% ⚠︎ | 27.88µs | 54.82µs | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 41.09µs | +23.8% | -7.7% | 29.40µs | 55.03µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 54.61µs | +22.7% | -16.7% ⚠︎ | 40.12µs | 74.32µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.135ms | +18.0% | -18.7% ⚠︎ | 759.08µs | 1.568ms | 31 |

informational; points come from different runners of the same class, so read trends, not single deltas.
