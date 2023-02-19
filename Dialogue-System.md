# DialogueManager
The DialogueManager script, currently attached to the Game Manger GameObject, manages starting, progressing, and ending dialogue scenes.

![](https://media.discordapp.net/attachments/1000821854086369412/1076966213655216209/image.png)

It requires 5 fields to be set:
* **Dialogue UI:** the parent Dialogue UI object that will be enabled/disabled as scenes begin and end
* **Name Text Obj:** the object that contains a Text Mesh Pro - Text (UI) component that renders the speaker's name
* **Speech Text Obj:** the object that contains a Text Mesh Pro - Text (UI) component that renders the conversation text
* **Portrait Obj:** the object that contains a Raw Image component that will render dialogue portraits
* **Json Name:** the name of the JSON file (without .json) that contains the dialogue scenes that will be used in the current game scene

### DialogueManager methods:
* `StartDialogueScene(string sceneName)`: starts a dialogue scene by the provided `sceneName` if no dialogue scene is active
* `ProgressScene(int jump = 1)`: if a scene is active, progresses it by `jump` lines - defaults to 1
* `EndScene()`: ends the scene and disables the dialogue UI

# Dialogue JSON
Dialogue JSONs must be created in the `Resources/Dialogue/` folder to be accessible at runtime.

Dialogue scenes should be separated into different files by game scene (eg. tutorial arena dialogue should be in a different file from final boss dialogue)

They must follow the following structure, with any number of scenes and lines within a scene (this example contains 2 scenes with 3 lines each):
```
{
  "scenes": [
    {
      "sceneName": "exampleSceneName1",
      "lines": [
        {
          "name": "exampleName1",
          "text": "exampleText1",
          "portrait": "examplePortrait1"
        },
        {
          "name": "exampleName2",
          "text": "exampleText2",
          "portrait": "examplePortrait2"
        },
        {
          "name": "exampleName3",
          "text": "exampleText3",
          "portrait": "examplePortrait3"
        }
      ]
    },
    {
      "sceneName": "exampleSceneName2",
      "lines": [
        {
          "name": "exampleName1",
          "text": "exampleText1",
          "portrait": "examplePortrait1"
        },
        {
          "name": "exampleName2",
          "text": "exampleText2",
          "portrait": "examplePortrait2"
        },
        {
          "name": "exampleName3",
          "text": "exampleText3",
          "portrait": "examplePortrait3"
        }
      ]
    }
  ]
}
```

When setting `portrait`, include only the file name (eg. `snake.jpg` -> `snake`).

# Dialogue Portraits
Dialogue portraits must be saved into `Resources/Dialogue/Portraits` to be accessible during runtime.