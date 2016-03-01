# Dirac should do X because internal DevTools does

Dirac DevTools uses [remote debugging protocol](https://developer.chrome.com/devtools/docs/debugger-protocol). Internal (embedded) DevTools can use some privileged access beyond remote debugging protocol. That is why some standard features of DevTools could be missing/broken in Dirac.

There two known broken features in Dirac right now:

- docking devtools into Chrome UI (Dirac open in external window and whole docking menu is missing)
- Device Inspector is not able to see any devices (while internal DevTools can)

A snippet from IRC #chrome-devtools channel:
```
23:30:53   jaen | Are devtools internal to Chrome somehow privileged? I'm using https://github.com/binaryage/dirac to debug ClojureScript and want to use it to debug a hybrid application written using PhoneGap running in an
                | Android emulator. For stock devtools "More tools -> Inspect devices…" properly shows the emulator, but devtools dirac uses (packed into a Chrome extension) show nothing there.
23:30:59   jaen | Any way to figure out what's wrong?
23:33:51 Garbee | jaen, I don't believe device inspection is available for remote debuggers.
23:34:07 Garbee | Some parts are privileged or only allowed in specific contexts (like Device Mode.)
23:35:10   jaen | Drats.
23:35:28   jaen | So there's nothing like a permission or a flag to force Chrome to expose that?
23:37:53 Garbee | Nope. I think it is a limitation of the remote debugging protocol that is in use.
23:38:50   jaen | I see; that's a pitty, would have been useful.
```

# Testing with internal DevTools

If you are seeing some discrepancy between Dirac behaviour and internal DevTools, there are two possible causes:

* Dirac introduced a bug or intentionally changed the behaviour
* the problem/limitation was caused by using remote debugging protocol

To distinguish between those two cases. We want to force internal devtools to run in external window and use remote debugging port as Dirac does. This way we can check if the problem is in Dirac or remote debugging protocol.

- visit `chrome://extensions`, open Dirac DevTools options dialog and change it to open `as a new window`
- open Dirac on affected page
- in the newly opened Dirac window, in the url bar you should see something like:
`chrome-extension://mjdnckdilfjoenmikegbbenflgjcmbid/devtools/front_end/inspector.html?dirac_flags=11111&ws=localhost:9222/devtools/page/7594DED5-9206-448A-8D64-6C4A93149F1C`
replace it with
`chrome-devtools://devtools/bundled/inspector.html?ws=localhost:9222/devtools/page/7594DED5-9206-448A-8D64-6C4A93149F1C`
the idea is to use internal (bundled) devtools, and just keep the same ws parameter
- now you should see internal (bundled) devtools running in external window instead of Dirac devtools using remote debugging protocol (the panel highlighting underline is blue instead of green) 
- now you can test the broken behaviour again

If you find that it does not work with internal devtools, the problem is likely a remote debugging protocol limitation. And Dirac cannot really do much about it.