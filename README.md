# RunRabbit Privacy Policy


**Effective date:** August 17, 2026


RunRabbit is a Chrome extension and local Windows bridge that helps users execute explicitly marked PowerShell, Command Prompt, and Windows Python commands from supported ChatGPT pages and return execution results to the ChatGPT composer for review.


## Information RunRabbit accesses


RunRabbit may access information needed for its core functionality, including:


- Text in supported ChatGPT conversations when inspecting assistant responses for explicitly marked RunRabbit commands.
- Website content on supported ChatGPT pages needed to identify RunRabbit command blocks and protect existing composer drafts.
- Supported ChatGPT page URLs, page titles, and related source metadata associated with RunRabbit captures or executions.
- Local execution information such as command text, shell type, working directory, standard output, standard error, exit code, runtime, capture identifiers, replay-protection identifiers, and execution status.
- Local extension settings and diagnostics such as Armed/Disarmed state, Auto Execute and Auto Insert settings, bridge status, capture/execution state, and insertion status.


RunRabbit is not designed to collect names, addresses, payment information, health information, passwords, authentication credentials, precise location, or other unrelated personal information.


Users should avoid placing secrets or credentials in commands unless they intentionally choose to process them locally.


## How information is used


RunRabbit uses this information only to:


1. Detect explicitly marked RunRabbit commands on supported ChatGPT pages.
2. Send eligible commands through Chrome Native Messaging to the locally installed RunRabbit Windows bridge when permitted by the user's settings.
3. Execute those commands locally in PowerShell, Command Prompt, or Windows Python.
4. Receive execution results.
5. Insert or make results available in the ChatGPT composer for user review.
6. Maintain local safety and reliability state such as replay protection, duplicate prevention, diagnostics, and execution history.


RunRabbit does not automatically click Send in ChatGPT.


## Local processing and storage


RunRabbit does not require a RunRabbit cloud account or RunRabbit-operated backend service.


Extension state and history are stored locally using Chrome extension storage. The RunRabbit native host executes commands locally on the user's Windows computer. Native Messaging communication occurs between the Chrome extension and the locally installed RunRabbit application on the same computer.


RunRabbit may also create local diagnostic or execution logs on the user's computer.


## Data sharing and sale


RunRabbit does not sell user data.


RunRabbit does not use user data for advertising, creditworthiness, lending, or purposes unrelated to RunRabbit's stated functionality.


RunRabbit does not transfer captured ChatGPT content, commands, or execution results to RunRabbit-operated servers.


If the user chooses to send text from the ChatGPT composer, that submission is handled by ChatGPT according to the user's relationship with and settings for ChatGPT. RunRabbit does not automatically perform that submission.


## Chrome Web Store Limited Use


RunRabbit's use of information obtained from Chrome APIs is limited to providing or improving the extension's user-facing functionality.


RunRabbit does not use or transfer Chrome user data for personalized advertising, sale to data brokers, creditworthiness, or unrelated purposes.


## Data retention and deletion


RunRabbit keeps local extension state and execution/capture history on the user's device as needed for product functionality, diagnostics, reliability, and replay protection.


Users can clear the latest RunRabbit capture/execution from the extension interface. Additional extension data can be removed by clearing the extension's local storage or uninstalling the extension. Local RunRabbit application files and logs can be removed separately from Windows.


## Security


RunRabbit executes real local commands and is not a security sandbox. Users should review commands before allowing them to run, especially commands affecting important files, credentials, production systems, or sensitive data.


RunRabbit includes safeguards such as explicit arm/disarm control, explicit command triggers, replay protection, duplicate and in-flight execution protection, local high-risk command pattern checks, working-directory validation, draft protection, and fail-closed behavior when required execution state cannot be established safely.


## Third-party services


RunRabbit is designed to operate on supported ChatGPT pages in Chrome.


ChatGPT is a third-party service governed by its own terms and privacy practices. RunRabbit is not affiliated with or endorsed by OpenAI unless explicitly stated otherwise.


## Changes to this policy


This privacy policy may be updated when RunRabbit's functionality or data practices change. Material changes will be reflected in this public policy before or when the corresponding extension update is published.


## Contact


Questions about this privacy policy or RunRabbit's data practices can be sent to:


**abballinger81@gmail.com**