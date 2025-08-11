The event editor is a powerful tool for songpack authors that makes creating and modifying Reactive Music events fun, quick, and easy!

On the left side, you will find a list of all events that will be exported to a saved `.yaml`. The lower portion lists disabled events which will not be exported to `.yaml`, but will be included in `.rmc` files.

To the right of the event list from top to bottom, you will find:
1. Event Condition inspector
2. Condition string preview
3. String libraries

## Inspector
The condition inspector allows you to remove conditions, and edit values for the Reactive Music configuration values such as `allowFallback`. The inspector also allows you to reorder conditions for easier readability / organization.

## Preview
The string preview allows you to create new events with the current string, add the current string to the selected event, or edit the string directly. `IMPORTANT⚠️:` do not use commas (`,`) or quotes (`"`) in the string preview to construct your condition. Please reference the events from the default `.rmc` file or a working Reactive Music `.yaml` to see how the events in the editor should be input. You should _not_ need to type your strings manually unless you are using Reactive Music's biome searching functionality or are declaring a modded dimension or biome.

## Library
The condition string library consists of three lists. From left to right, they contain:
1. Reactive Music event triggers
2. Configurable biomes
3. Configurable presets

You can use the drop down lists under the biomes and presets to select a different source for that library. To add new libraries, create a `.txt` file in the `config` directory of rmConfig with each entry on its own line. This is useful for modded environments, or with datapacks that introduce new biomes or dimensions.

<img width="1186" alt="Screenshot 2025-08-11 023908" src="https://github.com/user-attachments/assets/5e86221f-2b00-4ac5-abe8-1b26d1369825" />

# Event Importing
You can also import events from existing project files by clicking `Import` on the left side near the event list. This will open a new dialog where you can select the events to import, and whether to include the song entries with them.

<img width="361" height="368" alt="Screenshot 2025-08-11 024215" src="https://github.com/user-attachments/assets/522212cf-8388-4f79-9fcc-cb6c5aa3000a" />
