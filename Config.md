ScriptExecutor uses a config file to define script configurations that can be executed by the server/players. Typical to other plugins, ScriptExecutor uses YAML file format. Currently, players with the `scriptexecutor.scriptexecute` permission have access to all defined script configurations.

# **Security Warning**
ScriptExecutor executes scripts/commands in the userspace of the server's java process. For security reasons, this plugin has been designed so only explicitly defined commands/scripts can be run, so server admins can choose what to expose through the game.

## Verbose Mode

Set `verbose` to true to enable detailed feedback in the console and player when running commands. Useful for debugging config setups.

## Script Configurations
Configurations are specified in the `Scripts` section of the config file. An example configuration is below:
```YAML
scripts:
  hello:
    commands: [java, --version]
    default:
      wrapOutput: true
    configurations:
      player:
        logFile: false
      console:
        logFile: true
```

`hello` is the name of the configuration. Inside the configuration, there are a number of options that can be specified. The only required option is `commands`. The `commands` option is where you specify the command/script to execute. An example of executing a script: `commands: [sh, test.sh]`. A detailed list of the available configuration options can be found [here](#configuration-options). 

### Configuration Structure
Scripts have the following structure:
| Structure   | Description | Required |
| :---        | :---        | :---     |
| commands    | An array of strings. Used to defined the command executed. | Yes |
| default      | A section containing default configuration options to be set for all configuration schemes      | Optional |
| configurations   | Defines configuration schemes that can be executed.       | Optional |

### Configuration Schemes
Schemes give users various profiles to use when executing scripts. Configuration options are applied in the following order: 
1. [Root defaults node](#defaults-node)
2. Script defaults node
3. Configuration scheme node
