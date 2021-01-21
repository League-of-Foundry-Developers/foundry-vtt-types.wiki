This page provides a list of all classes in the `foundry.js` API file and their
current update state for different foundry versions.

| State key   | Amount | Meaning                                                                                          |
|-------------|--------|--------------------------------------------------------------------------------------------------|
| outdated    | 146    | This class has not been updated to the Foundry VTT release                                       |
| in progress | 1      | This class is currently being worked on by the repo owner                                        |
| PR started  | 4      | There is a pull request started to update these classes                                          |
| PR merged   | 22     | This class has been updated in a merge request, but not been entirely reviewed by the repo owner |
| reviewed    | 29     | This class has been updated and reviewed by the repo owner                                       |

Progress bar: `[#############.....................................] 25.24%`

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
| Dialog                       | Application                | outdated    |
| Draggable                    |                            | outdated    |
| DragDrop                     |                            | outdated    |
| TextEditor                   |                            | outdated    |
| FilePicker                   | Application                | outdated    |
| SearchFilter                 |                            | outdated    |
| FormDataExtended             | FormData                   | outdated    |
| Notifications                | Application                | outdated    |
| Tabs                         |                            | outdated    |
| Sidebar                      | Application                | outdated    |
| SidebarTab                   | Application                | outdated    |
| SidebarDirectory             | SidebarTab                 | outdated    |
| ActorSheet                   | BaseEntitySheet            | outdated    |
| CombatTrackerConfig          | FormApplication            | outdated    |
| CombatantConfig              | FormApplication            | outdated    |
| ActiveEffectConfig           | FormApplication            | outdated    |
| FolderConfig                 | FormApplication            | outdated    |
| GridConfig                   | FormApplication            | outdated    |
| ImagePopout                  | FormApplication            | outdated    |
| ItemSheet                    | BaseEntitySheet            | outdated    |
| JournalSheet                 | BaseEntitySheet            | outdated    |
| MacroConfig                  | BaseEntitySheet            | outdated    |
| MeasuredTemplateConfig       | FormApplication            | outdated    |
| PermissionControl            | BaseEntitySheet            | outdated    |
| PlayerConfig                 | FormApplication            | outdated    |
| PlaylistConfig               | BaseEntitySheet            | outdated    |
| PlaylistSoundConfig          | FormApplication            | outdated    |
| RollTableConfig              | BaseEntitySheet            | outdated    |
| SceneConfig                  | BaseEntitySheet            | outdated    |
| EntitySheetConfig            | FormApplication            | outdated    |
| ChatBubbles                  |                            | outdated    |
| HeadsUpDisplay               | Application                | outdated    |
| SceneControls                | Application                | outdated    |
| Hotbar                       | Application                | outdated    |
| BasePlaceableHUD             | Application                | outdated    |
| MainMenu                     | Application                | outdated    |
| SceneNavigation              | Application                | outdated    |
| Pause                        | Application                | outdated    |
| PlayerList                   | Application                | outdated    |
| AVConfig                     | FormApplication            | outdated    |
| CameraPopoutAppWrapper       |                            | outdated    |
| CameraViews                  | Application                | outdated    |
| DrawingConfig                | FormApplication            | outdated    |
| DrawingHUD                   | BasePlaceableHUD           | outdated    |
| LightConfig                  | FormApplication            | outdated    |
| NoteConfig                   | FormApplication            | outdated    |
| AmbientSoundConfig           | FormApplication            | outdated    |
| TileConfig                   | FormApplication            | outdated    |
| TileHUD                      | BasePlaceableHUD           | outdated    |
| TokenConfig                  | FormApplication            | outdated    |
| TokenHUD                     | BasePlaceableHUD           | outdated    |
| WallConfig                   | FormApplication            | outdated    |
| EULA                         | Application                | outdated    |
| InstallPackage               | Application                | outdated    |
| SetupConfigurationForm       | FormApplication            | outdated    |
| UpdateNotes                  | Application                | outdated    |
| UserManagement               | FormApplication            | outdated    |
| WorldConfig                  | FormApplication            | outdated    |
| ChatPopout                   | Application                | outdated    |
| SettingsConfig               | FormApplication            | outdated    |
| ControlsReference            | Application                | outdated    |
| InvitationLinks              | Application                | outdated    |
| ModuleManagement             | FormApplication            | outdated    |
| PermissionConfig             | FormApplication            | outdated    |
| ActorDirectory               | SidebarDirectory           | outdated    |
| ChatLog                      | SidebarTab                 | outdated    |
| CombatTracker                | SidebarTab                 | outdated    |
| CompendiumDirectory          | SidebarTab                 | outdated    |
| ItemDirectory                | SidebarDirectory           | outdated    |
| JournalDirectory             | SidebarDirectory           | outdated    |
| MacroDirectory               | SidebarDirectory           | outdated    |
| PlaylistDirectory            | SidebarDirectory           | outdated    |
| SceneDirectory               | SidebarDirectory           | outdated    |
| Settings                     | SidebarTab                 | outdated    |
| FrameViewer                  | Application                | outdated    |
| RollTableDirectory           | SidebarDirectory           | outdated    |
| EntityCollection             | Collection                 | outdated    |
| Compendium                   | Application                | outdated    |
| EmbeddedEntity               |                            | outdated    |
| Entity                       |                            | PR merged   |
| Actors                       | EntityCollection           | PR merged   |
| Actor                        | Entity                     | PR merged   |
| ActorTokenHelpers            |                            | outdated    |
| CombatEncounters             | EntityCollection           | outdated    |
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
| UserTargets                  | Set                        | outdated    |
| ActiveEffect                 | EmbeddedEntity             | outdated    |
| CanvasAnimation              |                            | outdated    |
| ControlIcon                  | PIXI.Container             | outdated    |
| TextureLoader                |                            | outdated    |
| MouseInteractionManager      |                            | outdated    |
| Quadtree                     |                            | outdated    |
| Ray                          |                            | outdated    |
| NormalizedRectangle          | PIXI.Rectangle             | outdated    |
| ResizeHandle                 | PIXI.Graphics              | outdated    |
| PointSource                  |                            | outdated    |
| PreciseText                  | PIXI.Text                  | outdated    |
| BackgroundLayer              | CanvasLayer                | outdated    |
| DrawingsLayer                | PlaceablesLayer            | outdated    |
| EffectsLayer                 | CanvasLayer                | outdated    |
| LightingLayer                | PlaceablesLayer            | outdated    |
| NotesLayer                   | PlaceablesLayer            | outdated    |
| SightLayer                   | CanvasLayer                | outdated    |
| SoundsLayer                  | PlaceablesLayer            | outdated    |
| TemplateLayer                | PlaceablesLayer            | outdated    |
| TilesLayer                   | PlaceablesLayer            | outdated    |
| TokenLayer                   | PlaceablesLayer            | outdated    |
| WallsLayer                   | PlaceablesLayer            | outdated    |
| Drawing                      | PlaceableObject            | outdated    |
| AmbientLight                 | PlaceableObject            | outdated    |
| Note                         | PlaceableObject            | outdated    |
| AmbientSound                 | PlaceableObject            | outdated    |
| MeasuredTemplate             | PlaceableObject            | outdated    |
| Tile                         | PlaceableObject            | outdated    |
| Token                        | PlaceableObject            | outdated    |
| Wall                         | PlaceableObject            | outdated    |
| AbstractBaseShader           | PIXI.Shader                | outdated    |
| StandardIlluminationShader   | AbstractBaseShader         | outdated    |
| StandardColorationShader     | AbstractBaseShader         | outdated    |
| TorchIlluminationShader      | StandardIlluminationShader | outdated    |
| TorchColorationShader        | StandardColorationShader   | outdated    |
| PulseIlluminationShader      | StandardIlluminationShader | outdated    |
| PulseColorationShader        | StandardColorationShader   | outdated    |
| EnergyFieldColorationShader  | StandardColorationShader   | outdated    |
| ChromaColorationShader       | StandardColorationShader   | outdated    |
| WaveIlluminationShader       | StandardIlluminationShader | outdated    |
| WaveColorationShader         | StandardColorationShader   | outdated    |
| FogColorationShader          | StandardColorationShader   | outdated    |
| SunburstIlluminationShader   | StandardIlluminationShader | outdated    |
| SunburstColorationShader     | StandardColorationShader   | outdated    |
| LightDomeColorationShader    | StandardColorationShader   | outdated    |
| EmanationColorationShader    | StandardColorationShader   | outdated    |
| GhostLightIlluminationShader | StandardIlluminationShader | outdated    |
| GhostLightColorationShader   | StandardColorationShader   | outdated    |
| HexaDomeColorationShader     | StandardColorationShader   | outdated    |
| RoilingIlluminationShader    | StandardIlluminationShader | outdated    |
| BlackHoleIlluminationShader  | StandardIlluminationShader | outdated    |
| Cursor                       | PIXI.Container             | outdated    |
| DoorControl                  | PIXI.Container             | outdated    |
| ControlsLayer                | CanvasLayer                | outdated    |
| Ruler                        | PIXI.Container             | outdated    |
| SpecialEffect                |                            | outdated    |
| AutumnLeavesWeatherEffect    | SpecialEffect              | outdated    |
| RainWeatherEffect            | SpecialEffect              | outdated    |
| SnowWeatherEffect            | SpecialEffect              | outdated    |
| BaseGrid                     | PIXI.Container             | PR started  |
| HexagonalGrid                | BaseGrid                   | PR started  |
| GridHighlight                | PIXI.Graphics              | PR started  |
| GridLayer                    | CanvasLayer                | PR started  |
| SquareGrid                   | BaseGrid                   | outdated    |
| AVClient                     |                            | outdated    |
| AVMaster                     |                            | outdated    |
| AVSettings                   |                            | outdated    |
| EasyRTCClient                | AVClient                   | outdated    |
