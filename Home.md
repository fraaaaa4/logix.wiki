Welcome to the logix wiki!

# Roadmap
## Testfire
- Printing: inside File menu, document preview, all with system dialogs
- Theme modes: **System** (Rectify11-compliant), **Light/Dark/Solarized Dark/Solarized Light** (sadly all forced and custom...)
- Selection of words, functions, rows, columns, syntaxes from Edit menu
- Recent files inside the file menu
- Primitive Personalisation features: Aurora (done), Start Page (enable/disable components and at startup), Theming (base one), Accent Colour (again, base one)

## Indev
No version is specified for this phase as of now, nor it will start recently.
- Full support to all the other languages (Intellisense menus)
- "Show commits" view - show what changes from one version of your file to another
- Command Palette, Tasks Pane, Clipboard Pane, Object Browsing
- Custom toolbar, menu and hotkeys editing
- Autoindent, tooltips and hints for Prolog and others
- Aurora SVG Editor (standalone app)
- Move and edit widgets inside the Start Page, and add a background too + blur effect if possible

## Infdev
This section is for the stuff that's way out in the future, even more so than indev.
- Split view/MDI multi-windowing together with tabs
- Prolog C# implementation
- Dynamic Intellisense menu which can automatically add and remove custom functions

# Gramlex
## What is Gramlex?
Ever since the Testfire November 12th Version, I've decided to build a new app inside Logix called "Gramlex". Gramlex is a GUI front-end for JFlex and ByaccJ. In our uni lab, we have to use both tools, and is painfully tedious/slow to use them like this: you have to open the jar, then pick the file from a broken XP file picker, then click generate, then open a cmd inside the byaccj dir and generate it, then move the java files over to your project directory, open another cmd, compile them, and then run them.
Gramlex streamlines all of this with a simple GUI: you put in your JFlex and ByaccJ path the first time you run Logix, you put in what lexer/parser file you want, what output directory you want, and click "Generate". Gramlex automatically calls JFlex, ByaccJ, deletes old files, moves the files, and compiles them for you too, **all with the press of a single button**. Under Output you can see what it does for errors and such, and- that's it.

![immagine](https://github.com/fraaaaa4/logix/assets/87281326/6d4801e1-212c-4233-b7f2-d896c51ae0c7)

## Plans for Gramlex
Gramlex is currently on **Hyperdemo Edition**: this is the first demo version, which means that the basic and most important features already work (aka that if you need to use it, it works). The only thing that isn't implemented yet are the advanced JFlex and ByaccJ options.

Gramlex will be offered in two editions:
- **Logix Edition**: this will be the in-built version inside Logix, which sports these changes: Appearance/Startup settings will be inside the Logix settings (Gramlex can follow Logix's settings too), Gramlex will be able to automatically get the lexer/parser files directly from Logix if you have them opened, Gramlex integration can be disabled from Logix. There's an option to also just start Gramlex instead of starting Logix before.
- **Standalone Edition**: this will be a separate exe file from Logix. It won't be able to automatically open files from Logix, nor have shared settings between Logix and Gramlex. It will still maintain all the Appearance and Startup settings from Logix, but directly built in into the Gramlex settings (although it won't feature the Aurora color variants).

TLDR: the only difference between the two editions is that in the integrated version, common settings are in Logix, and certain functions are shared between them. The Standalone Edition, obviously, doesn't have these ones integrated with Logix but on their own.

***Work on Standalone Edition will start after I finish Logix Edition***, since it should be pretty easy to import it (just import the cs and a few properties from Logix).

# A note about theming
I'll be recently introducing custom themes in Logix, and there will be three variants:
- **System**: this version is better with custom themes. It fully uses all the system colours of Windows to automatically adapt to your current theme, and current accent colour. In this theme mode, the app is fully compatible with any theme on any version of Windows, AccentColorizer, MicaForEveryone and every other customization app. It uses the msstyle engine to render everything.
- **Light and Dark mode**: due to Microsoft not knowing how to use their own theming engine for Windows, I've found myself obliged to plan on introducing a custom light and dark mode, otherwise it wouldn't work well. Light Mode is for also System users which have a dark theme but want a light mode theme nonetheless. For dark mode instead, I'll be manually changing *each and every color value* from a system one to a hardcoded custom one (beautiful, I know). I'll at least put them into the Resources so I can easily edit them. Beware that msstyle theme components such as tabs, checkboxes, textboxes, radio buttons might not look right in both modes, since it's all a custom implementation (Thanks Microsoft, again). I'll try to see if I can hack in the WinRT Win32 dark mode bs. 

Actually developing stuff theme-aware can lead to moments like this: no matter the theme you apply on XP (and consequentially, on any Windows version on which this program can run), Windows will just automatically adapt every control to suit the theme you have currently applied, thus achieving a consistent and native look effectively on any version of Windows, without using custom code or custom libraries. Microsoft doesn't understand this (and neither certain developers).
![immagine](https://github.com/fraaaaa4/logix/assets/87281326/3df62478-1b64-491e-b190-5487af886d8e)


## Accent colouring
I'll try to implement accent colouring by calling the modern Windows APIs, but I suggest to just install AccentColorizer and use as is. Logix now uses the Highlight and HighlightMenu colors, and not only it makes the app much more flexible (since, in this way, it automatically fully works on any version of Windows on which this can run), it also takes zero lines of code to do. 

# Compatibility
So far I haven’t had lots of success in having it running on different versions of Windows. So far, it seems it’s a problem linked to .NET Framework.

## Compatibility tests as of now:
-**Windows 98 SE/ME**: works with .NET Framework 2.0 (note 1). The .NET Transitions library and Fluent toolbar isn't supported. Only versions before the 29th October one do work.
![Windows 98-2023-10-29-02-04-44](https://github.com/fraaaaa4/logix/assets/87281326/f414094b-8166-49e7-a3e9-e9ffe188fdc2)


- **Windows 2000**: works with .NET Framework 2.0 (note 1). The .NET Transitions library isn't supported.
![Windows 2000 Personal-2023-10-29-01-22-04](https://github.com/fraaaaa4/logix/assets/87281326/e90ce90f-4657-4360-850d-cc4516077f1b)

- **Windows XP with OneCoreAPI**/without OneCoreAPI: works with .NET Framework 2.0 (note 1)
![Windows XP Professional-2023-10-29-01-07-29](https://github.com/fraaaaa4/logix/assets/87281326/acd75b4e-0cab-4542-b8f5-d179ee7e4958)

- **Windows XP SP3 with VS2005 installed**: works flawlessly (note 1)
![](https://user-images.githubusercontent.com/87281326/274299935-f2bf4b20-34d5-428d-87d0-5ed88c4649ca.png)

- **Windows Vista SP2**: works with .NET Framework 2.0 (note 1) (sorry if it's in Aero Basic, it just disabled Aero)
![Windows 7 x64-2023-10-29-01-05-27](https://github.com/fraaaaa4/logix/assets/87281326/9f2440a6-854a-424b-b43f-a00e04737ea6)

- **Windows 7 SP1**: works with .NET Framework 2.0 (note 1)
![Windows 7 x64-2023-10-29-00-58-39](https://github.com/fraaaaa4/logix/assets/87281326/7c035a1d-2cc8-4983-ab4d-3acd291a5468)

- **Windows 10/11 with VS2005 installed**: works flawlessly
- **Windows 10/11 with .NET Framework 3.5/4**: works flawlessly
- **Wine**: not tested yet

(note 1): loading SVGs inside the web browser component doesn't work - works only with Adobe SVG (partially), and if you use a custom Aurora