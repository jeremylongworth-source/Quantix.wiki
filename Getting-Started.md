# Getting started

Build the Windows desktop app from a checkout of [Quantix](https://github.com/jeremylongworth-source/Quantix). Use the .NET 10 SDK to build. The published app needs the .NET 10 Desktop Runtime and Python 3.11 or later.

```powershell
dotnet publish desktop/CalcBench.Desktop.csproj -c Release --self-contained false
.\desktop\bin\Release\net10.0-windows\publish\CalcBench.Desktop.exe
```

Keep the published folder together. Set `CALCBENCH_PYTHON` to a full Python executable path if Python is outside your PATH.

In the desktop app, press **F1** and choose **Load example** to open the bundled sample files.

Follow [calculate and replay](Calculate-and-Replay) to try the bundled example. The [source README](https://github.com/jeremylongworth-source/Quantix#readme) lists tests that run without research archives.
