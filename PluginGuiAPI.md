# The plugin-GUI API

PluginGUI is kinda strange entity. Xemu loads a shared object from the preferences directory called `plugingui.so`. Xemu's primitive GUI abstraction is outsourced to that object from now. Currently, this kind of GUI is only supported on OSes using UNIX-style `dlopen`/`dlsym`/..., so not on Windows. However there is not so much value to use plugin-GUI on OSes like Windows (or even Mac) as their native GUI is supported by Xemu built-in and looks native, and nice enough. On Linux, Xemu has the GTK3 GUI built-in though. Also, in case of the lack of any GUI support, Xemu still has the OSD GUI built-in, which should work all the time, even when there is no windowing system at all behind (like SDL2 on raw framebuffer). However in cases like running Xemu on HaikuOS for example (though OSD GUI would still work) a native Haiku UI can be useful in form of a plugin-GUI (I don't plan to have every possible GUIs exist in Xemu built-in, which are more "exotic" and/or requires non-C programming languages).

The goal: provide ability to create "exotic" GUI not so much OK to be put into the mainline Xemu, like C++ implementation needed for some OS,
supporting not so commonly used OSes with native GUI, and things like that.

Please note, that Xemu's GUI is very bare-bone, and initially was based heavily on SDL's dialog boxes (surely not file menu or file selector since there is no such thing in SDL). That is also the fact  that GUI-Plugin API is kinda strange. You'll need SDL2 headers in your plugin, _BUT_ only for data types / defines, you _DON'T_ NEED to link your code against SDL2 or anything like that! In fact - if you wish - you can extract the needed type / constant / macro defines from SDL2 header and use that only in your plugin without even build dependency on SDL2 headers, which is normally would be the case.

To use a given plugin you should have the plugin as shared object format what your OS can dlopen/dlsym in the preferences directory and named as `plugingui.so`. Also, you must instruct Xemu to use the plugin GUI, eg with command line `-gui plugin`, or if you want to make it permanent
you can put a `gui = plugin` line in your configuration file (as usual with - almost - every CLI options: those can be put into the config file as well).

Other than this, you need to extract some type defines / etc from Xemu itself.

TODO: I should write a test case to also function as a skeleton of a simple plugin-GUI implementation.

The word **export** in this document just means that you have your function not declared as "static" though can be `dlsym()`'ed by Xemu.

The object should/can "export" the following functions with the very exact prototypes (the ones which are not compulsory simply can be skipped and not exported _at all_ as symbols):

## const int XemuPluginGuiAPI_compatibility_const;

The only (and compulsory) 'variable' (constant) export. The value should be the desired Xemu plugin-GUI "compatibility level".

The current one used by Xemu can be seen in Xemu's source code:

    xemu/gui/gui_plugin.c: #define PLUGINGUI_COMPATIBILITY_LEVEL 1

if Xemu needs to break the API in the future it will use another `PLUGINGUI_COMPATIBILITY_LEVEL` to avoid malfunction or even crashes with older API plugins.

If plugin's compatibility level does not match with Xemu's, Xemu will refuse to use the plugin, even `XemuPluginGuiAPI_init()` won't be called!

## int XemuPluginGuiAPI_init ( struct xemuplugingui_info_st *info );

The only compulsory function export. Called to initialize the plugin. The struct given by the pointer holds various information and also a function pointer `info->info_updater()`. Entering this "init" function, the structure is up-to-date (thus no need to call `info_updater()`), however, if you plan to use this `info` pointer later in other callbacks from Xemu, then first, you need to save this pointer (since it won't be provided again), second, you may need to call that `info_updater()` to update the content of the structure to be up-to-date before using information from it later (not here in "init"). It's not recommended to call `info_updater()` from the "iteration" callback (see later), as `info_updater()` can be really slow! Also, do not try to modify anything in the structure got by its pointer ever!

`info->flags` are (bit-fields):

    PLUGINGUI_INITFLAG_X11          1
    PLUGINGUI_INITFLAG_WAYLAND      2

These flags are sent by Xemu so the plugin can see what SDL runs on. It's only important if you have the problem that your own widget want to use with Xemu as a plugin supports both of Wayland and X11, and you don't know what Xemu uses at all. Surely, if your plugin is nothing to do with X11/Wayland, you don't need to worry on these flags. More flags may be added in the future though!

`info->length` can be useful to check if the size of `struct xemuplugingui_info_st` really matches. If it does not, it means the plugin uses another (probably older) definition of this `struct` than Xemu, which can be dangerous, however, I don't plan to modify the _existing_ part of the structure, only maybe adding fields to it, later.

Other fields of the `struct xemuplugingui_info_st` can be studied in `common/xemu_plugingui.h` in this repository.

This function should return with ZERO in case of success, any other values are considered error, and the plugin won't be used further by Xemu.

This function is called by Xemu _after_ `XemuPluginGuiAPI_compatibility_const` is checked successfully to be able to tell that the plugin is compatible with the current Xemu trying to use your plugin.

## void XemuPluginGuiAPI_shutdown ( void );

Not compulsory. If defined, it will be called on shutting down the GUI subsystem (Xemu's exit time probably). If your plugin does not need anything fancy to shut it down, simply do not export this symbol (as usual with the "not compulsory" exported symbols).

Be careful, Xemu befor exiting (and maybe at other cases in the future) totally "kicks out" the plugin after this, ie `dlcose()` etc. So if:

* you did something fancy to have thread, exit handler, anything really ...
* need some uninitialization
* close your GUI session, eg some connection to windowing server whatever, if you did that at all in the "init" function

then you **must** have this, and basically "undo" everything you've done probably in the "init" function, but also possible later in other callbacks. You may have ugly crashes once Xemu `dlclose()` the plugin which is still actively (or will be) used in some way or another ...

## int XemuPluginGuiAPI_ShowSimpleMessageBox(Uint32 flags, const char *title, const char *message, SDL_Window *window);
## int XemuPluginGuiAPI_ShowMessageBox(const SDL_MessageBoxData *messageboxdata, int *buttonid);

Not compulsory. If defined, these will be used to replace the functionality of SDL2's `SDL_ShowSimpleMessageBox()` and `XemuPluginGuiAPI_ShowMessageBox()`, with its very same API and behaviour. So you need to "emulate" their APIs and behaviour exactly. Consult the SDL2 wiki/documentation how these functions should work.

Note, that for almost all platforms, these functions of SDL2 works nicely, there is no need to provide these (even with Haiku, for example). The only cases I can think of, when these are useful to be implemented and exported by a plugin:

* On X11/UNIX platform, since the default ones of SDL2 are very "ugly" looking
  Xlib level implementation (that's why I implement these in the built-in GTK2
  GUI but not for Windows and Mac native built-in GUIs, since they use nice
  native Windows, Mac windows already by SDL for these two functions)

* Special cases, like with the "SDL2 over framebuffer" when SDL2 does not
  provide these at all. However note, that in this very case, the built-in
  already working OSD GUI is a much better choice than writing an own GUI,
  also the current plugin-GUI API does not provide enough information for
  a plugin to implement an OSD like GUI in form of plugin.

If you still think you want to implement these, note, that probably you won't need ever the "window" parameter, it's just there to mimic the SDL2 prototype exactly.

These calls are blocky, thus should only return when user made some selection and so on.

## int XemuPluginGuiAPI_iteration ( void );

Not compulsory. Xemu calls this (if exported at all, of course) quite often, usually several dozens of time within a second. Can be used for some purpose, however the exact frequency cannot be told and not stable either. This function should **return as quick as possible** (as its in the emulation main loop, thus largely affecting the emulation performance!), even without not doing anything if not needed (but then should be not even defined/exported). Also it's very much not recommended to call the `info_updater()` from the `info` struct got in the "init" function as `info_updater()` can be **really slow**!

Return value is the number of GUI iterations this function did. Not so much any useful meaning of it, maybe used by some debug messages to tell how many iterations handled one call of this function. For example GTK (note: this is an example to write a GTK GUI plugin for Xemu which uses some kind of async behaviour not to be "blocky" in the menu - popup callback - for example, it's totally legal to have a GTK or any other plugin which is blocky everywhere!):

	int XemuPluginGuiAPI_iteration ( void )
	{
		int n = 0;
		while (gtk_events_pending()) {
			gtk_main_iteration();
			n++;
		}
		return n;	// return number of iterations
	}

Note, that the frequent call of this function from Xemu can be paused even for long seconds/minutes, if Xemu is doing a "blocky" operation, like asking the user about something which needs the user to react. In that case, basically Xemu's execution is totally halted, thus this function won't be called either during that period! It even includes the case when actually this GUI-plugin API is called for anything which is "blocky"!

### int XemuPluginGuiAPI_file_selector ( int dialog_mode, const char *dialog_title, char *default_dir, char *selected, int path_max_size );

Not compulsory, HOWEVER if you don't export this, no functionality will be available for the user when Xemu needs to select some file to open or for save, rendering those kind of actions unusable. Opens a file selector window, either for open or save functionality. The behaviour of this function is complex enough to tell the whole story, see `xemu/gui/gui_*.c` files for examples. This call is blocky.

### int XemuPluginGuiAPI_popup ( const struct menu_st desc[] );

Not compulsory, HOWEVER if you don't export this, the menu itself won't work for the user at all, which would make the whole GUI plugin is kinda pointless ... Opens the popup menu. See `xemu/gui/gui_*.c` files for examples. The call can be blocky or non-blocky. So in theory it's possible to create a menu system which does not stop the emulation with handling some of the work in `XemuPluginGuiAPI_iteration()`. However note, that it's not tested/tried at all too much (via the plugin interface at least), and may not work (or only not working on some systems, etc)!!!

This function is called when user want to enter into the menu, normally right clicking into the emulator window, expecting to have the context-like UI menu of Xemu popping up, thus the name "popup" for this function.

The argument points to the root of the menu system, but you can decide to remember the last menu user was in, and showing that. The built-in OSD GUI for example does this. However, you still need the "desc" parameter, as the first time entering the menu, there is no information where the user was inside the menu, thus the root (the passed "desc") must be used.
