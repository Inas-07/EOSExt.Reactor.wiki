# Template with detailed explanation.

```
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      // reactor instance indexer.
      // IMPORTANT NOTE: you DON'T need to setup ReactorShutdown objective by vanilla!
      //                 'Reactor instance' is the reactor custom geomorph.
      //                 i.e. Although you don't need to setup the objective by vanilla, you still need a reactor zone with reactor geomorph.
      "DimensionIndex": "Reality",
      "LayerType": "MainLayer",
      "LocalIndex": "Zone_0",
      "InstanceIndex": 0, // in most cases just set 'InstanceIndex' to 0. 
                          // You only need to concern about the index when you have 2 reactors in a zone.

      // Reactor terminal customization
      "ReactorTerminal": {
        "LocalLogFiles": [],
        "UniqueCommands": [],
        "PasswordData": {
          "PasswordProtected": false,
          "PasswordHintText": "Password Required." ,
          "GeneratePassword": true,
          "PasswordPartCount": 1,
          "ShowPasswordLength": false,
          "ShowPasswordPartPositions": false,
          "TerminalZoneSelectionDatas": [
            [
              {
                // Look at the terminal indexer:
                // YES, putting password in other layer, dimension is possible.
                "DimensionIndex": "Reality", 
                "LayerType": "MainLayer", 
                "LocalIndex": "Zone_0",
                "SeedType": "SessionSeed",
                "TerminalIndex": 0,
                "StaticSeed": 0
              }
            ]
          ]
        }
      },

      "LightsOnFromBeginning": true,

      // Puzzle to activate when command 'reactor_shutdown' is input.
      // Can be set to 0, by which reactor shutdown will be initiated upon command being input.
      "ChainedPuzzleToActive": 4,

      // Execute warden objective event when shutdown is initiated.
      "EventsOnActive": [],

      // Put verification on terminal, instead of just being presented to player on screen.
      "PutVerificationCodeOnTerminal": true,

      // Used when "PutVerificationCodeOnTerminal" is true.
      // Put the code on the specified terminal.
      "VerificationCodeTerminal": {
        // Terminal indexer.
        "DimensionIndex": "Reality",
        "LayerType": "MainLayer",
        "LocalIndex": "Zone_12",
        "InstanceIndex": 0
      },

      // Vanilla 'ChainedPuzzleMidObjective'
      "ChainedPuzzleOnVerification": 0,

      // Execute warden objective event when shutdown puzzle activates.
      "EventsOnShutdownPuzzleStarts": [],

      // Execute warden objective event when shutdown puzzle completes.
      "EventsOnComplete": []
    }
  ]
}
```