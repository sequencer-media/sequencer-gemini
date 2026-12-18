# Sequencer for Antigravity

Create images, video and audio, compare generation costs, and edit projects in [Sequencer](https://sequencer.media/). This plugin includes the Sequencer skill and a hosted MCP connection. You need a Sequencer account.

## Install the plugin

With the [current Antigravity CLI](https://antigravity.google/docs/cli/) installed, run this command in a terminal.

```sh
agy plugin install https://github.com/sequencer-media/sequencer-gemini
```

For the Antigravity app without the CLI, [download the plugin](https://github.com/sequencer-media/sequencer-gemini/archive/refs/heads/main.zip), unzip it and place the folder containing `plugin.json` in your project's `.agents/plugins/` directory. Reopen the project.

If Sequencer appears in **Customizations > Marketplace**, you can select **Sequencer > Add** instead. Choose one installation method to avoid duplicate tools.

## Connect your account

1. Start a new conversation in Antigravity. Sign in to Sequencer in your browser and approve access when prompted.
2. If you need to reconnect, open **Customizations > Installed** in the app or enter `/plugin` in the CLI. Under **Installed**, expand **Sequencer** and choose **Sign in**.
3. Try this read-only prompt to check the connection without spending credits.

> Use Sequencer to list three available video models. Don’t generate media or change any projects.

## Connect only the MCP server

To use the hosted tools without the plugin skill, open **Customizations > Installed > MCP Servers** and choose **Copy Config File Path**. In Antigravity IDE, use **MCP Servers > Manage MCP Servers > View raw config**. Open `mcp_config.json` and add the `sequencer` entry to your existing `mcpServers` object. For an empty file, use the full example.

```json
{
  "mcpServers": {
    "sequencer": {
      "serverUrl": "https://mcp.sequencer.media/"
    }
  }
}
```

Save the file, refresh the MCP server list and complete browser sign-in.

## Permissions and pricing

The plugin uses OAuth to access your Sequencer account. Tool requests send the data needed for the requested task to Sequencer. Keep credentials out of chat and configuration files. Ask for a quote and approve a budget before generating media. Paid requests use your Sequencer balance or plan allowance.

## Gemini CLI

For accounts with Gemini CLI access, install the extension with the following command and use `/mcp` to authenticate.

```sh
gemini extensions install https://github.com/sequencer-media/sequencer-gemini
```

[Setup and pricing](https://sequencer.media/plugin?source=antigravity) · [Support](mailto:support@sequencer.media) · [Privacy](https://sequencer.media/privacy-policy) · [Terms](https://sequencer.media/terms-of-service) · [MIT license](LICENSE)
