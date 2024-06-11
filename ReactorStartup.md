# Template with detailed explanation

```
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      // Reactor instance indexer.
      // IMPORTANT NOTE: different from other features of ExtraObjectiveSetup, 
      //                 to setup a customized ReactorStartup, you need to setup the objective in Vanilla first!
      "DimensionIndex": "Reality",
      "LayerType": "MainLayer",
      "LocalIndex": "Zone_0",
      "InstanceIndex": 0, // i-th reactor instance in the specified zone (in most cases this should be 0)
      
      // Reactor terminal customization
      // You can: 
      // 1. setup custom command on the reactor terminal,
      // 2. password the reactor terminal (putting password log on terminal in other layers is also possible)
      "ReactorTerminal": {
        "LocalLogFiles": [],
        "UniqueCommands": [
          {
            "Command": "",
            "CommandDesc": "",
            "PostCommandOutputs": [],
            "CommandEvents": [],
            "SpecialCommandRule": "Normal"
          }
        ],
        "PasswordData": {
          "PasswordProtected": false,
          "Password": "",
          "PasswordHintText": "Password Required.",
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
      "EventsOnActive": [],   // execute events when reactor starts.
      "StartupOnDrop": false, // initiate startup upon drop.
      "Overrides": [
        // Customize each wave
        {
          // wave indexer; '0' denotes the first wave.
          "WaveIndex": -1, 

          // change how verification should be performed.
          // Verification type:
          // NORMAL: vanilla
          // BY_SPECIAL_COMMAND: Verification log is replaced by a special command on the terminal.
          //                     Instead of going back to reactor and input the code,
          //                     you complete the verification by inputting the command on the terminal.
          //                     This mechanism is identical to the ones presented in deprecated rundowns 'Modulation' (D2 level) and 'Paradigm'.
          // BY_WARDEN_EVENT: Verification log is removed. Verification is completed via a specific, predefined warden objective event.
          //                  Executing the event will be the only means to complete the verification.
          //                  This can also be used to disable verification, while keeping current reactor wave active, 
          //                  resulting in an infinite reactor wave.
          "VerificationType": "NORMAL", // acceptable value: "NORMAL", "BY_SPECIAL_COMMAND", "BY_WARDEN_EVENT"

          // Hide timer during verification.
          // This is useful when verification time is set to a super-long time.
          "HideVerificationTimer": false, 

          // Move verification zone.
          // Useful when you want to put your verification code / command in the zone in other layers.
          "ChangeVerifyZone": false,

          // Used only when "ChangeVerifyZone" is set to true.
          "VerifyZone": {
            // Verification terminal indexer (IT IS TERMINAL!)
            "DimensionIndex": "Reality",
            "LayerType": "MainLayer",
            "LocalIndex": "Zone_0",
            "InstanceIndex": 0
          },

          # display custom verification HUD display text
          "UseCustomVerifyText": false,
          "VerifySequenceText": "HELLO WORLD" // text to display. Accept plain text or TextDB id.
        }
      ]
    }
  ]
}
```