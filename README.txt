NEXUS AI LAB · LIVE KOREAN STREAM

Included file
- NEXUS_AI_LAB_LIVE_KOREAN.html

What changed
1. General chat displays newly generated Korean text as it arrives from the local model (wllama stream:true).
2. The four-role collaboration workflow also updates each role's message bubble while that role is generating.
3. A blinking caret indicates active generation; it does not simulate text that the model has not generated.
4. If the model reports that it reached its output-token limit, the app makes one continuation request and asks it not to repeat earlier text.
5. Repeated-line/paragraph and obvious repetitive token-loop patterns are cleaned or stopped.
6. If generation errors or times out after some text was produced, the partial answer is preserved in the chat history.
7. Korean system instructions and conservative sampling parameters were strengthened.

Important limitations
- This HTML was built from the conversation's uploaded NEXUS_AI_LAB_v1_4_HTTPS_READY package. It is not a full export of the newer GitHub v2.0 file. It retains the v1.4 package's simpler model setup and four-stage collaboration flow; it does not include all v2.0 multi-model choices and advanced council settings. Do not overwrite your v2.0 repository file with this version unless you intentionally accept that feature downgrade.
- The bundled default model is Qwen2.5 0.5B Instruct Q4_0. It is small and can still make factual errors, awkward Korean, or incorrect dates. Prompt and sampling changes reduce some failure modes but cannot guarantee factual accuracy.
- Streaming displays the model's generated answer as it is produced. It does not reveal private internal reasoning; the displayed text is the answer itself.
- Local model inference was not run end-to-end in this environment. HTML/JavaScript syntax and structural checks passed, but browser/model/device compatibility still needs a real test on the target PC or phone.

Run
- Use an HTTPS origin (for example, GitHub Pages). Do not open the file directly with file:// if the model cache requires OPFS.
- Open the page in a normal Chrome/Edge tab, load the local CPU model, then test a short Korean question before starting four-role collaboration.
- Keep the browser tab open while the model is generating.
