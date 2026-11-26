# Attach to Helium

Read `DevToolsActivePort` in the running Helium profile's user data directory.
Use the port on line 1 and the WebSocket path on line 2, including its leading
slash, to form `ws://localhost:<port><path>`. Read the file each time a new
connection is needed because the endpoint can change when Helium restarts.

With Playwright CLI, run
`playwright-cli -s=helium attach --cdp="ws://localhost:<port><path>"`.
For other tools, follow their instructions for attaching to an existing
browser using the WebSocket endpoint.

If `DevToolsActivePort` is missing or attachment fails, ask the user to enable
remote debugging at `chrome://inspect/#remote-debugging` in Helium.
