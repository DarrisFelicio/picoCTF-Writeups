# SSTI1

- **Category:** Web Exploitation
- **Point:** 100
- **Platform:** picoCTF

## 1. Challenge Description
I made a cool website where you can announce whatever you want! Try it out!
I heard templating is a cool and modular way to build web apps! Check out my website here!

## 2. Reconnaissance
Upon assessing the web application, I discovered an input form designed to display user announcements. To test how the server processes user input, I injected a basic mathematical payload enclosed in curly braces: `{{1+1}}`. The server reflected the input as `2`, confirming that the application is evaluating user input directly as code, which is a classic indicator of a Server-Side Template Injection (SSTI) vulnerability.

## 3. Vulnerability Analysis
The backend utilizes a Python-based templating engine (likely Jinja2 in a Flask application). The vulnerability occurs because the developer passed raw, unsanitized user input directly into a template rendering function (e.g., `render_template_string()`) instead of passing it safely as a variable. This allows an attacker to inject template directives and execute arbitrary Python code, leading to complete Remote Code Execution (RCE).

## 4. Exploitation
To exploit the SSTI, I utilized a sandbox escape payload to traverse the Python Method Resolution Order (MRO) and access the underlying `os` module. By accessing the `__globals__` dictionary, I was able to invoke `os.popen()` to execute system commands on the server.

Steps:
1. Navigated to the announcement form on the target website.
2. Injected a payload to list the contents of the current directory (Remote Code Execution):
   `{{self._TemplateReference__context.cycler.__init__.__globals__.os.popen('ls').read()}}`
3. The server reflected the directory listing, which revealed a suspicious file (e.g., `flag`).
4. Modified the payload to read the contents of the flag file:
   `{{self._TemplateReference__context.cycler.__init__.__globals__.os.popen('cat flag').read()}}`
5. Submitted the final payload, and the server responded with the contents of the flag.

## Flag
`picoCTF{s4rv3r_s1d3_t3mp14t3_1nj3ct10n5_4r3_c001_4675f3fa}`

## Lesson Learned
Never trust user input, especially when working with template engines. User input should always be passed to templates as context variables (e.g., `render_template('index.html', user_input=input)`), rather than concatenating or formatting the input directly into the template string itself.