## aui-perf nightly record

_33 points · 2026-11-19T04:31:14.259Z to 2026-12-21T04:30:38.729Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 841.56µs | -0.8% | +25.2% ⚠︎ | 442.84µs | 859.37µs | 30 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.189ms | -0.7% | +21.7% ⚠︎ | 670.11µs | 1.217ms | 30 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 54.90µs | -2.4% | +24.4% ⚠︎ | 30.77µs | 57.72µs | 30 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 623.87µs | -2.9% | +21.8% ⚠︎ | 364.87µs | 649.58µs | 30 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.724ms | -3.0% | +22.3% ⚠︎ | 5.646ms | 10.097ms | 30 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 275.70µs | -2.1% | +28.4% ⚠︎ | 150.77µs | 284.42µs | 30 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.453ms | -2.7% | +21.8% ⚠︎ | 1.402ms | 2.543ms | 30 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.626ms | -3.0% | +22.7% ⚠︎ | 5.601ms | 9.982ms | 30 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.56µs | -0.7% | +19.2% ⚠︎ | 5.34µs | 9.67µs | 30 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 85.45µs | -0.5% | +28.1% ⚠︎ | 44.41µs | 86.00µs | 30 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 338.38µs | -0.2% | +29.6% ⚠︎ | 169.27µs | 343.72µs | 30 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 133.12µs | -4.2% | +66.0% ⚠︎ | 50.14µs | 140.38µs | 30 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 79.98µs | -2.2% | +90.0% ⚠︎ | 24.39µs | 82.71µs | 30 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 78.90µs | -3.2% | +89.4% ⚠︎ | 25.83µs | 83.70µs | 30 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 308.14µs | -2.0% | +26.6% ⚠︎ | 150.23µs | 322.25µs | 30 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 73.79µs | -1.1% | +40.3% ⚠︎ | 38.34µs | 74.78µs | 30 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 659.34µs | -1.5% | +25.7% ⚠︎ | 372.31µs | 712.84µs | 30 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.83µs | +0.8% | +32.0% ⚠︎ | 5.19µs | 10.02µs | 30 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 81.77µs | -0.4% | +34.9% ⚠︎ | 42.71µs | 84.54µs | 30 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 726.63µs | -3.9% | +24.4% ⚠︎ | 370.14µs | 762.23µs | 30 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 5.894ms | -1.6% | +18.4% ⚠︎ | 3.290ms | 6.049ms | 30 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.379ms | -0.5% | +19.0% ⚠︎ | 13.144ms | 24.004ms | 30 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 337.88µs | -3.0% | +18.4% ⚠︎ | 193.34µs | 351.50µs | 30 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.207ms | -3.4% | +16.4% ⚠︎ | 1.898ms | 3.320ms | 30 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 12.800ms | -2.9% | +17.8% ⚠︎ | 7.366ms | 13.180ms | 30 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 277.72µs | +0.3% | +28.1% ⚠︎ | 137.85µs | 296.34µs | 30 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.169ms | -0.8% | +56.3% ⚠︎ | 804.68µs | 2.259ms | 30 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 68.97µs | +1.1% | +37.6% ⚠︎ | 33.13µs | 70.66µs | 30 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 698.05µs | +0.2% | +38.1% ⚠︎ | 338.42µs | 721.09µs | 30 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.691ms | +1.5% | +37.3% ⚠︎ | 1.860ms | 3.782ms | 30 |
| external-message-conversion › core: external message tool results › 100 matches | 78.94µs | -1.6% | +32.1% ⚠︎ | 38.08µs | 81.73µs | 30 |
| external-message-conversion › core: external message tool results › 1000 matches | 795.58µs | -0.4% | +32.3% ⚠︎ | 391.73µs | 822.04µs | 30 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.106ms | -1.5% | +30.5% ⚠︎ | 2.053ms | 4.300ms | 30 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 41.39µs | -3.4% | +32.8% ⚠︎ | 20.24µs | 42.96µs | 30 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 413.37µs | -1.7% | +39.5% ⚠︎ | 195.14µs | 420.72µs | 30 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.180ms | -1.7% | +34.4% ⚠︎ | 1.033ms | 2.218ms | 30 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs | -2.4% | +29.4% ⚠︎ | 0.15µs | 0.29µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.45µs | -1.3% | +21.5% ⚠︎ | 0.25µs | 0.47µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.43µs | -0.1% | +15.5% ⚠︎ | 1.43µs | 2.46µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.65µs | -1.1% | +37.3% ⚠︎ | 0.35µs | 0.68µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.50µs | -1.6% | +43.1% ⚠︎ | 1.65µs | 3.60µs | 30 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 32.40µs | +1.0% | +44.1% ⚠︎ | 14.72µs | 32.67µs | 30 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 140.04µs | -0.9% | +25.9% ⚠︎ | 85.95µs | 150.18µs | 30 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 792.25µs | -0.8% | +32.5% ⚠︎ | 431.86µs | 875.81µs | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.785ms | -0.9% | +31.6% ⚠︎ | 1.352ms | 2.944ms | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 206.65µs | -0.0% | +28.5% ⚠︎ | 97.18µs | 210.11µs | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.625ms | -0.8% | +31.9% ⚠︎ | 1.766ms | 3.866ms | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 510.10µs | +2.3% | +43.3% ⚠︎ | 244.73µs | 512.19µs | 30 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 705.43µs | -2.0% | +41.5% ⚠︎ | 357.67µs | 723.77µs | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.916ms | -0.1% | +40.3% ⚠︎ | 3.523ms | 8.157ms | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 930.48µs | -0.2% | +22.3% ⚠︎ | 440.63µs | 974.02µs | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 23.879ms | -1.2% | +46.9% ⚠︎ | 10.165ms | 24.642ms | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.589ms | -1.1% | +31.7% ⚠︎ | 1.739ms | 3.765ms | 30 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.701ms | -2.3% | +39.9% ⚠︎ | 1.347ms | 2.794ms | 30 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.013ms | -2.3% | +30.8% ⚠︎ | 1.458ms | 3.170ms | 30 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.227ms | -3.8% | +29.7% ⚠︎ | 1.639ms | 3.392ms | 30 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 21.041ms | -4.2% | +24.2% ⚠︎ | 10.788ms | 21.962ms | 30 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 22.032ms | -4.2% | +22.5% ⚠︎ | 12.382ms | 23.139ms | 30 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.448ms | -4.1% | +41.2% ⚠︎ | 755.75µs | 1.617ms | 30 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.046ms | -4.0% | +43.7% ⚠︎ | 1.415ms | 3.274ms | 30 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 9.598ms | -5.0% | +28.9% ⚠︎ | 5.241ms | 10.349ms | 30 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.182ms | +1.4% | -19.4% ⚠︎ | 1.151ms | 1.524ms | 30 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.888ms | -3.7% | +32.8% ⚠︎ | 1.152ms | 2.002ms | 30 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.678ms | -2.3% | +12.1% ⚠︎ | 2.689ms | 5.349ms | 30 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 316.37µs | -2.6% | +25.1% ⚠︎ | 181.67µs | 356.74µs | 30 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.592ms | -1.6% | +24.1% ⚠︎ | 1.515ms | 2.845ms | 30 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 287.854ms | -2.6% | +36.0% ⚠︎ | 148.351ms | 302.040ms | 30 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.155ms | -3.7% | +17.4% ⚠︎ | 7.645ms | 13.242ms | 30 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.21µs | -1.6% | +23.7% ⚠︎ | 1.17µs | 2.27µs | 30 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 8.93µs | -4.2% | +0.3% | 5.35µs | 10.27µs | 30 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 38.26µs | -2.2% | +9.6% | 17.96µs | 45.54µs | 30 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.42µs | -0.2% | -12.4% ⚠︎ | 3.92µs | 7.35µs | 30 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 20.22µs | -1.1% | +4.1% | 13.15µs | 22.02µs | 30 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.45µs | -0.4% | -1.7% | 40.55µs | 72.66µs | 30 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 281.08µs | +4.9% | +19.8% ⚠︎ | 177.88µs | 284.91µs | 30 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 6.808ms | -3.8% | +50.6% ⚠︎ | 3.218ms | 7.315ms | 30 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 43.581ms | -9.3% | +46.4% ⚠︎ | 22.738ms | 48.410ms | 30 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 475.665ms | +1.0% | +26.3% ⚠︎ | 285.637ms | 511.118ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 622.73µs | -1.4% | +43.7% ⚠︎ | 243.52µs | 718.94µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 906.18µs | -2.6% | +31.4% ⚠︎ | 398.17µs | 1.004ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 4.221ms | +15.8% | +26.4% ⚠︎ | 1.926ms | 5.423ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 607.32µs | +0.1% | +29.7% ⚠︎ | 260.90µs | 666.54µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.432ms | -6.8% | +32.7% ⚠︎ | 681.43µs | 1.671ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 13.170ms | -9.3% | +26.0% ⚠︎ | 6.798ms | 17.306ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 562.61µs | -9.9% | +38.1% ⚠︎ | 254.45µs | 677.16µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.086ms | -9.0% | +38.9% ⚠︎ | 538.98µs | 1.301ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.421ms | -17.7% | +18.9% ⚠︎ | 3.913ms | 11.092ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 317.21µs | -0.3% | +26.1% ⚠︎ | 115.66µs | 335.87µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 528.90µs | -3.6% | +32.0% ⚠︎ | 226.47µs | 613.34µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 2.966ms | -9.4% | +27.4% ⚠︎ | 1.502ms | 3.680ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 22.31µs | -8.2% | +77.0% ⚠︎ | 8.86µs | 25.72µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 39.01µs | -4.9% | +48.4% ⚠︎ | 18.99µs | 41.96µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 264.90µs | +1.7% | +35.3% ⚠︎ | 131.49µs | 278.83µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 636.23µs | -13.1% | +45.0% ⚠︎ | 283.86µs | 758.37µs | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.048ms | -7.0% | +29.3% ⚠︎ | 526.91µs | 1.206ms | 30 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.588ms | -18.2% | +28.9% ⚠︎ | 3.820ms | 10.490ms | 30 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 256.55µs | -1.3% | +30.3% ⚠︎ | 139.67µs | 269.08µs | 30 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.206ms | -0.2% | +24.0% ⚠︎ | 1.284ms | 2.274ms | 30 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.114ms | -1.0% | +24.1% ⚠︎ | 640.97µs | 1.146ms | 30 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 305.67µs | -3.8% | +28.4% ⚠︎ | 169.29µs | 320.51µs | 30 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.528ms | -2.2% | +20.5% ⚠︎ | 1.481ms | 2.608ms | 30 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.285ms | -1.9% | +21.4% ⚠︎ | 754.32µs | 1.336ms | 30 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 344.54µs | -1.0% | +29.7% ⚠︎ | 180.11µs | 351.68µs | 30 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 26.010ms | -1.7% | +27.1% ⚠︎ | 13.426ms | 27.431ms | 30 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 665.819ms | +1.1% | +44.1% ⚠︎ | 372.567ms | 850.924ms | 30 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 231.40µs | -2.0% | +25.4% ⚠︎ | 126.20µs | 241.50µs | 30 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.822ms | -1.5% | +18.0% ⚠︎ | 1.036ms | 1.877ms | 30 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 927.04µs | -2.6% | +17.9% ⚠︎ | 525.94µs | 961.02µs | 30 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 208.44µs | -0.3% | +28.2% ⚠︎ | 98.24µs | 210.85µs | 30 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 966.53µs | -1.1% | +26.8% ⚠︎ | 466.98µs | 988.93µs | 30 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 227.23µs | -1.5% | +27.9% ⚠︎ | 112.60µs | 234.77µs | 30 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.005ms | -0.8% | +26.8% ⚠︎ | 495.45µs | 1.022ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.551ms | -1.1% | +35.4% ⚠︎ | 1.937ms | 3.798ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.573ms | -1.2% | +33.8% ⚠︎ | 2.035ms | 3.808ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.535ms | -0.4% | +35.7% ⚠︎ | 1.871ms | 3.740ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.624ms | -3.6% | +36.6% ⚠︎ | 1.775ms | 3.817ms | 30 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.149ms | -3.2% | +28.2% ⚠︎ | 1.169ms | 2.385ms | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.325ms | -3.4% | +33.4% ⚠︎ | 1.765ms | 3.460ms | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.322ms | -2.7% | +33.8% ⚠︎ | 1.686ms | 3.489ms | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 236.84µs | -4.7% | +21.6% ⚠︎ | 145.55µs | 258.27µs | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 143.27µs | -4.7% | +32.4% ⚠︎ | 79.61µs | 150.40µs | 30 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.746ms | -3.7% | +31.5% ⚠︎ | 911.65µs | 1.812ms | 30 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.963ms | +1.0% | +35.6% ⚠︎ | 943.48µs | 2.062ms | 30 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 1.993ms | -3.2% | +30.6% ⚠︎ | 1.007ms | 2.186ms | 30 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 52.95µs | -1.7% | +41.2% ⚠︎ | 28.60µs | 54.82µs | 30 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 53.74µs | -0.7% | +34.4% ⚠︎ | 29.62µs | 55.03µs | 30 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 69.35µs | -4.1% | +30.2% ⚠︎ | 40.73µs | 74.32µs | 30 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.488ms | -4.8% | +29.7% ⚠︎ | 764.60µs | 1.568ms | 30 |

informational; points come from different runners of the same class, so read trends, not single deltas.
