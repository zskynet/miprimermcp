# Mi Primer MCP

Este es mi primer proyecto usando Model Context Protocol (MCP) con configuraciones para Terraform y Azure.

## Descripción

Este repositorio contiene la configuración de MCP para VS Code que incluye:

- **Terraform MCP Server**: Servidor oficial de HashiCorp para integración con Terraform usando Docker
- **Azure MCP Server**: Servidor de Microsoft para integración con servicios de Azure usando NPM

## Configuración

La configuración se encuentra en `.vscode/mcp.json` e incluye:

### Terraform MCP Server
- Utiliza la imagen Docker oficial: `hashicorp/terraform-mcp-server`
- Configurado sin autenticación para desarrollo local

### Azure MCP Server  
- Utiliza el paquete NPM: `@azure/mcp`
- Requiere `az login` para autenticación con Azure

## Uso

1. Asegúrate de tener Docker instalado para Terraform MCP
2. Instala Node.js y Azure CLI para Azure MCP
3. Auténticate con Azure: `az login`
4. Reinicia VS Code para que tome la configuración

## Recursos Creados

Como demostración, se crearon los siguientes recursos en Azure:
- Resource Group: `primerrgconmcp` 
- Red Virtual: `myVnet` con CIDR `10.1.0.0/16`

## Referencias

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server)
- [Azure MCP Server](https://www.npmjs.com/package/@azure/mcp)