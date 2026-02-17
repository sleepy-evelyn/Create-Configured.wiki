- If `uniqueTrainNames` is enabled in `create-configured-client.toml`, any assembled train will automatically be given a unique name instead of `Unnamed Train Carriage [number]`.
- This helps identify who assembled the train even if a trains name hasn't been set.
- Each randomly generated name takes inspiration from real life and can be represented in a JSON format provided by this mod (as shown below).

## Making custom names
You can make your own custom train names and place them in `/assets/create_configured/train_names`.
The name of the JSON file doesn't matter but it's best to use an obvious identifier like `lner.json` or `shinkansen.json`.

You can check out examples of names included in Create Configured [here](TODO)

## Simple Names
By default train names take the following format:
```json5
// {operator} - Players name
// {number} - Zero-padded number between 1 > 9999
{operator} {number} {name}
```
For e.g. a randomly generated name could be: `Sleepy_Evelyn 0456 Steaming Billy`

If you are happy with this format you do not need to create a `name_generator` and can start providing custom train names.

```json5
{
  // A array of in-game locale codes: minecraft.wiki/w/Language. Used to target specific languages.
  // If excluded train names will be included for all players regardless of set language.
  "locales": ["en_gb", "lzh"]
  // 
  "names": [
    // TODO
  ]
}
```

## Advanced Names
For train names that don't match a simple format (above) you can define your own `name_generator`.

```json5
{
  "name_generator": {
    // Sets a unique train operator name
    // (optional, default = players name)
    "operator": "LNER",
    // A set of codes that can be used alongside the trains number 
    // (optional, default = N/A)
    "codes": ["TG", "N", "O"],
    "number_format": {
      // Range of numbers that can be randomly generated
      "range": {
        "min": 0, "max": 100
      },
      // Whether the number should be zero padded. For e.g. 004 instead of 4. 
      // (optional, default = false)
      "zero_pad": true
    },
    // Creates a template for the trains name. Examples of names that could be produced...
    // • LNER TG-034 Pacific Western
    // • LNER N-245 Pacific Eastern
    "template": "{operator} {code}-{number} {name}"
  },
  "locales": ["en_us"]
  "names": [
    // TODO
  ]
}
```


