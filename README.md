# Playwright Typescript + Github Copilot Boilerplate


# AI test preparation


## Setup required
- <b>Github Copilot</b>
- <b>MCP tool - Playwright</b>
    - step 1 - open the MCP configuration
        ```bash
        click "command + shift + P" -> choose "MCP: Open User Configuration"
        ```
    - step 2 - put playwright server on mcp.json
        ```json
        {
            "servers": {
                "playwright": {
                    "command": "npx",
                    "args": [
                        "@playwright/mcp@latest"
                    ]
                }
            },
            "inputs": []
        }
        ``` 
    - step 3 - running the MCP server - playwright
        ```bash
        click "command + shift + P" -> choose "MCP: List Server" -> choose "playwright" -> choose "Start Server"
        ```


## Running the test
- <b>Provide prompt for AI generate test cases and Playwright test code in the ./prompts/prompt.md file</b> 
- <b>Write instruction on chat box github copilot</b>
    ```bash
    Run test {URL}
    based on PRD : #file:sample PRD.md 
    ```


## Finishing (Compile the files)
- <b>Compile to ZIP our workspace</b>
    - step 1 - make sure you are in the correct workspace
        ```bash
        type "pwd" and "enter" on terminal 

        expectation : /Users/mekari/Documents/github/playwright
        ```
    - step 2 - Zip your folder
        ```bash
        zip -r playwright.zip .
        ```