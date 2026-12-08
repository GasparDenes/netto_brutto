# Net to gross price converter

Reads net prices from a text file and writes the same prices with 27% VAT applied, rounded to whole forints.

**Course:** Óbuda University, NIK — Programming Problem Solving (PMP)

## What it does

`netto.txt` holds one net price per line. The program multiplies each value by 1.27, rounds it to the nearest integer and writes the result line by line to `brutto.txt`.

## Run

```bash
dotnet run --project ConsoleApp1
```

Both files are resolved relative to the working directory, so put `netto.txt` next to the executable (or in the project folder when running with `dotnet run`).

## Example

```
netto.txt      brutto.txt
1000           1270
2500           3175
```

## Built with

C# / .NET console application.
