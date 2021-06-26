Welcome to the MaintenanceMonitor wiki!

# Instructions

1. Run the application in IntelliJ to start the server
2. Open the "Maintenance Monitor.html" file in the browser to see the website 
3. To show a green screen on the website, send this POST message via the terminal: curl -X POST localhost:8080/api/monitor/mode/running 
4. To show a red screen, send this POST message: curl -X POST localhost:8080/api/monitor/mode/down ("down" can be replaced with any message that should be shown on the website)
5. To reset the screen, send this POST message: curl -X POST localhost:8080/api/monitor/reset/true

