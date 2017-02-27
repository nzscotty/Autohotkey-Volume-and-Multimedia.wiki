;Welcome to the Autohotkey-Volume-and-Multimedia wiki!

;paste this into a script and you good to go

#NoEnv  ; Recommended for performance and compatibility with future AutoHotkey releases.
#InstallKeybdHook
SendMode Input  ; Recommended for new scripts due to its superior speed and reliability.
SetWorkingDir %A_ScriptDir%  ; Ensures a consistent starting directory.


F6::MEDIA_PREV
F7::MEDIA_PLAY_PAUSE
F8::MEDIA_NEXT
F9::VOLUME_DOWN
F10::VOLUME_UP
F11::VOLUME_MUTE


