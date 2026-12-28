NOVA PYTHON STUDIO — проект установщика Windows

GitHub Actions автоматически собирает установщик:
Output/NovaPythonStudio_Setup.exe

В комплект входят графический редактор, встроенный Python runtime и PyInstaller для сборки .py в .exe.

Как получить установщик:
1. Открой вкладку Actions в этом репозитории.
2. Выбери workflow «Build Nova Python Studio Setup for Windows».
3. Нажми Run workflow (или дождись сборки после загрузки файлов).
4. После успешного завершения открой запуск workflow.
5. В разделе Artifacts скачай NovaPythonStudio-Setup-Windows-x64.
6. Распакуй архив artifact — внутри будет NovaPythonStudio_Setup.exe.

Примечание: это проект исходного кода. Сам установщик появится только после успешной сборки GitHub Actions на Windows.
