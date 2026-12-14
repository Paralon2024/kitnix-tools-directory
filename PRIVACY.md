# Privacy and local file processing

[Home](README.md)

Kitnix is designed to process selected files directly in the browser, rather than upload them to remote conversion servers. This description is based on the maintainer's stated architecture, not an independent security audit.

## What local processing means

1. Open a tool in your browser.
2. Select a local file. The browser grants the page access to the selected file.
3. The tool processes the file on your device.
4. Save the output to your device.

Normal website requests, account services, analytics (where enabled), and downloading tool resources may still use the network. Local file processing does not imply complete anonymity or offline availability. Consult the [privacy policy](https://www.kitnix.tools/privacy) for the current policy.

## How to check network activity

Use a harmless sample file, not confidential information. In a desktop browser, open Developer Tools → Network, enable Preserve log, and reload the tool. Note normal page requests, clear the log, select the sample file and perform the operation. Inspect requests made during selection and processing, including request payloads and WebSocket activity if present. Look for transmission of file bytes or extracted content. Repeat for each tool and workflow you rely on. A single observation is not proof that all versions or workflows are private.

If something unexpected appears, report the tool URL, browser version, steps and a sanitized description to [support](https://www.kitnix.tools/support). Do not attach private files, tokens, cookies or unredacted network logs.
