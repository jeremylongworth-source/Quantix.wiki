# Command line

```powershell
python -B calcbench.py methods
python -B calcbench.py calculate examples/unit-conversion.json
python -B calcbench.py verify RECORD.json
```

Replace `RECORD.json` with an existing saved record. Request and record files are UTF-8 JSON. In a script, examine the returned calculation status and diagnostics as well as the exit code. A successful replay means the saved record matches the recalculation and can also reproduce a qualified or blocked result.

[Back to the wiki home](Home)
