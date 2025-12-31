Display `nvidia-smi` output in your waybar!

[![waybar-module-nvidia-smi](./screenshot.png)]

# Installation

Clone this repo in your `$XDG_CONFIG_HOME/waybar/custom` directory.

In your waybar config file..define the custom module by adding the following.
Update the path where you have it installed.

Make sure you add your new `custom/nvidia-smi` to the waybar modules list!

```json
{
  "custom/nvidia-smi": {
    "format": "{text}",
    "exec": "$XDG_CONFIG_HOME/waybar/custom/nvidia-smi/nvidia-smi",
    "return-type": "json",
    "interval": 5,
    "tooltip": true
  }
}
```
