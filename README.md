## aui-perf nightly record

_35 points · 2026-11-19T04:31:14.259Z to 2026-12-23T04:30:26.570Z · latest runner: AMD EPYC 7763 64-Core Processor · Node v26.13.0_

| bench | latest | Δ7d | Δ30d | min | max | points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 chunks from one source stream | 853.34µs | +92.7% | +1.1% | 442.84µs | 859.37µs | 31 |
| accumulator › assistant-stream: raw controller enqueue overhead › 10,000 controller.enqueue calls | 1.216ms | +76.1% | +1.3% | 660.32µs | 1.217ms | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 16 deltas × 250 chars | 56.29µs | +81.1% | +1.0% | 30.77µs | 57.72µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 250 deltas × 16 chars | 638.49µs | +73.8% | +0.3% | 364.87µs | 649.58µs | 31 |
| accumulator › assistant-stream: same 4000-char text, chunk size A/B › 4000 deltas × 1 char (per-token) | 9.787ms | +72.6% | -1.7% | 5.646ms | 10.097ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 100 deltas | 279.06µs | +84.7% | +0.6% | 150.77µs | 284.42µs | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 1000 deltas | 2.498ms | +75.3% | +0.3% | 1.380ms | 2.543ms | 31 |
| accumulator › assistant-stream: stream + accumulator per-delta cost (16-char deltas) › 4000 deltas | 9.814ms | +74.9% | +0.3% | 5.601ms | 9.982ms | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 100 deltas | 9.67µs | +81.0% | +0.5% | 5.34µs | 9.67µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 1000 deltas | 86.12µs | +93.9% | +0.5% | 44.41µs | 86.12µs | 31 |
| accumulator › assistant-stream: stream round trip baseline, no accumulator › 4000 deltas | 343.05µs | +100.0% | +0.9% | 169.27µs | 343.72µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 128 parts, distinct providers (stress) | 139.04µs | +164.2% | +1.4% | 50.14µs | 140.38µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 16 parts, one repeated provider | 80.77µs | +231.1% | -1.2% | 24.39µs | 82.71µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 2 parts, one repeated provider | 81.17µs | +214.3% | -3.0% | 25.83µs | 82.99µs | 31 |
| ai-sdk-system-metadata › ai-sdk: system-message metadata conversion through the runtime › 512 parts, distinct providers (stress) | 317.33µs | +111.2% | +0.6% | 150.23µs | 322.25µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 10 static tools | 76.98µs | +94.6% | +4.2% | 38.34µs | 76.98µs | 31 |
| ai-sdk-toolkit › ai-sdk: convert fresh AISDKToolkit schemas › 100 static tools | 701.33µs | +88.4% | +2.3% | 372.31µs | 712.84µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 10 static tools | 9.73µs | +87.5% | -1.5% | 5.14µs | 10.02µs | 31 |
| ai-sdk-toolkit › ai-sdk: reuse converted AISDKToolkit schemas › 100 static tools | 83.26µs | +94.9% | -0.6% | 42.71µs | 84.54µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 100 deltas | 744.49µs | +101.1% | -2.1% | 370.14µs | 762.23µs | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 1000 deltas | 6.032ms | +83.3% | -0.3% | 3.290ms | 6.032ms | 31 |
| data-stream › assistant-stream: data stream decode (16-char deltas) › 4000 deltas | 23.769ms | +80.8% | -0.7% | 13.144ms | 24.004ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 100 deltas | 344.62µs | +78.2% | -2.0% | 193.34µs | 348.46µs | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 1000 deltas | 3.283ms | +73.0% | +0.2% | 1.898ms | 3.320ms | 31 |
| data-stream › assistant-stream: data stream encode (16-char deltas) › 4000 deltas | 12.998ms | +76.5% | +0.2% | 7.366ms | 13.180ms | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 1000 messages, 6-part replies | 278.59µs | +102.1% | +1.2% | 137.85µs | 296.34µs | 31 |
| external-message-conversion › core: cached external message conversion, one streaming delta › 5000 messages, 20-part replies | 2.230ms | +177.1% | +13.8% ⚠︎ | 804.68µs | 2.259ms | 31 |
| external-message-conversion › core: external message reasoning continuations › 100 matches | 68.87µs | +107.3% | +0.3% | 33.13µs | 70.66µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 1000 matches | 707.25µs | +109.0% | +1.5% | 338.42µs | 721.09µs | 31 |
| external-message-conversion › core: external message reasoning continuations › 5000 matches | 3.695ms | +95.7% | +0.8% | 1.860ms | 3.782ms | 31 |
| external-message-conversion › core: external message tool results › 100 matches | 81.14µs | +113.1% | +1.8% | 38.08µs | 81.73µs | 31 |
| external-message-conversion › core: external message tool results › 1000 matches | 819.12µs | +109.1% | +3.1% | 391.37µs | 822.04µs | 31 |
| external-message-conversion › core: external message tool results › 5000 matches | 4.305ms | +109.7% | +3.1% | 2.049ms | 4.305ms | 31 |
| external-message-conversion › core: external message unique tool calls › 100 matches | 43.04µs | +112.6% | +1.7% | 20.24µs | 43.04µs | 31 |
| external-message-conversion › core: external message unique tool calls › 1000 matches | 425.06µs | +117.8% | +2.1% | 195.00µs | 425.06µs | 31 |
| external-message-conversion › core: external message unique tool calls › 5000 matches | 2.250ms | +117.8% | +2.5% | 1.033ms | 2.250ms | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 1 text parts | 0.28µs | +91.9% | +0.9% | 0.14µs | 0.29µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 10 text parts | 0.46µs | +86.6% | +1.9% | 0.24µs | 0.47µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike text parts › 100 text parts | 2.50µs | +74.6% | +3.0% | 1.43µs | 2.50µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 1 tool calls | 0.65µs | +85.6% | -3.1% | 0.35µs | 0.68µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 10 tool calls | 3.41µs | +105.9% | -2.5% | 1.65µs | 3.60µs | 31 |
| from-thread-message-like › core: fromThreadMessageLike tool calls › 100 tool calls | 31.92µs | +115.5% | -0.1% | 14.72µs | 32.67µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 1000 items and patches | 151.47µs | +76.2% | +5.9% | 85.95µs | 151.47µs | 31 |
| interactable-array-patches › core: id-keyed interactable array patches › 5000 items and patches | 849.64µs | +95.1% | +6.3% | 431.86µs | 875.81µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tilde runs on one line | 2.818ms | +108.4% | +0.4% | 1.336ms | 2.944ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 tildes after prose | 207.55µs | +113.6% | +0.2% | 97.07µs | 210.11µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 20,000 triple-backtick spans on one line | 3.783ms | +114.2% | +1.9% | 1.766ms | 3.866ms | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, 5,000 code spans in one paragraph | 498.38µs | +98.6% | +4.7% | 244.73µs | 512.19µs | 31 |
| markdown-preprocess › react-markdown: preprocess › escapeCurrencyDollars, mixed message, 100 sections | 730.26µs | +104.2% | +3.0% | 357.67µs | 730.26µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tilde runs on one line | 7.539ms | +114.0% | -5.1% | 3.523ms | 8.157ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 tildes after prose | 945.65µs | +114.6% | +1.2% | 440.38µs | 974.02µs | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 20,000 triple-backtick spans on one line | 24.219ms | +130.8% | +1.0% | 10.165ms | 24.642ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, 5,000 code spans in one paragraph | 3.755ms | +115.9% | +1.1% | 1.739ms | 3.765ms | 31 |
| markdown-preprocess › react-markdown: preprocess › normalizeMathDelimiters, mixed message, 100 sections | 2.759ms | +98.4% | -0.9% | 1.347ms | 2.794ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown | 3.091ms | +109.2% | -0.1% | 1.458ms | 3.170ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 10 KB fenced Markdown deferred | 3.365ms | +102.9% | +1.5% | 1.639ms | 3.392ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown | 22.009ms | +100.4% | +5.1% | 10.788ms | 22.009ms | 31 |
| markdown-streaming › react-markdown: one token after an unchanged fenced code block › 100 KB fenced Markdown deferred | 23.058ms | +86.2% | +2.8% | 12.382ms | 23.139ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 1 paragraphs | 1.442ms | +87.9% | -7.3% | 755.75µs | 1.617ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 10 paragraphs | 3.105ms | +118.1% | -0.8% | 1.415ms | 3.274ms | 31 |
| markdown-streaming › react-markdown: one token changed in the last paragraph, by message length › 50 paragraphs | 9.834ms | +87.6% | -1.3% | 5.241ms | 10.349ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 1 paragraphs deferred | 1.194ms | +3.8% | +2.0% | 1.151ms | 1.524ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 10 paragraphs deferred | 1.955ms | +63.5% | +2.8% | 1.152ms | 2.002ms | 31 |
| markdown-streaming › react-markdown: the same token with defer on › 50 paragraphs deferred | 4.339ms | +50.6% | -10.9% ⚠︎ | 2.689ms | 5.349ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 1000 character argument in 16-character deltas | 323.90µs | +76.2% | -0.5% | 181.67µs | 356.74µs | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 10000 character argument in 16-character deltas | 2.706ms | +76.7% | +2.0% | 1.515ms | 2.845ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 500 short object entries in 16-character deltas | 294.961ms | +98.8% | -1.5% | 148.351ms | 302.040ms | 31 |
| react-langgraph › react-langgraph: streamed tool argument accumulation › 50000 character argument in 16-character deltas | 12.752ms | +65.8% | +1.6% | 7.645ms | 13.242ms | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 10 stable messages | 2.26µs | +82.6% | +0.3% | 1.17µs | 2.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 1000 stable messages | 9.68µs | +73.5% | +2.7% | 5.35µs | 10.27µs | 31 |
| react-pi-message-projection › react-pi: streaming tail projection › 5000 stable messages | 40.82µs | +127.3% | +0.9% | 17.96µs | 45.54µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 1 chunks | 6.41µs | +63.7% | -0.4% | 3.92µs | 7.35µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 100 KiB, 101 chunks | 22.40µs | +67.8% | +8.6% | 13.15µs | 22.40µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1 chunks | 62.55µs | +44.7% | -0.4% | 40.55µs | 72.66µs | 31 |
| sse-fragmentation › assistant-stream: fragmented SSE events › 1024 KiB, 1025 chunks | 281.73µs | +58.4% | -1.1% | 177.88µs | 284.61µs | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 10 messages | 6.876ms | +104.4% | -1.1% | 3.218ms | 7.315ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 100 messages | 47.508ms | +108.9% | +5.4% | 22.738ms | 48.410ms | 31 |
| thread-scaling › external-store thread: mount+unmount by message count › 1000 messages | 474.134ms | +38.9% | +0.5% | 285.637ms | 511.118ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 10 messages | 627.16µs | +157.5% | +2.3% | 243.52µs | 718.94µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 100 messages | 930.59µs | +133.7% | -1.7% | 391.45µs | 1.004ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › 20 message window, 1000 messages | 5.012ms | +137.4% | +15.1% ⚠︎ | 1.926ms | 5.423ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 10 messages | 608.19µs | +123.1% | -4.2% | 260.90µs | 666.54µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 100 messages | 1.640ms | +140.7% | +6.3% | 681.43µs | 1.671ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages by id, 1000 messages | 16.354ms | +140.6% | +16.3% ⚠︎ | 6.798ms | 17.306ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 10 messages | 613.46µs | +121.4% | -1.8% | 237.70µs | 677.16µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 100 messages | 1.200ms | +119.4% | +9.8% | 486.86µs | 1.301ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › all messages, 1000 messages | 7.578ms | +93.7% | +5.1% | 3.913ms | 11.092ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 10 messages | 321.68µs | +169.0% | -3.6% | 114.03µs | 335.87µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 100 messages | 560.68µs | +147.6% | +3.0% | 226.47µs | 613.34µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › provider only, 1000 messages | 3.250ms | +116.4% | +5.7% | 1.502ms | 3.680ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 10 messages | 23.32µs | +163.2% | -9.3% | 8.86µs | 24.71µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 100 messages | 40.88µs | +115.2% | +0.4% | 18.99µs | 41.96µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by layer › runtime only, 1000 messages | 283.27µs | +98.2% | +8.8% | 131.49µs | 283.27µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 10 messages | 670.44µs | +136.2% | -6.2% | 283.86µs | 758.37µs | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 100 messages | 1.248ms | +136.8% | +11.6% ⚠︎ | 507.78µs | 1.248ms | 31 |
| thread-scaling › external-store thread: one token changed in the last message, by thread length › 1000 messages | 7.061ms | +84.8% | -24.1% ⚠︎ | 3.820ms | 10.490ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 1000 bytes | 256.42µs | +81.7% | -4.0% | 139.67µs | 269.08µs | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 10000 bytes | 2.209ms | +72.0% | -2.2% | 1.284ms | 2.274ms | 31 |
| tool-args › assistant-stream: accumulator tool arguments (16-char deltas) › 5000 bytes | 1.125ms | +73.8% | -1.0% | 640.35µs | 1.146ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 1000 bytes | 311.57µs | +84.1% | -2.3% | 169.29µs | 320.51µs | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 10000 bytes | 2.546ms | +71.8% | -1.7% | 1.481ms | 2.608ms | 31 |
| tool-args › assistant-stream: active-reader tool arguments (16-char deltas) › 5000 bytes | 1.294ms | +69.0% | -1.5% | 754.32µs | 1.336ms | 31 |
| tool-args › assistant-stream: complete accumulated arguments (single delta) › 10,000 array elements | 351.16µs | +92.4% | +1.3% | 180.11µs | 351.68µs | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 array entries | 27.455ms | +104.5% | +3.2% | 13.426ms | 27.455ms | 31 |
| tool-args › assistant-stream: dense accumulated arguments (16-char deltas) › 2,000 object entries | 686.537ms | +84.3% | +3.3% | 372.567ms | 850.924ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 1000 bytes | 232.02µs | +76.7% | -2.1% | 126.20µs | 241.50µs | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 10000 bytes | 1.840ms | +72.2% | -1.3% | 1.036ms | 1.877ms | 31 |
| tool-args › assistant-stream: execute-only tool arguments (16-char deltas) › 5000 bytes | 942.71µs | +70.7% | -1.3% | 525.94µs | 961.02µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 10000 bytes | 211.23µs | +115.0% | +0.3% | 98.24µs | 211.23µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › accumulator: 50000 bytes | 986.59µs | +111.3% | +0.6% | 466.98µs | 988.93µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 10000 bytes | 233.29µs | +107.2% | +0.9% | 112.60µs | 234.77µs | 31 |
| tool-args › assistant-stream: long string arguments (4096-char deltas) › active-reader: 50000 bytes | 1.026ms | +107.1% | +0.6% | 495.45µs | 1.026ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRoot | 3.647ms | +88.3% | +2.2% | 1.937ms | 3.798ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootDeps | 3.629ms | +76.7% | +1.3% | 1.963ms | 3.808ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › createTapRootStable | 3.580ms | +83.6% | +1.6% | 1.871ms | 3.740ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › react | 3.766ms | +112.2% | +1.1% | 1.775ms | 3.817ms | 31 |
| tree › tree mount+unmount, 500 leaves x 10 hooks › tapRoot | 2.205ms | +88.7% | -3.5% | 1.169ms | 2.385ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRoot | 3.393ms | +88.0% | -1.7% | 1.750ms | 3.460ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootDeps | 3.389ms | +92.5% | -2.9% | 1.686ms | 3.489ms | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › createTapRootStable | 244.75µs | +63.5% | -1.6% | 145.55µs | 258.27µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › react | 148.54µs | +86.4% | +0.3% | 79.61µs | 150.40µs | 31 |
| tree › tree update: one leaf dispatch, 500 leaves x 10 hooks › tapRoot | 1.763ms | +88.0% | +0.6% | 911.65µs | 1.812ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › deps | 1.996ms | +106.7% | +0.9% | 943.48µs | 2.062ms | 31 |
| useResources › useResources mount+unmount, 500 children x 10 hooks › no-deps | 2.104ms | +107.4% | +1.6% | 985.10µs | 2.186ms | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › deps | 53.50µs | +85.4% | -1.3% | 27.88µs | 54.82µs | 31 |
| useResources › useResources: one child dispatch, 500 children x 10 hooks › no-deps | 53.56µs | +77.0% | -2.1% | 29.40µs | 55.03µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › deps | 72.32µs | +77.5% | +2.1% | 40.12µs | 74.32µs | 31 |
| useResources › useResources: rebuild elements array, 500 children x 10 hooks › no-deps | 1.535ms | +90.3% | +0.6% | 759.08µs | 1.568ms | 31 |

informational; points come from different runners of the same class, so read trends, not single deltas.
