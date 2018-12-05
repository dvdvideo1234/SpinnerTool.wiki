### How can I translate the script into my native language?
This process is bind to changing the native language to your native using a convar callback to rebuild the tool `SENT` manager menu when you change the language used by the game. Make sure you use [this here list](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) of language codes and please use [ISO-639-1](https://en.wikipedia.org/wiki/ISO_639-1) as the game uses it also. You can find example [translation scripts here](https://github.com/dvdvideo1234/SpinnerTool/tree/master/lua/spinner/lang), where for every language there is a separate [Lua](https://www.lua.org/) file chunk which returns the translation mapper factory functional. Now create another file with the name of your native language and translate the script. You can find the [default ( English ) phrases here](https://github.com/dvdvideo1234/SpinnerTool/blob/91f6804972249a7129a025150a71557b438afe68/lua/weapons/gmod_tool/stools/spinner.lua#L51). Just copy these to your native file and replace the default ( English ) phrases with your native. After you are done save the [`*.lua`](https://fileinfo.com/extension/lua) source file in format [UTF-8](https://en.wikipedia.org/wiki/UTF-8) with [BOM](https://en.wikipedia.org/wiki/Byte_order_mark). If you find the title [`Oops missing ?`](https://www.youtube.com/watch?v=CduA0TULnow), in the menu, that's a hash error. *Please raise an issue in this repository instead of trying to [fix it](https://wreckitralph.wikia.com/wiki/Fix-It_Felix,_Jr._(character)) yourself!*  
  
**Note: The phrases that are not being translated will remain in English!**  

### Could you please show me translation credits?
![image][ref-cou-gb] [Deyan Dobromirov](https://www.facebook.com/deian.vasilev.73)  
![image][ref-cou-bg] [Deyan Dobromirov](https://www.facebook.com/deian.vasilev.73)  
![image][ref-cou-jp] [Petar Dimov](https://www.facebook.com/profile.php?id=100024029447115)

[ref-cou-gb]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/gb.png
[ref-cou-bg]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/bg.png
[ref-cou-ru]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/ru.png
[ref-cou-fr]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/fr.png
[ref-cou-jp]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/jp.png