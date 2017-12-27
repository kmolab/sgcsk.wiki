    REM kmol2018 主要針對初學 Python3 與 C 學員所建立
    REM 近端使用 fossil 管理資料版本, 並且定時轉為 git 格式後上傳到 github
    @echo off
    REM 設定 y 硬碟代號與 data 目錄對應
    set Disk=y
    subst %Disk%: "data"
    REM 設定 leo 相關對應 Home 位置
    set HomePath=%Disk%:\home
    set HomeDrive=%Disk%:\home
    set Home=%Disk%:\home
    REM 將系統 Python 程式的 io 設為 utf-8
    set PYTHONIOENCODING="utf-8"
    REM 將後續的指令執行, 以 %Disk% 為主
    %Disk%:
    REM 設定 PYTHONPATH
    set PYTHONPATH=%Disk%:\python36\DLLs;%Disk%:\python36\Lib;%Disk%:\python36\Lib\site-packages;
    set PYTHONHOME=%Disk%:\python36
    REM 設定 Leo 所用的編輯器
    set LEO_EDITOR=%Disk%:\wscite\SciTE.exe
    REM for fossil https 連線設定
    REM 若在近端使用 fossil ui 則要蓋掉
    REM set HTTPS=on
    REM 指令搜尋路徑設定
    REM set path1=%PATH%;%Disk%:;%Disk%:\python36;%Disk%:\git\bin;%Disk%:\stunnel\bin;%Disk%:\sqlite-tools;%Disk%:\python36\Scripts;%Disk%:\Git\bin;%Disk%:\vrep331;
    REM path1 is base of this portable Python3.6 system
    set path1=%Disk%:;%Disk%:\python36;%Disk%:\git\bin;%Disk%:\stunnel\bin;%Disk%:\sqlite-tools;%Disk%:\python36\Scripts;%Disk%:\Git\bin;%Disk%:\vrep331;
    REM path2 is for pandoc and miktex
    set path2=%Disk%:\pandoc-2.0.2;%Disk%:\miktex_portable\texmfs\install\miktex\bin;
    REM path3 is for gcc development 
    set path3=%Disk%:\msys64\mingw64\bin;%Disk%:\swigwin-3.0.12;%Disk%:\cmake-3.10.1-win64-x64\bin;%Disk%:\diffutils-2.8.7-1\bin;%Disk%:\patch-2.5.9-7\bin;%Disk%:\graphviz-2.38\bin;
    path=%path1%;%path2%;%path3%;
    start /MIN %Disk%:\wscite\SciTE.exe
    start /MIN %Disk%:\wscite\SciTE.exe
    start /MIN cmd.exe
    start /MIN cmd.exe
    REM 啟動 Leo 編輯器
    REM %Disk%:\Miniconda3\python.exe %Disk%:\apps\launchLeo.py
    REM 啟動 stunnel
    REM start /MIN fossil.exe server -P 127.0.0.1:8080 %Disk%:\tmp\fossil_repo
    REM start /MIN stunnel.exe
    Exit