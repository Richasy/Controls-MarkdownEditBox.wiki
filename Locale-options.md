`EditorLocaleOptions` is used for localization, The monaco-editor is a bit difficult to localize and cannot be changed at runtime (maybe somewhere has a good solution, but I didn't find it). So the text configuration defined here is specific to the context menu of the editor.

By default, the control provides two localization configurations, Simplified Chinese and English. If you want to define a new language, you can refer to [en-US.json](https://github.com/Richasy/Controls-MarkdownEditBox/blob/master/Markdown-Edit-Box/Assets/en-US.json) to create a language definition file and import it as follows:

```csharp
var myLocaleFile = await StorageFile.GetFileFromApplicationUriAsync(new Uri("ms-appx:///Assets/zh-TW.json"));
string myLocaleJson = await FileIO.ReadTextAsync(myLocaleFile);
var localeOptions = EditorLocaleOptions.CreateOptions("zh-TW", myLocaleJson);
```

If you happen to need simplified Chinese or English localization configuration, you can directly call 

`EditorLocaleOptions.GetDefaultZhOptionsAsync()` or `EditorLocaleOptions.GetDefaultEnOptionsAsync()` 

to get the corresponding configuration.