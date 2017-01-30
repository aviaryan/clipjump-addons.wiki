## simple script for convert file/folder path to text if clipformat is not [TXT.TIP_text]

__NOTICE:__

This convert __WILL__ changes type of item in clipbord !

just save below scripts into:

`[Clipjump]\plugins\pformat.pathToText.ahk`

```autohotkey

;@Plugin-Name PathToText
;@Plugin-Description Convert file/folder to it's path text
;@Plugin-Author Fonny (github: https://github.com/fjxhkj)
;@Plugin-Tags pformat
;@Plugin-version 0.0.1
;@Plugin-Previewable 0

;@Plugin-param1 Text to convert

plugin_pformat_pathToText(zin){
	zCS := getClipboardFormat(1)
	
	if (zCS != "[" TXT.TIP_text "]")
	{
		zin_copy := zin , STORE.ClipboardChanged := 1
		return zin_copy
	}
	else return zin
}
```