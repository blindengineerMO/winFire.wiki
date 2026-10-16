Welcome to the winFire wiki!

Newest Features -
** Huge Performance Increases ** Especially with large postgres deployments.

Azure/Arc Discovery - NSG flows are being deprecated so we are implementing vnet flows instead.
https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-overview

AI Usage and Discovery with MCP Server - Built-In MCP Server for agent research tracking as well as custom inspection for AI traffic.

Docker Deployment - Included a scripted setup/installer for the stack on a dokploy instance (I just prefer dokploy for docker deployments). The compose included can be used with other solutions as well though, just a bit more manual.  The stack is broken into 3 layers with UI proxying the external access via traefik (UI/API/DB). Each layer can be independently expanded using the replicas=XX feature of your docker deployment.  This is for scaling things like the API or DB separately as your deployment grows. 