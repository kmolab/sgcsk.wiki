    @echo off
    set Disk=y
    REM 關閉 SciTE
    taskkill /IM SciTE.exe /F
    REM 關閉 python
    taskkill /IM python.exe /F
    taskkill /IM pythonw.exe /F
    REM 關閉 stunnel
    taskkill /IM stunnel.exe /F
    REM 關閉 fossil
    taskkill /IM fossil.exe /F
    taskkill /IM sharex.exe /F
    REM 清除 log 資料
    path=%PATH%;
    REM del /Q /F  V:\tmp\*.*
    REM 終止虛擬硬碟與目錄的對應
    subst %Disk%: /D
    REM 關閉 cmd 指令視窗
    taskkill /IM cmd.exe /F
    REM taskkill /IM mingw32 /F
    EXIT
