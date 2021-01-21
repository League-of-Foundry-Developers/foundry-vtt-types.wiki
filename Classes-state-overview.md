This page provides a list of all classes in the `foundry.js` API file and their current update state for different foundry versions.
| State key   | Meaning                                                                                          |
|-------------|--------------------------------------------------------------------------------------------------|
| reviewed    | This class has been updated and reviewed by the repo owner                                       |
| in progress | This class is currently being worked on by the repo owner                                        |
| PR merged   | This class has been updated in a merge request, but not been entirely reviewed by the repo owner |
| PR started  | There is a pull request started to update these classes                                          |


| Class                        | Superclass                 | 0.7.9       |
|------------------------------|----------------------------|-------------|
| AudioHelper                  |                            | reviewed    |
| Collection                   | Map                        | reviewed    |
| Hooks                        |                            | reviewed    |
| ImageHelper                  |                            | reviewed    |
| KeyboardManager              |                            | reviewed    |
| ClientSettings               |                            | reviewed    |
| WorldSettingsStorage         | Map                        | reviewed    |
| SetupConfiguration           |                            | reviewed    |
| SocketInterface              |                            | reviewed    |
| SortingHelpers               |                            | reviewed    |
| GameTime                     |                            | reviewed    |
| VideoHelper                  |                            | reviewed    |
| Application                  |                            | reviewed    |
| FormApplication              | Application                | reviewed    |
| BaseEntitySheet              | FormApplication            | reviewed    |
| Localization                 |                            | reviewed    |
| HandlebarsHelpers            |                            | reviewed    |
| Game                         |                            | reviewed    |
| Roll                         |                            | reviewed    |
| DiceTerm                     |                            | reviewed    |
| MersenneTwister              |                            | reviewed    |
| Coin                         | DiceTerm                   | reviewed    |
| Die                          | DiceTerm                   | reviewed    |
| FateDie                      | DiceTerm                   | reviewed    |
| DicePool                     |                            | reviewed    |
| Canvas                       |                            | reviewed    |
| CanvasLayer                  | PIXI.Container             | reviewed    |
| PlaceableObject              | PIXI.Container             | reviewed    |
| PlaceablesLayer              | CanvasLayer                | reviewed    |
| ContextMenu                  |                            | in progress |
| Dialog                       | Application                |             |
| Draggable                    |                            |             |
| DragDrop                     |                            |             |
| TextEditor                   |                            |             |
| FilePicker                   | Application                |             |
| SearchFilter                 |                            |             |
| FormDataExtended             | FormData                   |             |
| Notifications                | Application                |             |
| Tabs                         |                            |             |
| Sidebar                      | Application                |             |
| SidebarTab                   | Application                |             |
| SidebarDirectory             | SidebarTab                 |             |
| ActorSheet                   | BaseEntitySheet            |             |
| CombatTrackerConfig          | FormApplication            |             |
| CombatantConfig              | FormApplication            |             |
| ActiveEffectConfig           | FormApplication            |             |
| FolderConfig                 | FormApplication            |             |
| GridConfig                   | FormApplication            |             |
| ImagePopout                  | FormApplication            |             |
| ItemSheet                    | BaseEntitySheet            |             |
| JournalSheet                 | BaseEntitySheet            |             |
| MacroConfig                  | BaseEntitySheet            |             |
| MeasuredTemplateConfig       | FormApplication            |             |
| PermissionControl            | BaseEntitySheet            |             |
| PlayerConfig                 | FormApplication            |             |
| PlaylistConfig               | BaseEntitySheet            |             |
| PlaylistSoundConfig          | FormApplication            |             |
| RollTableConfig              | BaseEntitySheet            |             |
| SceneConfig                  | BaseEntitySheet            |             |
| EntitySheetConfig            | FormApplication            |             |
| ChatBubbles                  |                            |             |
| HeadsUpDisplay               | Application                |             |
| SceneControls                | Application                |             |
| Hotbar                       | Application                |             |
| BasePlaceableHUD             | Application                |             |
| MainMenu                     | Application                |             |
| SceneNavigation              | Application                |             |
| Pause                        | Application                |             |
| PlayerList                   | Application                |             |
| AVConfig                     | FormApplication            |             |
| CameraPopoutAppWrapper       |                            |             |
| CameraViews                  | Application                |             |
| DrawingConfig                | FormApplication            |             |
| DrawingHUD                   | BasePlaceableHUD           |             |
| LightConfig                  | FormApplication            |             |
| NoteConfig                   | FormApplication            |             |
| AmbientSoundConfig           | FormApplication            |             |
| TileConfig                   | FormApplication            |             |
| TileHUD                      | BasePlaceableHUD           |             |
| TokenConfig                  | FormApplication            |             |
| TokenHUD                     | BasePlaceableHUD           |             |
| WallConfig                   | FormApplication            |             |
| EULA                         | Application                |             |
| InstallPackage               | Application                |             |
| SetupConfigurationForm       | FormApplication            |             |
| UpdateNotes                  | Application                |             |
| UserManagement               | FormApplication            |             |
| WorldConfig                  | FormApplication            |             |
| ChatPopout                   | Application                |             |
| SettingsConfig               | FormApplication            |             |
| ControlsReference            | Application                |             |
| InvitationLinks              | Application                |             |
| ModuleManagement             | FormApplication            |             |
| PermissionConfig             | FormApplication            |             |
| ActorDirectory               | SidebarDirectory           |             |
| ChatLog                      | SidebarTab                 |             |
| CombatTracker                | SidebarTab                 |             |
| CompendiumDirectory          | SidebarTab                 |             |
| ItemDirectory                | SidebarDirectory           |             |
| JournalDirectory             | SidebarDirectory           |             |
| MacroDirectory               | SidebarDirectory           |             |
| PlaylistDirectory            | SidebarDirectory           |             |
| SceneDirectory               | SidebarDirectory           |             |
| Settings                     | SidebarTab                 |             |
| FrameViewer                  | Application                |             |
| RollTableDirectory           | SidebarDirectory           |             |
| EntityCollection             | Collection                 |             |
| Compendium                   | Application                |             |
| EmbeddedEntity               |                            |             |
| Entity                       |                            | PR merged   |
| Actors                       | EntityCollection           | PR merged   |
| Actor                        | Entity                     | PR merged   |
| ActorTokenHelpers            |                            |             |
| CombatEncounters             | EntityCollection           |             |
| Combat                       | Entity                     | PR merged   |
| Folders                      | EntityCollection           | PR merged   |
| Folder                       | Entity                     | PR merged   |
| Items                        | EntityCollection           | PR merged   |
| Item                         | Entity                     | PR merged   |
| Journal                      | EntityCollection           | PR merged   |
| JournalEntry                 | Entity                     | PR merged   |
| Macros                       | EntityCollection           | PR merged   |
| Macro                        | Entity                     | PR merged   |
| Messages                     | EntityCollection           | PR merged   |
| ChatMessage                  | Entity                     | PR merged   |
| Playlists                    | EntityCollection           | PR merged   |
| Playlist                     | Entity                     | PR merged   |
| Scenes                       | EntityCollection           | PR merged   |
| Scene                        | Entity                     | PR merged   |
| RollTables                   | EntityCollection           | PR merged   |
| RollTable                    | Entity                     | PR merged   |
| Users                        | EntityCollection           | PR merged   |
| User                         | Entity                     | PR merged   |
| UserTargets                  | Set                        |             |
| ActiveEffect                 | EmbeddedEntity             |             |
| CanvasAnimation              |                            |             |
| ControlIcon                  | PIXI.Container             |             |
| TextureLoader                |                            |             |
| MouseInteractionManager      |                            |             |
| Quadtree                     |                            |             |
| Ray                          |                            |             |
| NormalizedRectangle          | PIXI.Rectangle             |             |
| ResizeHandle                 | PIXI.Graphics              |             |
| PointSource                  |                            |             |
| PreciseText                  | PIXI.Text                  |             |
| BackgroundLayer              | CanvasLayer                |             |
| DrawingsLayer                | PlaceablesLayer            |             |
| EffectsLayer                 | CanvasLayer                |             |
| LightingLayer                | PlaceablesLayer            |             |
| NotesLayer                   | PlaceablesLayer            |             |
| SightLayer                   | CanvasLayer                |             |
| SoundsLayer                  | PlaceablesLayer            |             |
| TemplateLayer                | PlaceablesLayer            |             |
| TilesLayer                   | PlaceablesLayer            |             |
| TokenLayer                   | PlaceablesLayer            |             |
| WallsLayer                   | PlaceablesLayer            |             |
| Drawing                      | PlaceableObject            |             |
| AmbientLight                 | PlaceableObject            |             |
| Note                         | PlaceableObject            |             |
| AmbientSound                 | PlaceableObject            |             |
| MeasuredTemplate             | PlaceableObject            |             |
| Tile                         | PlaceableObject            |             |
| Token                        | PlaceableObject            |             |
| Wall                         | PlaceableObject            |             |
| AbstractBaseShader           | PIXI.Shader                |             |
| StandardIlluminationShader   | AbstractBaseShader         |             |
| StandardColorationShader     | AbstractBaseShader         |             |
| TorchIlluminationShader      | StandardIlluminationShader |             |
| TorchColorationShader        | StandardColorationShader   |             |
| PulseIlluminationShader      | StandardIlluminationShader |             |
| PulseColorationShader        | StandardColorationShader   |             |
| EnergyFieldColorationShader  | StandardColorationShader   |             |
| ChromaColorationShader       | StandardColorationShader   |             |
| WaveIlluminationShader       | StandardIlluminationShader |             |
| WaveColorationShader         | StandardColorationShader   |             |
| FogColorationShader          | StandardColorationShader   |             |
| SunburstIlluminationShader   | StandardIlluminationShader |             |
| SunburstColorationShader     | StandardColorationShader   |             |
| LightDomeColorationShader    | StandardColorationShader   |             |
| EmanationColorationShader    | StandardColorationShader   |             |
| GhostLightIlluminationShader | StandardIlluminationShader |             |
| GhostLightColorationShader   | StandardColorationShader   |             |
| HexaDomeColorationShader     | StandardColorationShader   |             |
| RoilingIlluminationShader    | StandardIlluminationShader |             |
| BlackHoleIlluminationShader  | StandardIlluminationShader |             |
| Cursor                       | PIXI.Container             |             |
| DoorControl                  | PIXI.Container             |             |
| ControlsLayer                | CanvasLayer                |             |
| Ruler                        | PIXI.Container             |             |
| SpecialEffect                |                            |             |
| AutumnLeavesWeatherEffect    | SpecialEffect              |             |
| RainWeatherEffect            | SpecialEffect              |             |
| SnowWeatherEffect            | SpecialEffect              |             |
| BaseGrid                     | PIXI.Container             | PR started  |
| HexagonalGrid                | BaseGrid                   | PR started  |
| GridHighlight                | PIXI.Graphics              | PR started  |
| GridLayer                    | CanvasLayer                | PR started  |
| SquareGrid                   | BaseGrid                   |             |
| AVClient                     |                            |             |
| AVMaster                     |                            |             |
| AVSettings                   |                            |             |
| EasyRTCClient                | AVClient                   |             |
