# Sprawozdanie: Z CSV do SQL i z powrotem

## Sprawdzamy czy mamy oba pliki
```bash
ls -l steps-2*
```
## Konwersja z CSV do SQL
```bash
awk -F';' 'NR > 1 {print "INSERT INTO stepsData (time, intensity, steps) VALUES (" $1 ", " $2 ", " $3 ");"}' steps-2sql.csv > steps-2sql.sql
```
## Konwersja ze skryptu SQL do pliku CSV

### Najpierw utwórz plik CSV i zapisz w nim nagłówek:
```bash
echo "dateTime;steps;synced" > steps-2csv.csv
```

### Następnie przetwórz dane poleceniem awk i dopisz je do pliku
```bash
awk -F'[(), ]+' '/INSERT INTO/ {time=substr($9, 1, length($9)-3); print time ";" $10 ";" $11}' steps-2csv.sql >> steps-2csv.csv
```
### Sprawdzamy czy zadanie zostało wykonane poprwanie
```bash
head -n 5 steps-2sql.sql
```
### Podgląd wygenerowanego pliku CSV
```bash
cat steps-2csv.csv
```
## Z powodu duzego rozmiaru jest zip.




