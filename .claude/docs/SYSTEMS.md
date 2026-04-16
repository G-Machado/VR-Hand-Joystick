# System Map
<!-- Initialized by doc-init on 2026-04-16. Updated by update-docs after each commit. -->

## Readme
path: Assets/TutorialInfo/Scripts/Readme.cs
type: ScriptableObject
depends: none
exposes: none
serialized: icon(Texture2D), title(string), sections(Section[]), loadedLayout(bool)

## ReadmeEditor
path: Assets/TutorialInfo/Scripts/Editor/ReadmeEditor.cs
type: CustomEditor
depends: Readme
exposes: RemoveTutorial(), SelectReadme()
serialized: none
notes: editor-only, handles automatic readme display and removal